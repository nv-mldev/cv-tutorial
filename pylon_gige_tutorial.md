# Pylon SDK — GigE Camera Capture Tutorial

A practical guide to capturing frames from a Basler GigE camera using pypylon,
covering the full lifecycle: discovery → connection → buffer management → capture → release.

---

## 1. How a GigE Camera Works (Intuition)

A GigE Vision camera is a network device. It sits on a dedicated Ethernet NIC
with a static IP (e.g. `192.168.1.126`). Frames travel as UDP packets over the
network — not USB, not PCIe. This means:

- Frames can be **lost in transit** (UDP has no delivery guarantee)
- The host must have a **receive buffer** large enough to absorb bursts
- The NIC must have **jumbo frames enabled** (MTU 9000) to avoid fragmentation

The camera waits for a **hardware trigger** (a rising edge on a GPIO line from
the PLC) before exposing and sending a frame. Your software must be ready to
receive it.

```
PLC trigger pulse
      │
      ▼
Camera GPIO Line3 (RisingEdge)
      │
      ▼
Camera exposes sensor (10,000 µs)
      │
      ▼
Camera streams frame as UDP packets over GigE
      │
      ▼
NIC receives packets → reassembles into frame
      │
      ▼
pypylon puts frame into a buffer slot in the pool
      │
      ▼
Your code calls RetrieveResult() → gets the frame
      │
      ▼
You call Release() → buffer slot returned to pool
```

---

## 2. The Buffer Pool

This is the most important concept to understand.

pypylon pre-allocates a fixed pool of buffer slots at startup. Think of them
as physical memory regions where incoming frames land.

```
Buffer Pool (MaxNumBuffer = 2):

  [ slot 1 ] ← empty, ready for next frame
  [ slot 2 ] ← empty, ready for next frame
```

When a frame arrives from the camera:

```
  [ slot 1 ] ← LOCKED (frame sitting here, waiting for your code)
  [ slot 2 ] ← empty
```

When your code calls `RetrieveResult()`:

```python
grab_result = camera.RetrieveResult(timeout_ms, TimeoutHandling_ThrowException)
```

You get a `grab_result` object. This object **holds a reference to slot 1**.
The slot is still locked. The camera cannot reuse it.

When you call `grab_result.Release()`:

```
  [ slot 1 ] ← empty again ✅  (returned to pool)
  [ slot 2 ] ← empty
```

**If you never call Release(), the slot is gone forever.** Over time, all slots
fill up. The camera has nowhere to put new frames → it drops them → you see
`block_id_gaps` in the stats → eventually the grabber wedges.

### Why 2 buffers instead of 12?

With hardware-triggered inspection (one cone at a time, ~5 second cycle):
- You only ever need 1 frame at a time
- 2 buffers: one being consumed, one ready for the next trigger
- 12 buffers: creates a backlog. If your code is slow consuming frames, 12
  frames can pile up. By the time you drain them they are stale and the
  block_id sequence is broken.

---

## 3. GrabStrategy: OneByOne vs LatestImageOnly

pypylon offers two grab strategies:

### GrabStrategy_OneByOne

```python
camera.StartGrabbing(pylon.GrabStrategy_OneByOne)
```

- Frames queue up in order: frame 1, frame 2, frame 3...
- Your code drains them one by one with `RetrieveResult()`
- If you don't drain fast enough, the queue fills and frames are dropped
- **You control when old frames are discarded** (via `flush_buffers()`)

### GrabStrategy_LatestImageOnly

```python
camera.StartGrabbing(pylon.GrabStrategy_LatestImageOnly)
```

- SDK automatically discards all but the newest frame
- Simpler — but the SDK grabber thread can stop pulling from GenTL transport
  in certain wedge scenarios and never recovers without StopGrabbing/Start
- **We use OneByOne** with explicit flush to avoid this wedge

---

## 4. OutputQueueSize

```python
camera.OutputQueueSize = 1
```

This caps how many frames sit in the user-visible output queue waiting for
`RetrieveResult()`. With `OutputQueueSize=1`, pypylon auto-drops older frames
before they accumulate in the queue.

Combined with `MaxNumBuffer=2` and `GrabStrategy_OneByOne`:

```
Camera fires trigger → frame lands in slot 1
Your code calls flush_buffers() → drains slot 1 (stale from previous cycle)
Your code calls RetrieveResult() → blocks, waits for fresh trigger
New trigger fires → fresh frame lands → RetrieveResult() returns it
grab_result.Release() → slot returned
```

