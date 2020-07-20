<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>
We provide multiple Docker Images in ```Docker``` showing the full functionality of our framework.

### Provided Images Overview 
- **ros1_base:** Base ROS1 Image to create costume container running Ubuntu 18.04LTS and ROS1 Melodic
- **ros1_ros-sharp:** Exposes Docker Network via ROSBridge
- **ros1_ar_manager:** Responsible for managing containers.  
- **swagger_server:** REST-API Documentation. Offers example REST-Client WebInterface
- **ros1_anymal:** Anymal ROS-package
- **ros1_ur:** Universal Robot ROS-package

The **ros1_base** image can be used to create custom docker images with ROS code tailored to your specific needs of the user.
An example extension of the **ros1_base** can be found under ```ROS1/ros1_ur```
Additionally a ```Docker/docker-compose.yml``` is provided to start the complete example system and build all related containers.