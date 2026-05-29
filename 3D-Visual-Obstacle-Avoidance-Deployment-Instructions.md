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

## Connection settings

- Before connecting the camera, please complete the following setup: The factory default IP address of the camera is 192.168.100.82. Ensure that your local network port (or Ethernet adapter) is configured to be in the same subnet before establishing a connection. 

- Disable the firewall.

- For more details about IP and Firewall configuration, please see the LxCameraViewer use manual at https://github.com/Lanxin-MRDVS/CameraSDK/wiki/LxCameraViewer-User-Manual 


## Initial setup 

After completing the IP and Gateway configurations above, launch the LxCameraViewer again, and the software will automatically detect cameras on the current network segment. Click to open a camera, and the depth image and point cloud will be displayed automatically, as shown in Figure 3.

<p align="center">
<img width="1908" height="1021" alt="PixPin_2026-05-27_10-36-21" src="https://github.com/user-attachments/assets/b2614ba2-faea-40a6-9a3f-2eefa2faf8b1" />
<br>
  <em>Figure 3: LxCameraViewer Display</em>
</p>


For S10 cameras using Obstacle Avoidance 1.0, after opening the camera, click
the [Basic] button on the top toolbar as shown in Figure 4. The basic camera
settings will then appear in the status panel on the right, as shown in Figure 4.
Scroll down and expand the 3D Settings and Filtering menus to adjust the cam-
era parameters. The minimum amplitude in the filter settings is recommended
to be set between 10 and 20. (Note for S10 Series: You only need to set the
Glare Level in 3D Settings to 1; the minimum amplitude value does not need
to be configured. When testing high-reflectivity objects, you can also turn the
Glare value to 2 or 3 based on your needs.) For non-standard vehicle installations and parameter configurations, please contact MRDVS technical support.

<p align="center">
<img width="1441" height="766" alt="Näyttökuva 2026-05-29 kello 12 13 56" src="https://github.com/user-attachments/assets/55a6def7-247f-4826-a4c5-7ab4dd2f7cc1" />
<br>
  <em>Figure 4: Initial setup</em>
</p>


> **Note:** For S10 Series, the minimum amplitude in filter settings does not need to be configured unless testing high-reflectivity objects.

---

## Algorithm Configuration

Depending on your camera model, choose the right algorithm:
| Camera Model | Algorithm Version |
| :--- | :--- | 
| **S10** | Obstacle Avoidance 1.0 | 
| **S10 Pro** | Obstacle Avoidance 2.0 | 

### Step 1: Select Algorithm
After completing the camera parameter configuration, click the [Algorithm] but-
ton. The algorithm settings will appear in the status panel on the right, as shown
in Figure 7. Select [Avoid Obstacle] for S10 cameras, and [Avoid Obstacle 2.0]
for all other models. Please note that the version number is displayed only for
[Avoid Obstacle 2.0]; it is not visible for [Avoid Obstacle 1.0].

### Step 2: Set Working Mode
Set Working mode to [WORK FOREVER] or [KEEP HEARTBEAT] based on
your need as shown in Figure 8.
The [KEEP FOREVER] mode will establish a long-lasting SDK, TCP/UDP
channel between LxCameraViewer and camera system, after the LxCamer-
aViewer sends a startup command once to the camera system, the avoidance
algorithm in the camera system will continue to run independently and out-
putting data.
The [KEEP HEARTBEAT] mode add a security confirmation mechanism. The
LxCameraViewer not only has to send the start command, but also has to send alight-weight data package to the camera system every fixed time interval. After
the camera receives the heart leap package, it will reply to the LxCameraViewer
and tell it that the camera system is still alive, and continue to operate and output data. If the camera system hasn’t receive any heartbeat package from the
LxCameraViewer in a fixed time interval, it will assume the connection is lost,
and stop outputing data. Suppose the robot’s main control computer suddenly
crashes, the program fails, or the network cable is accidentally unplugged, pre-
venting LxCameraViewer from sending heartbeat packets. Once the camera
stops receiving these heartbeats, it will assume that the ’brain’ has gone offline
and proactively stop outputting obstacle avoidance data, thereby bringing the
robot to a halt and preventing serious accidents.

