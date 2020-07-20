# Architecture

The architecture of this framework is split into two main parts:
1. Off-Device
2. AR-HMD

The Off-Device (1) is a hardware (Server, PC, ...) hosting containers (3), (4), and (5). The AR-HMD is an Augmented Reality Head Mounted Device running a Unity-Application.
These are the numbered components of the architecture:

(1)  Off-Device:  Hardware that hosts containers for computationally costly tasks

(2)  AR-HMD: Standard Augmented Reality devices running Unity

(3)  AR Manager: A server accepting client requests, containing system configurations, and managing the framework's containers. Launches & stops containers. Monitors & publishes the system’s state

(4)  ROS Component:  Container composed of ROS packages that launch ROS nodes (robots, sensors, ...)

(5)  Communication:  Communication endpoint providing WebSocket and REST endpoints to communicate with the HMD, enabling communication between all components

(6)  AR.Base:  Communication, URDF state synchronization, Hologram management

(7)  AR.Data: Interactive live data visualization

(8)  AR.Sensor:   LiDAR  (2D/3D)  &  Camera  simulation,parameter adjustment, prototyping

![Architecture](images/Architecture_use_case.png) 