Clean, deterministic, no stale frames.

---

## 5. The Full Connection Lifecycle

```python
from pypylon import pylon, genicam

# Step 1: Get the transport layer factory
tl_factory = pylon.TlFactory.GetInstance()

# Step 2: Find the camera by IP (GigE) or serial (USB)
di = pylon.DeviceInfo()
di.SetIpAddress("192.168.1.126")

# Step 3: Create and open the camera
camera = pylon.InstantCamera(tl_factory.CreateFirstDevice(di))
camera.Open()

# Step 4: Configure buffer pool
camera.MaxNumBuffer.Value = 2          # small pool — we consume immediately
camera.OutputQueueSize = 1             # cap user queue at 1 frame

# Step 5: Configure trigger
camera.TriggerSelector.Value = "FrameStart"
camera.TriggerMode.Value = "On"
camera.TriggerSource.Value = "Line3"   # GPIO line from PLC
camera.TriggerActivation.Value = "RisingEdge"

# Step 6: Configure exposure
camera.ExposureTimeAbs.Value = 10000.0  # 10,000 µs = 10ms (ace classic)
# camera.ExposureTime.Value = 10000.0   # use this for ace 2 models

# Step 7: GigE transport optimizations
camera.GevSCPSPacketSize.Value = 8192  # jumbo packets (NIC must have MTU 9000)
if genicam.IsAvailable(camera.GevSCPD):
    camera.GevSCPD.Value = 1000        # inter-packet delay (µs) to avoid NIC overflow

# Enable packet resend (retransmit lost UDP packets)
sg = camera.GetStreamGrabberNodeMap()
sg["EnableResend"].Value = True

# Step 8: Set up image converter (Bayer → BGR for OpenCV)
converter = pylon.ImageFormatConverter()
converter.OutputPixelFormat = pylon.PixelType_BGR8packed
converter.OutputBitAlignment = pylon.OutputBitAlignment_MsbAligned

# Step 9: Start grabbing
camera.StartGrabbing(pylon.GrabStrategy_OneByOne)
```

---

## 6. Capturing a Frame

### The Happy Path

```python
import numpy as np

def capture(camera, converter, timeout_ms=3200):
    # Block until the next hardware trigger fires and a frame arrives
    grab_result = camera.RetrieveResult(
        timeout_ms,
        pylon.TimeoutHandling_ThrowException  # raises TimeoutException if no frame
    )

    try:
        if not grab_result.GrabSucceeded():
            raise RuntimeError(f"Grab failed: {grab_result.ErrorDescription}")

        # Convert Bayer/Mono → BGR numpy array
        if not converter.ImageHasDestinationFormat(grab_result):
            image = converter.Convert(grab_result)
            return image.GetArray().copy()   # .copy() because grab_result will be released
        return grab_result.Array.copy()

    finally:
        grab_result.Release()  # ALWAYS release — even on error
```

The `finally` block is critical. If you raise an exception before `Release()`,
the slot leaks. Using `finally` guarantees the slot is always returned.

### Handling Timeout

```python
from pypylon import genicam

try:
    frame = capture(camera, converter, timeout_ms=3200)
except genicam.TimeoutException:
    print("No trigger received within 3200ms — cone may have missed sensor")
except RuntimeError as e:
    print(f"Grab failed: {e}")
```

---

## 7. Flushing Stale Buffers

**Why flush?** In a triggered inspection system, the trigger fires when a cone
passes a proximity sensor. Sometimes the trigger fires while your code is still
processing the previous cone. That frame lands in the buffer pool and sits there.
On the next cycle, if you call `RetrieveResult()` you'll get the stale frame
from the previous cone, not the current one.

**Flush before every capture:**

```python
def flush_buffers(camera):
    """Drain ALL stale frames from the output queue before capturing."""
    flushed = 0
    max_drain = 6  # BUFFER_COUNT + safety margin

    for _ in range(max_drain):
        # timeout=0 means: return immediately if queue is empty
        grab_result = camera.RetrieveResult(0, pylon.TimeoutHandling_Return)

        if grab_result is None:
            break  # queue is empty — done

        # Release regardless of success or failure.
        # Failed grabs also hold a buffer slot and must be freed.
        grab_result.Release()
        flushed += 1

    if flushed:
        print(f"Flushed {flushed} stale buffer(s)")
```

### Why release failed grabs too?

