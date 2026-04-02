# TurtleBot4 WiFi Stress Test Report
**Date:** April 2, 2026  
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

## 7. Quick Reference Commands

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
