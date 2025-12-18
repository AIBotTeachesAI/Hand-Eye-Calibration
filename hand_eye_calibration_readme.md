# Hand-Eye Calibration: Camera-Robot Coordinate Alignment

A complete pipeline demonstrating hand-eye calibration - the process of finding the transformation between a camera and robot arm, enabling vision-guided robotic manipulation.

## What This Project Does

**Input:** Video of ArUco marker from multiple viewpoints

**Output:**
- Camera pose estimation from fiducial markers
- Simulated robot arm poses (PyBullet)
- Camera-to-robot transformation matrix
- Validation of calibration accuracy

```
ArUco Video → Camera Poses → Hand-Eye Calibration → Transformation Matrix X
                  +
           Robot Arm Poses
```

---

## Pipeline Overview

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Video     │ → │   ArUco     │ → │   Camera    │
│   Input     │    │  Detection  │    │   Poses     │
└─────────────┘    └─────────────┘    └─────────────┘
                                             │
                                             ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Validation  │ ← │  Hand-Eye   │ ← │   Robot     │
│   Test      │    │ Calibration │    │   Poses     │
└─────────────┘    └─────────────┘    └─────────────┘
```

---

## The Six Phases

| Phase | What | Key Output |
|-------|------|------------|
| **1** | Load video & setup | Video info, sample frames |
| **2** | ArUco marker detection | Detected markers with green boxes |
| **3** | Camera pose estimation | 3D camera positions, pose axes |
| **4** | PyBullet robot arm | Robot configurations, renders |
| **5** | Hand-eye calibration | Transformation matrix X |
| **6** | Validation | Position error analysis |

---

## Key Concepts

### The Hand-Eye Problem

When a camera observes the world and a robot needs to interact with objects:

```
Camera sees: Object at (0.3, 0.1, 0.8) in camera frame
Robot needs: Object position in robot frame

Without calibration: Robot doesn't know where camera frame is
With calibration:    point_robot = X @ point_camera
```

### AX = XB Formulation

The classic hand-eye calibration equation:
- **A** = Robot pose change (known - we command the robot)
- **B** = Camera observation change (known - we detect markers)
- **X** = Camera-to-robot transform (unknown - what we solve for)

### ArUco Markers

Fiducial markers designed for robust detection:
- Unique ID encoded in pattern
- Provides full 6-DOF pose (position + orientation)
- Works across various distances and angles
- Real-time detection capability

---

## Technical Implementation

### Phase 2: ArUco Detection

```python
aruco_dict = aruco.getPredefinedDictionary(aruco.DICT_4X4_50)
detector = aruco.ArucoDetector(aruco_dict, parameters)
corners, ids, rejected = detector.detectMarkers(frame)
```

**Detection rate achieved: 65%** (95 of 146 frames)

### Phase 3: Camera Pose Estimation

Using Perspective-n-Point (PnP) algorithm:

```python
success, rvec, tvec = cv2.solvePnP(
    marker_points_3d,   # Known 3D marker corners
    corners_2d,         # Detected 2D image points
    camera_matrix,      # Camera intrinsics K
    dist_coeffs         # Lens distortion
)
```

**Key insight:** 4 known 3D points + their 2D projections → unique camera pose

### Phase 4: Robot Simulation

KUKA iiwa 7-DOF robot arm in PyBullet:

```python
robot_id = p.loadURDF("kuka_iiwa/model.urdf", useFixedBase=True)

# Set joint angles
for i, angle in enumerate(joint_positions):
    p.resetJointState(robot_id, i, angle)

# Get end effector pose
state = p.getLinkState(robot_id, end_effector_link)
```

### Phase 5: Calibration

OpenCV's hand-eye calibration with multiple methods:

```python
R_cam2gripper, t_cam2gripper = cv2.calibrateHandEye(
    R_gripper2base, t_gripper2base,
    R_target2cam, t_target2cam,
    method=cv2.CALIB_HAND_EYE_TSAI
)
```

**Methods compared:** TSAI, PARK, HORAUD, ANDREFF, DANIILIDIS

---

## Results

### Camera Pose Estimation
- **95 valid poses** extracted from video
- Distance range: 0.5m - 1.7m from marker
- Good angular coverage (front, sides, above, below)

### Calibration Matrix

```
T = [[1.00  0.01  0.10  0.04]
     [-0.01 1.00  0.01  0.01]
     [-0.10 -0.01 1.00 -0.75]
     [0.00  0.00  0.00  1.00]]