A failed `grab_result` (`GrabSucceeded() == False`) still holds a buffer slot.
The old (broken) pattern was:

```python
# WRONG — breaks on failed grab, leaving remaining slots locked
if grab_result.GrabSucceeded():
    grab_result.Release()
    continue
else:
    grab_result.Release()
    break  # ← stops here, remaining slots never freed
```

The correct pattern breaks only on `None` (truly empty queue):

```python
# CORRECT — drain everything
if grab_result is None:
    break
grab_result.Release()  # always
```

---

## 8. Wedge Detection and Recovery

A "wedge" is when the grabber appears to be running (`IsGrabbing() == True`)
but is internally stuck and no frames will ever arrive. This happens when:

1. The camera drops off the network briefly (GigE hiccup)
2. The internal GenTL state machine gets into a bad state
3. Consecutive timeouts exhaust the recovery path

### Two-stage recovery

```python
consecutive_timeouts = 0
WEDGE_THRESHOLD = 3

def capture_with_recovery(camera, converter, timeout_ms=3200):
    global consecutive_timeouts

    # Stage 1: Check if grabber stopped (SDK explicitly stopped it)
    if not camera.IsGrabbing():
        print("Grabber stopped — restarting")
        camera.StartGrabbing(pylon.GrabStrategy_OneByOne)
        consecutive_timeouts = 0

    # Stage 2: Force Stop+Start after N consecutive timeouts
    # IsGrabbing() can return True even when the camera is dead
    if consecutive_timeouts >= WEDGE_THRESHOLD:
        print(f"{consecutive_timeouts} consecutive timeouts — forcing recovery")
        try:
            camera.StopGrabbing()
            camera.StartGrabbing(pylon.GrabStrategy_OneByOne)
            consecutive_timeouts = 0
        except genicam.GenericException as e:
            print(f"Recovery failed: {e}")
            # Camera truly gone — needs reconnect at higher level

    try:
        grab_result = camera.RetrieveResult(
            timeout_ms, pylon.TimeoutHandling_ThrowException
        )
        consecutive_timeouts = 0
        try:
            return grab_result.Array.copy()
        finally:
            grab_result.Release()

    except genicam.TimeoutException:
        consecutive_timeouts += 1
        raise TimeoutError(f"No frame in {timeout_ms}ms")
```

---

## 9. BlockID and Gap Detection

Every frame from a Basler camera has a `BlockID` — a sequence number starting
at 1 and incrementing. If you receive BlockID 5 after BlockID 3, you lost
frame 4 in transit.

```python
last_block_id = 0

def track_gaps(grab_result):
    global last_block_id
    block_id = grab_result.GetBlockID()
    if last_block_id > 0 and block_id > last_block_id + 1:
        gap = block_id - last_block_id - 1
        print(f"Lost {gap} frame(s) — expected {last_block_id+1}, got {block_id}")
    last_block_id = block_id
```

Accumulated gaps (`block_id_gaps`) are the leading indicator of a buffer
fill problem. If gaps are growing steadily, your buffer pool is getting full
and frames are being dropped before they even reach the pool.

---

## 10. Stream Statistics (Observability)

```python
def print_stats(camera):
    sg = camera.GetStreamGrabberNodeMap()

    print(f"Buffers ready    : {camera.NumReadyBuffers.Value}")   # frames waiting for RetrieveResult
    print(f"Buffers empty    : {camera.NumEmptyBuffers.Value}")   # free slots
    print(f"Buffers queued   : {camera.NumQueuedBuffers.Value}")  # slots queued to GenTL

    # GigE transport stats
    print(f"Total buffers    : {sg['Statistic_Total_Buffer_Count'].Value}")
    print(f"Failed buffers   : {sg['Statistic_Failed_Buffer_Count'].Value}")
    print(f"Buffer underruns : {sg['Statistic_Buffer_Underrun_Count'].Value}")
    print(f"Packets total    : {sg['Statistic_Total_Packet_Count'].Value}")
    print(f"Packets failed   : {sg['Statistic_Failed_Packet_Count'].Value}")
    print(f"Resend requests  : {sg['Statistic_Resend_Request_Count'].Value}")
    print(f"Resend packets   : {sg['Statistic_Resend_Packet_Count'].Value}")
```

### What to watch

