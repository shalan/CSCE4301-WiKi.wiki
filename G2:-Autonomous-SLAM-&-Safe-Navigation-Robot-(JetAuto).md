# Project Title: Autonomous SLAM & Safe Navigation Robot (JetAuto)

| Name | GitHub |
| :--- | :--- |
| Mohamed El-Refai | [reffobic](https://github.com/reffobic) |
| Youssef Nader | [Youssefnaderr](https://github.com/Youssefnaderr) |
| Aabed ElGhadban | [AabedCodes](https://github.com/AabedCodes) |
| Ahmed ElFishawy | [fishawiii](https://github.com/fishawiii) |

**Github Repo:** https://github.com/reffobic/JetAuto_Embedded_Project

# 1. The Proposal

## Abstract:
Manual teleoperation of mobile robots for indoor mapping is slow, error-prone, and requires an operator to maintain constant line-of-sight. While the Hiwonder JetAuto platform includes pre-packaged phone-app demos, those turnkey apps lock the hardware ports and do not provide autonomous exploration with multi-sensor safety overrides, pickup/relocalization handling, or a browser-based mission control interface.

Our project strips away Hiwonder's turnkey phone-app service (`start_app_node`) and implements a custom **Embedded Linux / ROS 1 Melodic** autonomous mapping and monitoring system on the JetAuto. The robot autonomously explores unknown indoor spaces using **2D Gmapping SLAM** paired with a custom **Frontier Explorer**, **360° Safe Border** (fusing full-resolution RPLIDAR A1 beams with the Orbbec Astra Pro Plus depth camera and blind-spot memory), **IMU pickup detection** with **2D LiDAR scan-to-map relocalization**, and a zero-dependency **Live Web Dashboard** streamed over the robot's Wi-Fi hotspot.

## Project Objectives:
* Replace Hiwonder's turnkey phone app with a custom autonomous frontier exploration and telemetry stack over ROS 1 Melodic.
* Build a real-time **Live Web Dashboard** (`http://192.168.149.1:8080`) showing the live OccupancyGrid map, LiDAR overlay, RGB/Depth camera feed, battery voltage, and Mecanum drive / E-STOP controls.
* Enforce a **360° Safe Border** fusing 100% of raw LiDAR beams and Astra Pro Plus depth data (with blind-spot memory) so low obstacles like chair legs never clip the chassis.
* Prevent corner oscillation using committed escape hysteresis and frontier blacklisting, and stop automatically once the area is sufficiently mapped.
* Detect hand pickups via the onboard IMU, freeze the map to prevent smearing, and automatically relocalize the robot onto the existing map using 2D LiDAR scan-to-map matching when set back down.

## Functional Requirements:
1. The robot autonomously explores open unmapped frontiers and builds a 2D OccupancyGrid map (`/map`) saved as `.pgm` and `.yaml`.
2. The robot maintains a configurable **Safe Border** (`0.35 m`–`0.90 m`, default `0.55 m`) around its chassis in both autonomous and manual modes.
3. If a browser command stops arriving for `0.6 s` (deadman watchdog) or **E-STOP** (`Space`) is triggered, the motors halt immediately at `20 Hz`.
4. When picked up or tilted (`>16°` on `/imu`), the robot halts motors, pauses Auto Mode, and freezes `/map` updates; when placed back down still for `1.5 s`, it runs 2D LiDAR scan-to-map relocalization.
5. The web dashboard operates 100% offline over the JetAuto's Wi-Fi hotspot (`192.168.149.1`) with zero external pip/npm dependencies.

# 2. System Architecture

## 2.1 Hardware Block Diagram:

```mermaid
flowchart LR
    subgraph SENSORS["SENSORS & PERIPHERALS"]
        L["RPLIDAR A1M8<br/>(UART/USB, 10 Hz)"]
        D["Orbbec Astra Pro Plus<br/>(USB RGB + Depth)"]
        I["Onboard IMU & Encoders<br/>(Expansion MCU)"]
    end
    subgraph JETSON["NVIDIA JETSON (Ubuntu 18.04 / ROS 1 Melodic)"]
        SLAM["Gmapping SLAM + TF + EKF<br/>(/map, /odom, /scan)"]
        BRIDGE["jetauto_web_server.py<br/>(20 Hz Safety, Frontier Explorer, Scan-to-Map Reloc, HTTP)"]
    end
    subgraph ACTUATORS["CHASSIS & UI"]
        M["4x Mecanum Motors<br/>(/jetauto_controller/cmd_vel)"]
        WEB["Browser Mission Control<br/>(index.html @ :8080)"]
    end
    L --> SLAM
    D --> BRIDGE
    I --> SLAM
    SLAM --> BRIDGE
    BRIDGE --> M
    BRIDGE <-->|"REST JSON + MJPEG over Wi-Fi AP"| WEB
```

## 2.2 Subsystem Breakdown:
* **Host OS & ROS 1 Stack (`jetauto_slam`):** Runs `rplidarNode`, `orbbec_camera_node`, `ekf_localization` (fusing wheel odometry `/odom_raw` and `/imu`), and `slam_gmapping` to publish `/map` (`0.05 m/pixel`).
* **Mission Control & Safety Bridge (`web_dashboard/jetauto_web_server.py`):** Multi-threaded Python HTTP + `rospy` node running a `20 Hz` control/safety loop, `0.6 s` deadman watchdog, Safe Border fusion, autonomous frontier explorer, and scan-to-map relocalizer.
* **Vision & Depth Streamer:** Subscribes to `/depth_cam/rgb/image_raw` and `/depth_cam/depth/image_raw` (with UVC `/dev/video*` fallback) to serve live MJPEG RGB or colorized Depth heatmaps (`/api/camera.mjpg`).
* **Web Frontend (`web_dashboard/index.html`):** HTML5 `<canvas>` live map & LiDAR renderer, Mecanum drive pad (`WASD` + `QE`), **Start/Stop Auto**, **Reset Map**, **Save Map**, **Set Pose**, **Auto Re-localize**, **Safe Border slider**, and **E-STOP**.

# 3. Hardware Design

## 3.1 Component Selection:
* **Hiwonder JetAuto Platform:** Pre-assembled 4-wheel Mecanum chassis with an NVIDIA Jetson SBC and dual-controller expansion board (MCU + IMU + Hall encoders + buzzer + LEDs + OLED).
* **RPLIDAR A1M8:** 360° 2D laser scanner (`10 Hz` Boost mode, `12 m` max range, firmware `1.29`) used for SLAM mapping, frontier detection, and 360° Safe Border checks.
* **Orbbec Astra Pro Plus (`2bc5:050f`):** Structured-light RGB-D camera publishing `/depth_cam/rgb/image_raw` and `/depth_cam/depth/image_raw` (`16UC1` millimeter depth) for detecting low obstacles below/above the LiDAR slice.

## 3.2 Interfaces & ROS Topic Connections:

| Subsystem | Interface / Topic | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| LiDAR | `/scan` (`sensor_msgs/LaserScan`) | Input | Full-resolution 360° Safe Border (`±60°` front, sides, rear) & map overlay |
| Depth Camera | `/depth_cam/rgb/image_raw`, `/depth_cam/depth/image_raw` | Input | Live MJPEG stream, depth heatmap, 5th-percentile front obstacle distance |
| Odometry & TF | `/odom`, `/tf` (`map` → `base_footprint`) | Input | Robot `(x, y, yaw)` pose & velocity telemetry |
| IMU | `/imu` (`sensor_msgs/Imu`) | Input | Pickup/tilt detection (`>16°` or acceleration spike) |
| Battery | `/ros_robot_controller/battery` (`std_msgs/UInt16`) | Input | Live battery voltage readout (mV → V) |
| Map | `/map` (`nav_msgs/OccupancyGrid`) | Input | Live 2D map streaming & frontier exploration |
| Motors | `/jetauto_controller/cmd_vel`, `/cmd_vel` (`geometry_msgs/Twist`) | Output | `20 Hz` velocity commands, Safe Border clamp & E-STOP override |
| Relocalization | `/initialpose` (`geometry_msgs/PoseWithCovarianceStamped`) | Output | Publishes relocalized or user-dragged pose |

## 3.3 Bill of Materials (BOM):
Provided as a lab kit (**Hiwonder JetAuto** with NVIDIA Jetson, RPLIDAR A1M8, Orbbec Astra Pro Plus, Mecanum chassis, and LiPo battery).

# 4. Software Implementation

## 4.1 Software Architecture:
The custom software runs natively on the JetAuto host (Ubuntu 18.04, ROS 1 Melodic, Python 2.7/3 compatible) with **zero external pip or npm dependencies**, ensuring instant offline deployment over the robot's built-in Wi-Fi hotspot (`192.168.149.1`).

* **Backend (`web_dashboard/jetauto_web_server.py`):** Thread-safe `JetAutoBridge` class with ROS subscribers, `20 Hz` `rospy.Timer` control loop, background MJPEG vision thread, and `ThreadingHTTPServer` serving REST endpoints (`/api/state`, `/api/map`, `/api/cmd_vel`, `/api/estop`, `/api/auto_mode`, `/api/reset_map`, `/api/save_map`, `/api/relocalize`, `/api/set_pose`, `/api/safe_border`, `/api/camera_mode`, `/api/cliff_guard`).
* **Frontend (`web_dashboard/index.html`):** Single-file responsive dark-mode dashboard polling `/api/state` at `10 Hz` and fetching `/api/map` only when `map_version` increments.

## 4.2 Flowcharts & State Machines:

### Autonomous Frontier Explorer & Safe Border Loop (`20 Hz`)

```mermaid
flowchart TD
    T([20 Hz Timer Tick]) --> P{"Picked Up<br/>or E-STOP?"}
    P -- Yes --> Z["Publish 0 m/s<br/>Freeze /map"]
    P -- No --> B{"Front < Safe Border<br/>(LiDAR + Depth)?"}
    B -- Yes --> ESC["Lock turn direction<br/>Spin until >= Border + 0.22m<br/>Blacklist spot after 2 blocks"]
    B -- No --> F["Find clear-LOS frontier<br/>(>=5 unknown cells, 45cm wall clearance)"]
    F --> D{"Map grew >=60 cells<br/>in last 22s?"}
    D -- No --> STOP["Auto-finish:<br/>Stop Auto Mode"]
    D -- Yes --> GO["Drive 0.15 m/s toward frontier<br/>+ side-wall repulsion"]
```

## 4.3 Key Algorithms:

### 1. 360° Safe Border + Depth Blind-Spot Memory
* Checks **100% of raw LiDAR beams** (no downsampling for safety) across a wide `±60°` front cone plus left/right/rear zones.
* Samples the Astra Pro Plus depth image (`rows 25%–78%`, `cols 12%–88%`) using the **5th percentile** distance to catch thin chair legs.
* Because structured-light depth cameras go blind below `~0.45 m` (pixels drop to `0`), `_on_ros_depth` latches any close obstacle (`<= border + 0.15 m`) for **`1.5 s`** so the robot never forgets a chair leg when it enters the blind spot.

### 2. Smart Frontier Explorer with Blacklisting & Auto-Finish
* Filters out corner/wall noise by requiring **45 cm wall clearance** (`9` cells) and `>= 5` unknown neighbors, and prefers frontiers with a clear straight line-of-sight (`_has_clear_line`).
* If a frontier is blocked twice or shows `< 0.35 m` progress over `8 s`, it is **blacklisted** (`1.0 m` exclusion radius) so the robot immediately tries another path.
* Stops automatically if `< 60` new free cells (`0.15 m²`) are discovered over `22 s`.

### 3. Coarse-to-Fine 2D LiDAR Scan-to-Map Relocalization
* When `_on_imu` detects pickup/tilt (`>16°` or acceleration spike), `/map` updates freeze and Auto Mode pauses.
* After the robot is set down still for `1.5 s`, `_match_scan_to_map` builds a 2-cell dilated wall score map and evaluates live LiDAR endpoints across **24 coarse angles (`15°` steps)** on free-space candidates, followed by a **fine search (`±15 cm`, `3°` steps)** to recover `(x, y, yaw)` and apply the rigid transform correction.

# 5. Testing, Validation & Debugging

## 5.1 Challenges & Solutions:

### Challenge 1: Dual-ROS Environment (`ubuntu` vs `jetauto`) & Turnkey App Lock
**Problem:** SSH/NoMachine logins with `ubuntu` failed, and Hiwonder's `start_app_node` service locked the LiDAR and motor ports on boot.
**Solution:** Identified that the Jetson host runs Ubuntu 18.04 / ROS 1 Melodic as `jetauto` (while the desktop terminal opens a ROS 2 Humble Docker container as `ubuntu`). Stopping `start_app_node` (`sudo systemctl stop start_app_node`) cleanly freed all sensors for our custom stack.

### Challenge 2: Depth Camera Topic & Missing `/dev/video*`
**Problem:** `orbbec_camera_node` claimed the USB device directly (no `/dev/video*`) and published RGB frames on `/depth_cam/rgb/image_raw` instead of `/depth_cam/color/image_raw`.
**Solution:** Subscribed to both `/depth_cam/rgb/image_raw` and `/depth_cam/color/image_raw` with multi-encoding decoding (`rgb8`, `bgr8`, `yuyv`, `mono8`) plus UVC fallback.

### Challenge 3: Autonomous Mode Corner Loops & Chasing Mapped Corners
**Problem:** `explore_lite` had no `move_base` target under `slam.launch`, and early reactive avoidance flipped left/right endlessly in corners or chased 1-pixel shadow noise behind walls.
**Solution:** Built a standalone Frontier Explorer directly in `jetauto_web_server.py` with **45 cm wall clearance**, **committed corner-escape hysteresis** (locks one turn direction until front `>= border + 0.22 m`), and **frontier blacklisting**.

### Challenge 4: Chair Legs Disappearing in Depth Blind Spot
**Problem:** Low chair legs dropped below the Astra Pro Plus minimum range (`~0.45 m`) right before impact, and downsampled LiDAR missed thin legs.
**Solution:** Switched safety checks to **100% of raw LiDAR beams** across `±60°` and added **`1.5 s` depth blind-spot latching**.

### Challenge 5: Smooth Lab Floors Appearing Black (`0`) in Depth View
**Problem:** A cliff-detection rule treating `0`-depth floor pixels as drops caused false spinning on smooth/tiled floors due to shallow grazing IR reflection.
**Solution:** Removed the black-floor cliff trigger so Cliff Guard only triggers on positively measured `>2.0 m` drops (`OFF` by default; downward GPIO IR sensors recommended for Phase 2).

# 6. Results & Demonstration

## 6.1 Sample SLAM Map (Department Hallway & Embedded Systems Lab):
Captured live by our JetAuto using Gmapping + RPLIDAR A1 (`0.05 m/pixel` resolution):

![Department Hallway and Embedded Systems Lab SLAM Map](https://raw.githubusercontent.com/reffobic/JetAuto_Embedded_Project/main/maps/department_hallway_and_lab.png)

## 6.2 Video Demonstration:
* **Live Autonomous SLAM & Mission Control Demo:** [VideoEmbedded.mp4 (Google Drive)](https://drive.google.com/file/d/1oOBoWMi-1Y8_LlCPBh5Lax1o7mfi8RNG/view?usp=drivesdk)

# 7. Project Management

## 7.1 Division of Labor:

| Member | Contributions |
| :--- | :--- |
| Mohamed El-Refai | Led system architecture, set up the GitHub repository, audited the JetAuto dual-ROS environment, built the ROS 1 backend (`jetauto_web_server.py`) and Mission Control web UI (`index.html`), and implemented the 360° Safe Border, IMU pickup pause, and 2D LiDAR scan-to-map relocalization |
| Youssef Nader | Co-led ROS 1 SLAM integration and autonomous frontier exploration tuning, calibrated sensor/camera topics (RPLIDAR A1 & Astra Pro Plus), conducted live hallway/lab mapping runs, and assisted with debugging corner-escape and frontier blacklisting |
| Aabed ElGhadban | Assisted with hardware setup, battery/chassis checks during lab testing, and reviewed project documentation and Wiki formatting |
| Ahmed ElFishawy | Assisted with physical obstacle-course/hallway test runs, presentation slides preparation, and final demo support |

## 7.2 Timeline:

| Date | Milestone | Who |
| :--- | :--- | :--- |
| November 26–27, 2026 | Audited JetAuto dual-ROS image, ran clean Gmapping SLAM, built Mission Control Web Dashboard & Frontier Explorer | Mohamed El-Refai & Youssef Nader |
| December 1, 2026 | Integrated Astra Pro Plus RGB/Depth stream, 360° Safe Border with blind-spot memory, IMU pickup pause, 2D scan-to-map relocalization & frontier blacklisting | Mohamed El-Refai & Youssef Nader |
| December 9, 2026 | Final hallway/lab testing, documentation, slides & Wiki submission | All |

# 8. Appendices & References

## 8.1 Source Code Repository:
https://github.com/reffobic/JetAuto_Embedded_Project

## 8.2 Presentation Slides:
[JetAuto Presentation (`JetAuto.pptx`)](https://docs.google.com/presentation/d/1SsR9zbP9dY2CKxKwV3ZIpJetwoPc1nyM/edit?usp=drivesdk&ouid=102404264257450718763&rtpof=true&sd=true)

## 8.3 References:
* [ROS 1 Melodic Documentation (`rospy`, `gmapping`, `map_server`, `tf`)](http://wiki.ros.org/melodic)
* [Hiwonder JetAuto Documentation](https://www.hiwonder.com)
* [Orbbec Astra Pro Plus SDK / `orbbec_camera` ROS Package](https://github.com/orbbec/OrbbecSDK_ROS1)