Note: The S10 camera does not support the fan-shaped obstacle avoidance zone
type. Using it may cause deviations in the obstacle avoidance results


---

##  Extrinsic Calibration

Proper calibration ensures the point cloud aligns with the real world.

### Key Parameters

| Parameter | Value | Description |
| :--- | :---: | :--- |
| **Camera angle Roll** | 180 | Camera extrinsics: Roll angle. For a standard upright camera installation, the default value is 180. |
| **Camera angle Pitch** | 90 | Camera extrinsics: Pitch angle. For a standard upright camera installation, the default value is 90. |
| **Camera angle Yaw** | 90 | Camera extrinsics: Yaw angle. The default value is 90. |
| **Camera Position (x)** | 430 | The forward/backward distance between the camera and the AMR, measured in millimeters. The default value is 430. |
| **Camera Position (y)** | 0 | The left/right lateral offset of the camera relative to the AMR's centerline. Set this value to 0 if the camera is mounted exactly in the center. Measured in millimeters. |
| **Camera Position (z)** | 120 | The vertical distance from the camera lens to the ground. Measured in millimeters. The default value is 120. |

### Calibration Steps

### Step 1: View Control
Use the mouse to manipulate the 3D view:
- **Left Click + Drag:** Rotate the view.
- **Middle Click + Drag:** Move the focal point.
- **Right Click + Drag / Wheel:** Zoom in/out.

### Step 2:
When the camera is mounted on the front surface of the AGV, disable all other
image displays and use only the point cloud to modify the camera parameters.
Modify the camera orientation by changing the [Camera position (z)], [Camera
angle Roll], [Camera angle Pitch] and [Camera angle Yaw], so that the gound
generated by point cloud image keeps as parallel as possible with the Coordinates
ground, for example shown as Figure 10.

### Step 3: 
Click the [Calib param] so that the program automatically fine-tune the camera
parameters and ensures the possible error is corrected as shown in blue box in
figure 11 and 12. Once the point cloud image and obstacle avoidance zone over-
laps correctly, click ”Send Parameters” to synchronize the extrinsic calibration
parameters with other configurations.




---

## Obstacle Avoidance Zone Configuration

### Parameter Definitions

| Parameter Name | Value | Parameter Definition |
| :--- | :---: | :--- |
| **Warning Distance (X-Far)** | 2000 | Obstacle avoidance range; distance from the vehicle center in the x-direction. Obstacles beyond this distance are considered safe; the area between Warning Distance x(Far) and Alarm Distance x(Medium) is treated as a warning zone for deceleration, displayed as a yellow area on the interface. Unit: mm. |
| **Alarm Distance (X-Medium)** | 1500 | Obstacle avoidance range; distance from the vehicle center in the x-direction. Obstacles closer than this distance trigger an alarm and stop, displayed as a red area on the interface; the area between Alarm Distance x(Medium) and Warning Distance x(Near) is treated as an alarm zone for obstacle avoidance, displayed as a red area. Unit: mm. |
| **Occlusion Distance (X-Near)** | 600 | Occlusion range; the area closer than Occlusion Distance x(Near) in the x-direction is a blind spot where obstacle avoidance is not possible. Unit: mm. |
| **Avoidance Range Left (Y-Left)** | -810 | Obstacle avoidance range; distance to the left of the vehicle center in the y-direction. Unit: mm. |
| **Avoidance Range Right (Y-Right)** | 1270 | Obstacle avoidance range; distance to the right of the vehicle center in the y-direction. Unit: mm. |
| **Avoidance Range Bottom (Z-Bottom)** | 10 | Obstacle avoidance range; height from the ground. Points below this height are ignored. If set too low, it may cause false alarms due to ranging errors; if set too high, it may filter out larger ground obstacles leading to missed detections. Unit: mm. |
| **Avoidance Height Top (Z-Top)** | 1500 | Obstacle avoidance range; height from the ground. Points above this height are ignored. Unit: mm. |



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