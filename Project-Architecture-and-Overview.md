# Architecture

The architecture of this framework is split into two main parts:
1. Off-Device
2. AR-HMD

The Off-Device (1) is a hardware (Server, PC, ...) hosting containers (3), (4) and (5). The AR-HMD is an Augmented Reality Head Mounted Device running a Unity-Application.
These are the nubmered components of the architecture:

(1)  Off-Device:  Hardware that hosts containers for com-putationally costly tasks

(2)  AR-HMD: Standard Augmented Reality devices run-ning Unity

(3)  AR Manager: A server accepting client requests, con-taining system configurations and managing the frame-work’s containers. Launches & stops containers. Mon-itors & publishes the system’s state

(4)  ROS Component:  Container composed of ROS pack-ages that launch ROS nodes (robots, sensors, ...)

(5)  Communication:  Communication endpoint providingWebSocket and REST endpoints to communicate withthe HMD, enabling communication between all com-ponents

(6)  AR.Base:  Communication, URDF state synchroniza-tion, Hologram management

(7)  AR.Data: Interactive live data visualization

(8)  AR.Sensor:   LiDAR  (2D/3D)  &  Camera  simulation,parameter adjustment, prototyping

![Architecture](images/Architecture_use_case.png) 