| Metric | Healthy | Problem |
|--------|---------|---------|
| `NumReadyBuffers` | 0–1 | >1 sustained → consumer falling behind |
| `NumQueuedBuffers` | = MaxNumBuffer | 0 → grabber stopped |
| `packets_failed` | 0 | >0 → GigE packet loss |
| `resend_requests` | 0 | >0 → retransmits happening (lossy link) |
| `block_id_gaps` | 0 | >0 → frames dropped |

---

## 11. Full Working Example

```python
from pypylon import pylon, genicam
import numpy as np
import time

CAMERA_IP = "192.168.1.126"
BUFFER_COUNT = 2
EXPOSURE_US = 10000
TIMEOUT_MS = 3200


def connect_camera(ip):
    tl_factory = pylon.TlFactory.GetInstance()
    di = pylon.DeviceInfo()
    di.SetIpAddress(ip)
    camera = pylon.InstantCamera(tl_factory.CreateFirstDevice(di))
    camera.Open()

    camera.MaxNumBuffer.Value = BUFFER_COUNT
    camera.OutputQueueSize = 1

    camera.TriggerSelector.Value = "FrameStart"
    camera.TriggerMode.Value = "On"
    camera.TriggerSource.Value = "Line3"
    camera.TriggerActivation.Value = "RisingEdge"
    camera.ExposureTimeAbs.Value = float(EXPOSURE_US)

    camera.GevSCPSPacketSize.Value = 8192
    if genicam.IsAvailable(camera.GevSCPD):
        camera.GevSCPD.Value = 1000

    sg = camera.GetStreamGrabberNodeMap()
    sg["EnableResend"].Value = True

    converter = pylon.ImageFormatConverter()
    converter.OutputPixelFormat = pylon.PixelType_BGR8packed
    converter.OutputBitAlignment = pylon.OutputBitAlignment_MsbAligned

    camera.StartGrabbing(pylon.GrabStrategy_OneByOne)
    print(f"Camera connected: {camera.GetDeviceInfo().GetModelName()}")
    return camera, converter


def flush_buffers(camera):
    flushed = 0
    for _ in range(BUFFER_COUNT + 4):
        grab_result = camera.RetrieveResult(0, pylon.TimeoutHandling_Return)
        if grab_result is None:
            break
        grab_result.Release()
        flushed += 1
    if flushed:
        print(f"Flushed {flushed} stale buffer(s)")


def capture_frame(camera, converter):
    flush_buffers(camera)  # discard stale frames before waiting for fresh one

    grab_result = camera.RetrieveResult(
        TIMEOUT_MS, pylon.TimeoutHandling_ThrowException
    )
    try:
        if not grab_result.GrabSucceeded():
            raise RuntimeError(grab_result.ErrorDescription)
        if not converter.ImageHasDestinationFormat(grab_result):
            image = converter.Convert(grab_result)
            return image.GetArray().copy()
        return grab_result.Array.copy()
    finally:
        grab_result.Release()


def disconnect_camera(camera):
    if camera.IsGrabbing():
        camera.StopGrabbing()
    if camera.IsOpen():
        camera.Close()
    print("Camera disconnected")


# Main loop
camera, converter = connect_camera(CAMERA_IP)
try:
    for i in range(10):
        print(f"Waiting for trigger {i+1}...")
        try:
            frame = capture_frame(camera, converter)
            print(f"  Captured: {frame.shape} dtype={frame.dtype}")
        except genicam.TimeoutException:
            print("  Timeout — no trigger received")
        except RuntimeError as e:
            print(f"  Error: {e}")
        time.sleep(0.1)
finally:
    disconnect_camera(camera)
```

---

## 12. Summary — Rules to Never Break

1. **Always call `Release()`** — in a `finally` block, for every `grab_result`,
   success or failure. A leaked slot is gone until reconnect.

2. **Flush before every capture** — drain stale frames from previous cycles so
   you always get the freshest frame.

3. **Release failed grabs too** — `GrabSucceeded() == False` still holds a slot.

4. **Keep `MaxNumBuffer` small** — 2 is enough for triggered inspection.
   More buffers = more stale frames to drain = more chances for gaps.

5. **Break on `None`, not on failed grab** — `flush_buffers()` must drain
   everything, not stop at the first error.

6. **Never trust `IsGrabbing()` alone** — it can return `True` even when the
   camera is dead. Use consecutive-timeout detection to force Stop+Start recovery.

7. **Watch `NumQueuedBuffers`** — if it drops to 0, the grabber has stopped
   even if `IsGrabbing()` says True. That is the wedge.
