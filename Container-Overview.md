<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>

All docker container we provide are available on [DockerHub](https://hub.docker.com/u/jonasfrey96)

Provide docker containers:
| Image Tag:              | Functionality:                                                                        |
|-------------------------|---------------------------------------------------------------------------------------|
| - **ros1_base:**        | Base ROS1 Image to create costume container running Ubuntu 18.04LTS and ROS1 Melodic. |
| - **ros1_ros-sharp:**   | Exposes Docker Network via ROSBridge.                                                 |
| - **ros1_ar_manager:**  | Responsible for managing containers.                                                  |
| - **swagger_server:**   | REST-API Documentation. Offers example REST-Client WebInterface                       |
| - **ros1_anymal:**      | Anymal ROS-package                                                                    |
| - **ros1_ur:**          | Universal Robot ROS-package                                                           |

The **ros1_base** image can be used to create custom docker images with ROS code tailored to your specific needs of the user.
An example extension of the **ros1_base** can be found under ```ROS1/ros1_ur```
Additionally a ```Docker/docker-compose.yml``` is provided to start the complete example based on the prebuilt images on DockerHub. 
The ```Docker/docker-compose-dev.yml``` allows you to build all containers from scratch instead of using the prebuild images on DockerHub. 