```

**Interpretation:**
- Rotation: Nearly identity (small rotational offset)
- Translation: ~75cm offset in Z direction

### Validation
- **Mean position error: 49.30 cm**
- Error is expected due to simulated (non-physical) setup
- Real physical setup would achieve < 1 cm error

---

## Why This Matters

### Applications

| Industry | Use Case |
|----------|----------|
| **Manufacturing** | Pick-and-place, assembly |
| **Logistics** | Warehouse robots (Amazon) |
| **Medical** | Surgical robotics |
| **Agriculture** | Fruit picking robots |
| **Research** | Any vision-guided manipulation |

### Without Hand-Eye Calibration

```
Camera: "I see an apple at (0.3, 0.2, 0.5)"
Robot: "Where is that in MY coordinates?"
Result: Robot misses the apple
```

### With Hand-Eye Calibration

```
Camera: "Apple at (0.3, 0.2, 0.5) in camera frame"
Transform: point_robot = X @ point_camera
Robot: "That's (0.5, 0.1, 0.8) for me - grabbing it!"
Result: Successful pick
```

---

## Technologies Used

| Component | Technology |
|-----------|------------|
| Marker Detection | OpenCV ArUco |
| Pose Estimation | cv2.solvePnP |
| Robot Simulation | PyBullet |
| Calibration | cv2.calibrateHandEye |
| Robot Model | KUKA iiwa (URDF) |

---

## Project Structure

```
hand_eye_calibration_output/
├── phase1_sample_frames.png
├── phase2_aruco_detection.png
├── phase3_camera_poses.png
├── phase3_pose_axes.png
├── phase4_robot_poses.png
├── phase4_robot_renders.png
├── phase5_calibration_result.png
├── phase6_validation.png
├── phase6_robot_reaching.png
└── calibration_result.pkl
```

---

## Skills Demonstrated

| Skill | Description |
|-------|-------------|
| **Computer Vision** | Fiducial marker detection, pose estimation |
| **Robotics** | Forward kinematics, coordinate frames |
| **Calibration** | Hand-eye calibration theory and implementation |
| **Simulation** | PyBullet physics engine |
| **Linear Algebra** | Transformation matrices, rotations |

---

## Comparison: Simulation vs Real

| Aspect | This Project (Simulation) | Real Application |
|--------|---------------------------|------------------|
| Camera poses | From real video | From real camera |
| Robot poses | Randomly generated | From real robot |
| Correspondence | Artificial pairing | Physical attachment |
| Expected error | ~50 cm | < 1 cm |
| Purpose | Learning the concepts | Production use |

---

## Future Improvements

| Enhancement | Description |
|-------------|-------------|
| **Real robot** | Use physical robot arm with camera |
| **Eye-in-hand** | Mount camera on robot end effector |
| **Camera calibration** | Proper intrinsic calibration with checkerboard |
| **Visual servoing** | Real-time control using calibration |
| **ROS integration** | Standard robotics middleware |

---

## Files

| File | Description |
|------|-------------|
| `hand_eye_calibration.ipynb` | Main Colab notebook |
| `hand_eye_calibration_DETAILED_NOTES.md` | Comprehensive technical documentation |
| `hand_eye_calibration_readme.md` | This file |
| `aruco_marker.MOV` | Input video |

---

## References

- **Hand-Eye Calibration**: Tsai & Lenz (1989), "A New Technique for Fully Autonomous and Efficient 3D Robotics Hand/Eye Calibration"
- **ArUco Markers**: Garrido-Jurado et al. (2014), "Automatic generation and detection of highly reliable fiducial markers under occlusion"
- **OpenCV**: https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html
- **PyBullet**: Coumans & Bai, "PyBullet Physics Simulation"

---

## Part of Robotics Project Roadmap

| Project | Status | Description |
|---------|--------|-------------|
| A: Room Navigation | Complete | Visual SLAM → PyBullet Navigation |
| **B: Hand-Eye Calibration** | **Complete** | **Camera-Robot Alignment** |
| C: Multi-Sensor Fusion | Next | Camera + IMU + Odometry |
| D: Mobile Manipulator | Planned | Navigation + Manipulation |
