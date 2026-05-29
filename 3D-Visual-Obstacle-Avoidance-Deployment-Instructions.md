**Version:**  Obstacle avoidance 1.0 and Obstacle avoidance 2.0  
**Author:** Junhao Shao (MRDVS), Ruiyang Liu (MRDVS) 
**Contact:** [davidkuul2002@gmail.com]  
**Date:** May 2026

---

## Introduction

Visual obstacle avoidance is a system developed by MRDVS. Based on its self-
developed S-series camera system using TOF-based RGBD cameras, it inte-
grates deep learning and traditional 3D vision algorithms to create a precise,
real-time obstacle avoidance system suitable for diverse scenarios. This system
is configurable on a single device and can be used in multi-device collaboration,
possessing a degree of initiative and predictive capability.


**Key Features:**
- Real-time dynamic detection & tracking
- Adaptive ground detection
- Support for multiple signal outputs (UDP, TCP, API, CAN, IO)
- Multi-device collaborative operation
- Five operational modes with predictive capabilities

---
## Connection settings

- Before connecting the camera, please complete the following setup: The factory default IP address of the camera is 192.168.100.82. Ensure that your local network port (or Ethernet adapter) is configured to be in the same subnet before establishing a connection, as shown in Figure 3.1. 

- Disable the firewall.

- For more details about IP and Firewall configuration, please see the LxCameraViewer use manual at 


## Application Examples

### 1. Autonomous Guided Vehicle (AGV)
As shown in Figure 1, the camera on the autonomous guided vehicle
is installed relatively low. It is recommended to use an S10 series camera and
install it on the front surface of the autonomous guided vehicle in the direction
of movement. When designing the structure, care must be taken to ensure an
unobstructed field of view.

<p align="center">
<img width="541" height="417" alt="Näyttökuva 2026-05-26 kello 16 00 29" src="https://github.com/user-attachments/assets/3d2ad932-317e-4baa-8dd2-10962eb381a9" />
<br>
  <em>Figure 1: Autonomous Guided Vehicle</em>
</p>

### 2. Forklift
For intelligent forklifts, the camera is installed at a higher position.
As shown in Figure 2, the intelligent forklift camera is installed at a relatively
high position. It is recommended to use an S10 series camera, mounted at a
30°-55° downward angle to the forklift mast, so that the edge of the camera’s
field of view is just above the front surface of the forklift. Furthermore, the
camera installation height should not exceed 2 meters.

<p align="center">
<img width="765" height="570" alt="Näyttökuva 2026-05-26 kello 16 00 40" src="https://github.com/user-attachments/assets/606cfd4a-86b8-4c1c-a69d-22e98878c710" />
<br>
  <em>Figure 2: Forklift</em>
</p>

---

## Camera Connection & Settings

Before connecting, ensure your local network port is in the same subnet as the camera's default IP.

### Network Configuration
- **Default Camera IP:** `192.168.100.82`
- **Action:** Disable the firewall on your local machine.

### Steps:
1. Open `LxCameraViewer` software.
2. Navigate to **Other > Network > Camera IP configuration tool**.
3. Edit the IP address, press Enter, and click **Confirm Modification**.
4. The camera will restart automatically.

### Parameter Tuning
Depending on your camera model, adjust the settings as follows:

| Camera Model | Algorithm Version | Recommended Settings |
| :--- | :--- | :--- |
| **S10** | Obstacle Avoidance 1.0 | Set **Glare Level** in 3D Settings to `1`. |
| **S10 Pro** | Obstacle Avoidance 2.0 | Set **Exposure 1** to `650`, **Exposure 2** to `200`. |

> **Note:** For S10 Series, the minimum amplitude in filter settings does not need to be configured unless testing high-reflectivity objects.

---

## ⚙️ Algorithm Configuration

### Step 1: Select Algorithm
Click the **[Algorithm]** button in the toolbar:
- **S10 Cameras:** Select `[Avoid Obstacle]`.
- **Other Models:** Select `[Avoid Obstacle 2.0]`.

### Step 2: Set Working Mode
Choose based on your safety requirements:

- **`WORK FOREVER`:** 
  - Establishes a long-lasting connection.
  - The algorithm runs independently after the startup command.
- **`KEEP HEARTBEAT`:** 
  - **Recommended for safety.** Requires periodic "heartbeat" signals.
  - If the heartbeat stops (e.g., main control crashes), the camera stops outputting data, forcing the robot to halt.

### Step 3: View Control
Use the mouse to manipulate the 3D view:
- **Left Click + Drag:** Rotate the view.
- **Middle Click + Drag:** Move the focal point.
- **Right Click + Drag / Wheel:** Zoom in/out.

---

## 🛠️ Extrinsic Calibration

Proper calibration ensures the point cloud aligns with the real world.

### Key Parameters
| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| **Camera angle Roll** | 180 | Default for upright installation. |
| **Camera angle Pitch** | 90 | Default for upright installation. |
| **Camera Position (x)** | 430 mm | Forward/backward distance from camera to AMR center. |
| **Camera Position (z)** | 120 mm | Vertical distance from lens to ground. |

### Calibration Steps
1.  **Align Manually:** Using the point cloud display, adjust Roll, Pitch, and Position so the generated ground is parallel to the coordinate ground.
2.  **Auto-Fine Tune:** Click **[Calib param]** to let the program automatically correct minor errors.
3.  **Send Parameters:** Click "Send Parameters" to synchronize the settings.

---

## 🚧 Obstacle Avoidance Zone Configuration

Configure the detection zones to define how the robot reacts to obstacles.

### Zone Definitions
- **Warning Distance (Yellow):** Deceleration zone.
- **Alarm Distance (Red):** Full stop zone.
- **Occlusion Distance:** Blind spot (too close to detect).

### Configuration Index
- **Indices 0-6:** Pre-made configuration sets.
- **Indices 6-19:** Customizable sets.
- **Note:** If using **IO** connection, only indices **0, 1, 2, 3** are available.

---

## 🛑 Troubleshooting

### Black Objects (Low Reflectivity)
- **Issue:** TOF cameras struggle with black surfaces (e.g., black pallets).
- **Solution:** 
  - Use **S2max** camera for better low-reflectivity performance.
  - Add high-reflectivity markers (e.g., paint) to dark objects/forks.

### Low Ground Objects
- **No Bounding Box:** Check the `Obstacle Avoidance Height (Z-Lower)` setting. Temporarily set it to `0` to test detection.
- **Box Appears but No Output:** Verify the camera installation height configuration.

### Installation Interference
- Ensure no protective film is on the lens.
- Ensure no protective glass is installed over the lens.
- Verify the mechanical structure does not block the FOV.