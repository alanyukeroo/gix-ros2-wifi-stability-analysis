# TurtleBot4 WiFi Stress Test Report
**Date:** April 1, 2026  
**Setup:** ASUS G14 Laptop ↔ TurtleBot4 Raspberry Pi (10.155.234.151) over Lab WiFi  
**ROS 2 Distro:** Humble  

---

## 1. Environment

| Component | Detail |
|---|---|
| G14 Laptop IP | 10.155.234.162 |
| TurtleBot4 Raspi IP | 10.155.234.151 |
| ROS Domain ID | 96 |
| WiFi Interface (G14) | wlp3s0 |
| WiFi Interface (Raspi) | wlan0 |
| Camera | OAK-D (right camera) |
| Default RMW | rmw_fastrtps_cpp |

---

## 2. Test Results Summary

### 2.1 Baseline — OAK-D Camera (Real Camera, Compressed)

| Metric | Value |
|---|---|
| Topic | `/oakd/right/image_raw/compressed` |
| Bandwidth | ~122 KB/s |
| Message size | ~21.77 KB |
| FPS | ~5–6 FPS |
| Status | ✅ Stable |

This is the only working real-world configuration. Compression is essential.

---

### 2.2 Synthetic Image Publisher (Raspi → G14 via WiFi)

All tests used random noise images (worst-case for compression) published from Raspi via Python script, subscribed on G14.

| Resolution | FPS Target | Message Size | Bandwidth Actual | FPS Actual | Status |
|---|---|---|---|---|---|
| 1920×1080 | 30 | 6.22 MB | ~3.0 MB/s | ~0.5 FPS | ❌ |
| 1280×720 | 30 | 2.76 MB | ~1.0 MB/s | ~0.4 FPS | ❌ |
| 640×480 | 30 | 0.92 MB | ~2.2 MB/s | ~2.4 FPS | ❌ |
| 640×480 | 3 | 0.92 MB | ~2.2 MB/s | ~2.4 FPS | ❌ |

**Key observation:** Bandwidth was stuck at ~2.2 MB/s regardless of resolution or FPS target. This suggests a hard ceiling in the ROS 2 middleware layer, not WiFi itself.

---

### 2.3 Raw WiFi Throughput — iperf3

To isolate whether WiFi or ROS 2 was the bottleneck:

| Metric | Value |
|---|---|
| Tool | iperf3 (TCP, 30s) |
| Direction | G14 → Raspi |
| Throughput | **~85 Mbits/s (~10.6 MB/s)** |
| Stability | Very stable (77–88 Mbits/s range) |

**Conclusion: WiFi hardware is healthy.** The ~2.2 MB/s ceiling seen in ROS 2 tests is not a WiFi limitation.

---

## 3. Root Cause Analysis

### WiFi is NOT the bottleneck

```
iperf3 (raw TCP)  :  ~10.6 MB/s   ✅ WiFi is fine
ROS 2 FastDDS     :  ~2.2  MB/s   ❌ ~5x slower than WiFi capacity
```

### Most Likely Causes

**UDP Fragmentation Overhead**  
ROS 2 DDS uses UDP by default. Large messages (0.92–6.22 MB) get fragmented into many small UDP packets. Each fragment has headers, sequence numbers, and acknowledgement overhead. At 0.92 MB per frame, a single message is split into hundreds of UDP packets — the reassembly overhead alone is significant.

**DDS Discovery & Heartbeat Traffic**  
FastDDS continuously sends discovery, heartbeat, and acknowledgement packets in parallel with data traffic. On a busy network this competes with actual data packets.

**Multi-Interface Confusion**  
The Raspi has 3 active interfaces: `wlan0` (WiFi), `usb0` (Create3 robot base), and `eth0` (unused). FastDDS may be broadcasting across all interfaces, wasting bandwidth and causing packet loss/retransmission.

**No Shared Memory**  
When publisher and subscriber are on different machines, DDS cannot use shared memory transport and must go through the full network stack.

---

## 4. Attempted Fix — CycloneDDS

Switched both G14 and Raspi to `rmw_cyclonedds_cpp`:

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export ROS_DOMAIN_ID=96
```

Result: No significant improvement (~2.2 MB/s still). CycloneDDS interface restriction (`NetworkInterfaceAddress`) was not fully applied due to devcontainer environment on G14 — this remains untested properly.

---

## 5. What Should Be Tested Next

| Fix | Expected Improvement | Effort |
|---|---|---|
| CycloneDDS + restrict to `wlan0`/`wlp3s0` only | Medium — removes multi-interface confusion | Low |
| Increase UDP fragment size (64KB+) | Medium — reduces fragmentation overhead | Low |
| Use compressed image topics for all streams | High — proven to work (21KB vs 2.76MB) | Low |
| Ethernet cable G14 ↔ Raspi | Very High — removes WiFi entirely | Medium |
| Tune DDS QoS (Best Effort, no ACK) | Medium — reduces ACK overhead | Medium |

---

## 6. Practical Recommendations

**For real robot operation:**

1. **Always use compressed image topics** — `/oakd/right/image_raw/compressed` at ~122 KB/s is the only configuration that works reliably over this WiFi.
2. **Avoid streaming raw uncompressed images over WiFi** — even 480p at 30fps requires ~27 MB/s which is 12x beyond what ROS 2 DDS can deliver here.
3. **YOLO should run on-robot (Raspi)** — confirmed `/yolo/yolo_node`, `/yolo/tracking_node`, `/yolo/debug_node` all running on Raspi. Only publish detection results (small messages) over WiFi, not raw images.
4. **Monitor with `ros2 topic bw`** — quick sanity check anytime network feels slow.

---

## 7. Resolution Stress Test — Full Scenario

### Script: Raspi Publisher (`/tmp/big_pub.py`)

Deploy this once on the Raspi via SSH, then reuse for all tests:

```bash
# SSH into Raspi
ssh ubuntu@10.155.234.151

