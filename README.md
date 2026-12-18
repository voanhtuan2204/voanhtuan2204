# Vo, Anh Tuan, Ph.D.

**Project Manager (SW/AI) · Senior R&D Engineer — Robotics, Physical AI & Control Systems**

Ph.D. in Electrical Engineering with **15+ years of R&D and leadership experience** bridging **Physical AI foundation models (`VLA · VLM · VLN`)**, **low-latency XR teleoperation**, **real-time ROS 2 control**, and **nonlinear/fault-tolerant control** across single- and dual-arm manipulators, mobile humanoids, dexterous hands, and quadruped robots.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anh%20Tuan%20Vo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anh-tuan-vo-37721b11b/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-67%20Papers%20(37%20SCI%2FE)-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=NKDxj6sAAAAJ)
[![Email](https://img.shields.io/badge/Email-voanhtuan2204%40gmail.com-333333?style=flat-square&logo=gmail&logoColor=white)](mailto:voanhtuan2204@gmail.com)

---

## Real-World Robot Demos

> Click any animated preview below to watch the full **720p HD video**.

### 1. Physical AI (`VLA · VLM · VLN`)

| Bimanual Humanoid Manipulation & Sorting | VLA Vision-Language Object Picking |
| :---: | :---: |
| [![Bimanual Sorting](assets/01_physical_ai_bimanual_sorting.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/01_physical_ai_bimanual_sorting.mp4) | [![VLA Object Picking](assets/02_physical_ai_vla_object_picking.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/02_physical_ai_vla_object_picking.mp4) |
| Dual-arm **MOMA** humanoid sorting objects with async **30 Hz** VLA deployment. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/01_physical_ai_bimanual_sorting.mp4) | **YBL** manipulator + dexterous hand autonomous picking (`NVIDIA GR00T`, `π0 / π0.5`). <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/02_physical_ai_vla_object_picking.mp4) |
| **MOMA Bimanual Toolbox Opening & Assembly** | **Vision-Guided Pick-and-Place (Live Perception)** |
| [![MOMA Toolbox](assets/07_physical_ai_moma_toolbox.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/07_physical_ai_moma_toolbox.mp4) | [![Vision Pick and Place](assets/08_physical_ai_vision_pick_place.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/08_physical_ai_vision_pick_place.mp4) |
| Long-horizon dual-arm toolbox opening and tool manipulation on **MOMA**. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/07_physical_ai_moma_toolbox.mp4) | Closed-loop RGB-D vision + dexterous grasping with live camera/inference view. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/08_physical_ai_vision_pick_place.mp4) |
| **Multi-Object VLA Fruit Picking** | **MOMA Dual-Arm Tool Placement** |
| [![VLA Fruit Picking](assets/13_physical_ai_vla_fruit_picking.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/13_physical_ai_vla_fruit_picking.mp4) | [![MOMA Tool Placement](assets/14_physical_ai_moma_tool_placement.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/14_physical_ai_moma_tool_placement.mp4) |
| Multi-step visuomotor grasping and tray sorting on **YBL** + dexterous hand. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/13_physical_ai_vla_fruit_picking.mp4) | Bimanual tool alignment and precision placement inside toolbox tray on **MOMA**. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/14_physical_ai_moma_tool_placement.mp4) |

---

### 2. XR Teleoperation & Dexterous Manipulation

| Bimanual Humanoid VR Teleoperation | Dexterous Hand Tracking Teleop |
| :---: | :---: |
| [![Bimanual VR Teleop](assets/03_teleop_bimanual_vr.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/03_teleop_bimanual_vr.mp4) | [![Dexterous Hand Teleop](assets/04_teleop_dexterous_hand.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/04_teleop_dexterous_hand.mp4) |
| Low-latency **Meta Quest 3 XR** teleop (`Isaac Teleop` + `Zenoh` + `DLS-IK`) on dual-arm platform. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/03_teleop_bimanual_vr.mp4) | Real-time finger-level retargeting to 5-finger dexterous robotic hand (`HX5-D20` / `Agibot`). <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/04_teleop_dexterous_hand.mp4) |
| **Single-Arm + Dexterous Hand XR Teleop** | **Bimanual XR Data Collection (LeRobot Pipeline)** |
| [![Single Arm XR Teleop](assets/09_teleop_arm_hand_xr.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/09_teleop_arm_hand_xr.mp4) | [![Bimanual Data Collection](assets/10_teleop_bimanual_data_collection.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/10_teleop_bimanual_data_collection.mp4) |
| Synchronized **Meta Quest 3** 6-DOF pose-to-velocity & hand retargeting on **YBL** arm. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/09_teleop_arm_hand_xr.mp4) | Recording synchronized multi-camera Vision–State–Action demonstrations on **MOMA**. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/10_teleop_bimanual_data_collection.mp4) |
| **Workstation XR Teleop & Live Telemetry** | **Fine 5-Finger Dexterous Articulation** |
| [![Workstation Telemetry](assets/15_teleop_workstation_telemetry.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/15_teleop_workstation_telemetry.mp4) | [![Finger Articulation](assets/16_teleop_finger_articulation.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/16_teleop_finger_articulation.mp4) |
| Distributed **Jetson + Zenoh** teleop workstation with real-time state monitoring. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/15_teleop_workstation_telemetry.mp4) | High-DOF individual finger tracking and low-latency dexterous hand control. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/16_teleop_finger_articulation.mp4) |

---

### 3. Quadruped Robotics & Autonomy

| Real-Time Quadruped Locomotion | Visual Person Following & VLN |
| :---: | :---: |
| [![Quadruped RL Locomotion](assets/05_quadruped_rl_locomotion.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/05_quadruped_rl_locomotion.mp4) | [![Quadruped Person Following](assets/06_quadruped_person_following.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/06_quadruped_person_following.mp4) |
| **500 Hz** `ros2_control` + **50 Hz** LibTorch `QMOE` RL policy on Jetson Orin (`PREEMPT_RT`). <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/05_quadruped_rl_locomotion.mp4) | Non-RT AI autonomy layer: SLAM, `Nav2`, person tracking/following, gestures & voice-to-goal **VLN**. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/06_quadruped_person_following.mp4) |
| **Visual Target Tracking & Active Following** | **VLM Context-Aware Factory Obstacle Avoidance (1)** |
| [![Target Tracking](assets/11_quadruped_visual_target_tracking.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/11_quadruped_visual_target_tracking.mp4) | [![VLM Obstacle Avoidance 1](assets/12_quadruped_object_interaction.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/12_quadruped_object_interaction.mp4) |
| Real-time RGB-D target detection & reactive velocity tracking on quadruped hardware. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/11_quadruped_visual_target_tracking.mp4) | Real-time **VLM** scene understanding & semantic obstacle avoidance in a factory hall. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/12_quadruped_object_interaction.mp4) |
| **Wide-Area Hall Person Following** | **VLM Context-Aware Factory Obstacle Avoidance (2)** |
| [![Hall Autonomy](assets/17_quadruped_hall_autonomy.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/17_quadruped_hall_autonomy.mp4) | [![VLM Obstacle Avoidance 2](assets/18_quadruped_box_pushing.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/18_quadruped_box_pushing.mp4) |
| Continuous vision-based person following & obstacle avoidance in an open hall. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/17_quadruped_hall_autonomy.mp4) | Context-aware **VLM** reasoning & dynamic re-routing around obstacles in a factory environment. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/18_quadruped_box_pushing.mp4) |

---

### 4. Simulation, Deep RL & Control (`MuJoCo · ROS 2`)

| Deep RL (`PPO`) Pick-and-Place — Samsung FARA AT2 | Samsung FARA AT2 — 3D Trajectory Pick-and-Place |
| :---: | :---: |
| [![DRL PPO FARA](assets/21_sim_drl_ppo_fara_pick_place.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/21_sim_drl_ppo_fara_pick_place.mp4) | [![FARA 3D Trajectory](assets/22_sim_fara_3d_trajectory.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/22_sim_fara_3d_trajectory.mp4) |
| **PPO** deep reinforcement learning policy trained in **MuJoCo** for industrial pick-and-place. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/21_sim_drl_ppo_fara_pick_place.mp4) | Smooth 3D trajectory planning & execution on **Samsung FARA AT2** in **MuJoCo**. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/22_sim_fara_3d_trajectory.mp4) |
| **6-DOF Manipulator — Trajectory-Guided Pick-and-Place** | **6-DOF Manipulator — Multi-Bin Color Sorting** |
| [![6DOF Trajectory Pick](assets/23_sim_6dof_trajectory_pick_place.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/23_sim_6dof_trajectory_pick_place.mp4) | [![6DOF Multi-Bin Sorting](assets/24_sim_6dof_multi_bin_sorting.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/24_sim_6dof_multi_bin_sorting.mp4) |
| Collision-free 3D arc trajectory planning (`MoveIt 2` + `MuJoCo`) with gripper pick-and-place. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/23_sim_6dof_trajectory_pick_place.mp4) | Automated multi-object sorting into color-coded bins in **MuJoCo** simulation. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/24_sim_6dof_multi_bin_sorting.mp4) |
| **3-RRR Planar Parallel Robot — Figure-8 Tracking** | **Deep RL (`PPO`) Random Target Reaching — 6-DOF Arm** |
| [![Parallel Robot Figure-8](assets/25_sim_parallel_robot_figure8.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/25_sim_parallel_robot_figure8.mp4) | [![6DOF PPO Target Reaching](assets/26_sim_6dof_trajectory_tracking.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/26_sim_6dof_trajectory_tracking.mp4) |
| Closed-loop nonlinear control & lemniscate trajectory tracking on a **3-RRR** parallel robot. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/25_sim_parallel_robot_figure8.mp4) | **PPO** deep reinforcement learning policy trained in **MuJoCo** for reaching randomized 3D targets. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/26_sim_6dof_trajectory_tracking.mp4) |
| **14-DOF Bimanual Retargeting (Front View)** | **Dual-Arm IK & Workspace Validation (Overhead)** |
| [![Sim Retargeting Front](assets/19_sim_bimanual_retargeting_front.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/19_sim_bimanual_retargeting_front.mp4) | [![Sim IK Overhead](assets/20_sim_bimanual_ik_overhead.gif)](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/20_sim_bimanual_ik_overhead.mp4) |
| Real-time **Marvin M6S** 14-DOF bimanual XR retargeting validated in simulation. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/19_sim_bimanual_retargeting_front.mp4) | Dual-arm **DLS-IK** workspace verification and collision-free trajectory testing. <br/> [Watch Full HD Video](https://github.com/voanhtuan2204/voanhtuan2204/releases/download/v1.0-demos/20_sim_bimanual_ik_overhead.mp4) |

---

## Core Expertise & Technical Impact

- **VLA Foundation Models & Async Real-Time Deployment**: Benchmarked **12+ VLA & visuomotor policies** (`NVIDIA GR00T`, `π0 / π0.5`, `SmolVLA`, `Diffusion VLA`, `ACT`, `Multitask DiT`, `X-VLA`) and deployed real-robot policies with **FlowDAgger steering**, dual-thread async GPU prefetch, and **30 Hz non-blocking control** (cross-fade chunk blending & EMA safety filtering).
- **Distributed XR Teleoperation & LeRobot Data Pipelines**: Architected multi-node **Jetson (Thor / AGX / Nano / Orin) + Zenoh** pub/sub pipelines uniting Record & Inference modes with **Meta Quest 3 XR** (`Isaac Teleop`, `CloudXR/WebXR`), `MoveIt 2`, and dexterous hands (`ROBOTIS HX5-D20`, `Agibot`).
- **Two-Layer Real-Time Quadruped SW Architecture**: Unified **ROS 2** architecture on **Jetson Orin (`Ubuntu 24.04 PREEMPT_RT`)** separating **500 Hz `ros2_control`** (C++ state machine, IK, 50 Hz LibTorch QMOE RL, `mujoco_ros2_control` sim-to-real parity) from non-RT AI autonomy (3D/2D SLAM, `Nav2`, person following, gesture recognition, and VLN).
- **Robotic Vision & Advanced Control**: RGB-D & 3D LiDAR perception (`RealSense`, `Livox Mid-360S`, SVD hand-eye calibration), nonlinear & fault-tolerant control (`TSMC`, `CTC`, `PINN-SR`), and Deep RL (`PPO`, `SAC+HER`).

---

## Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Physical AI & Control** | `NVIDIA GR00T` · `π0 / π0.5` · `SmolVLA` · `Diffusion VLA` · `ACT` · `LeRobot` · `FlowDAgger` · `VLN` · `LibTorch RL` · `TSMC / CTC / PINN-SR` |
| **Middleware & Teleop** | `ROS 2` (`ros2_control`, `MoveIt 2`, `Nav2`, `SLAM`) · `Zenoh` · `Isaac Teleop` · `Meta Quest 3 XR` · `CloudXR / WebXR` |
| **Simulation & Languages** | `Isaac Sim` · `Isaac Lab` · `MuJoCo` · `Gazebo` · `Python` · `C++` · `MATLAB/Simulink` |
| **Compute & Hardware** | `Jetson Thor / AGX / Orin / Nano (PREEMPT_RT)` · `MOMA Humanoid` · `YBL Cobots` · `Marvin M6S` · `SO-101` · `ROBOTIS HX5-D20` · `RobStride QDD` · `Livox Mid-360S` · `RealSense` |

---

## Publications & Recognition

- **67 Peer-Reviewed Publications** ([Google Scholar](https://scholar.google.com/citations?user=NKDxj6sAAAAJ)): **49 Journal Articles** (`37 SCI(E)`, `10 Scopus`, `2 ESCI`) and **18 Conference Papers** (`15 International`, `3 National`).
- **Editorial & Peer Review**: Special Issue Editor (*Mathematics*, MDPI), Technical Committee Member (MMIE), and Peer Reviewer for **IEEE** and **ISA Transactions**.
- **Selected Awards**: *Editor's Choice Article Award* (*Machines*, 2023) · *Best Paper Award* (ICIC 2019) · *Excellent SCI(E) Paper Award* (BK21PLUS, 2019).
- **Education**: **Ph.D. in Electrical Engineering**, University of Ulsan, Republic of Korea (2016–2021).