# Create publisher script
cat << 'EOF' > /tmp/big_pub.py
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
import numpy as np
import sys

width  = int(sys.argv[1]) if len(sys.argv) > 1 else 640
height = int(sys.argv[2]) if len(sys.argv) > 2 else 480
fps    = float(sys.argv[3]) if len(sys.argv) > 3 else 30.0

class BigImagePub(Node):
    def __init__(self):
        super().__init__('big_image_pub')
        self.pub = self.create_publisher(Image, '/big_image', 10)
        self.timer = self.create_timer(1/fps, self.cb)
        self.get_logger().info(f'Publishing {width}x{height} @ {fps}fps...')

    def cb(self):
        msg = Image()
        msg.height = height
        msg.width = width
        msg.encoding = 'rgb8'
        msg.step = width * 3
        msg.data = np.random.randint(0, 255, width*height*3, dtype=np.uint8).tobytes()
        self.pub.publish(msg)

rclpy.init()
rclpy.spin(BigImagePub())
EOF
```

### Script: G14 Bandwidth Monitor (`/tmp/bw_monitor.sh`)

```bash
# On G14 — create monitor script
cat << 'EOF' > /tmp/bw_monitor.sh
#!/bin/bash
export ROS_DOMAIN_ID=96
TOPIC=${1:-/big_image}
DURATION=${2:-15}
echo "=== Monitoring $TOPIC for ${DURATION}s ==="
timeout $DURATION ros2 topic bw $TOPIC
echo ""
echo "=== FPS Check ==="
timeout $DURATION ros2 topic hz $TOPIC
EOF
chmod +x /tmp/bw_monitor.sh
```

---

### Test Scenarios — Run in Order

For each test: **start Raspi publisher first, then run G14 monitor.**

#### Test 1 — 1080p @ 30fps
```bash
# [RASPI]
export ROS_DOMAIN_ID=96
python3 /tmp/big_pub.py 1920 1080 30

# [G14]
export ROS_DOMAIN_ID=96
/tmp/bw_monitor.sh /big_image 20
```

#### Test 2 — 720p @ 30fps
```bash
# [RASPI]
export ROS_DOMAIN_ID=96
python3 /tmp/big_pub.py 1280 720 30

# [G14]
export ROS_DOMAIN_ID=96
/tmp/bw_monitor.sh /big_image 20
```

#### Test 3 — 480p @ 30fps
```bash
# [RASPI]
export ROS_DOMAIN_ID=96
python3 /tmp/big_pub.py 640 480 30

# [G14]
export ROS_DOMAIN_ID=96
/tmp/bw_monitor.sh /big_image 20
```

#### Test 4 — 480p @ 3fps (confirm ceiling, not FPS issue)
```bash
# [RASPI]
export ROS_DOMAIN_ID=96
python3 /tmp/big_pub.py 640 480 3

# [G14]
export ROS_DOMAIN_ID=96
/tmp/bw_monitor.sh /big_image 20
```

#### Test 5 — 320x240 @ 30fps (find actual FPS ceiling)
```bash
# [RASPI]
export ROS_DOMAIN_ID=96
python3 /tmp/big_pub.py 320 240 30

# [G14]
export ROS_DOMAIN_ID=96
/tmp/bw_monitor.sh /big_image 20
```

#### Test 6 — OAK-D Compressed Baseline (control/reference)
```bash
# [RASPI] — OAK-D already publishing, nothing to run

# [G14] Terminal 1
export ROS_DOMAIN_ID=96
/tmp/bw_monitor.sh /oakd/right/image_raw/compressed 20

# [G14] Terminal 2 — monitor raw WiFi simultaneously
sudo iftop -i wlp3s0
```

#### Test 7 — iperf3 Raw WiFi Baseline
```bash
# [RASPI]
iperf3 -s

# [G14]
iperf3 -c 10.155.234.151 -t 30 -P 4
```

---

### Expected Results Table (fill in during testing)

| Test | Resolution | FPS Target | Msg Size (MB) | BW Actual | FPS Actual |
|---|---|---|---|---|---|
| 1 | 1920×1080 | 30 | 6.22 | | |
| 2 | 1280×720 | 30 | 2.76 | | |
| 3 | 640×480 | 30 | 0.92 | | |
| 4 | 640×480 | 3 | 0.92 | | |
| 5 | 320×240 | 30 | 0.22 | | |
| 6 | OAK-D compressed | ~6 | ~0.021 | | |
| 7 | iperf3 raw | — | — | | |

---

## 8. Quick Reference Commands

```bash
# Set environment
export ROS_DOMAIN_ID=96
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp

# Check bandwidth
ros2 topic bw /oakd/right/image_raw/compressed

# Check FPS
ros2 topic hz /oakd/right/image_raw/compressed

# Raw WiFi speed test
iperf3 -c 10.155.234.151 -t 30      # from G14
iperf3 -s                            # on Raspi

# Monitor WiFi interface
sudo iftop -i wlp3s0                 # G14
sudo iftop -i wlan0                  # Raspi
```
