<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>
## Docker compose

The easiest way to manage and run multiple containers is by using docker-compose.
You can create one yaml-file that includes the configuration for all containers.

We provided one yaml file for using prebuild docker images from DockerHub and a development yaml file that builds each image from scratch.

### PreBuild Images: 
Simply run:
``` bash 
cd Docker
sudo docker-compose up
```
to pull the prebuild images from DockerHub and start the demo application.

### Development:
Building the docker containers: 
``` bash 
cd Docker
sudo docker-compose -f ./docker-compose-dev.yml build
```
Running all containers:
``` bash
sudo docker-compose -f ./docker-compose-dev.yml up
```

### Closer look at the docker-compose file:

``` yaml
version: '3.7'
services:
  ros1_base:
    image: jonasfrey96/ros1_base:1.0
    container_name: ros1_base
    networks:
      - rosnet
    ...

  ros1_ros-sharp:
    depends_on: [ros1_base]
    image: jonasfrey96/ros1_ros-sharp:1.0
    container_name: ros1_ros-sharp
    networks:
      - rosnet
  ...
  ...
  ros1_ar_manager:
    depends_on: [ros1_ur_rossharp]
    image: jonasfrey96/ros1_ar_manager:1.0
    container_name: ros1_ar_manager
    environment:
      - "ROS_MASTER_URI=http://ros1_base:11311" 
    tty: true
    networks:
      - rosnet
    volumes:
       - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - 5000:5000
    restart: always
    command:
      - "/bin/bash" 
      - "-c" 
      - "source /opt/ros/melodic/setup.bash && \
        cd /home/ARbotics/AR_Manager && \
        python3 src/main.py"
        
  swagger_server:
    image: swaggerapi/swagger-ui
    container_name: swagger_server
    ports:
      - "5001:8080"
    volumes:
      - "./swagger_config:/foo"
    environment:
     - SWAGGER_JSON=/foo/AR-Manager_swagger_cfg.json

networks:
  rosnet:
    driver: bridge

volumes:
   MeshVolume:
```

#### Networking:
We have chosen to establish connectivity within the containers by a bridge network **rosnet**. This bridge network is isolated from the host machine. By looking at the docker-compose.yml ports argument for each service we can tell the exposed ports. 
``` yaml
ros1_ar_manager: 
  ports: 5000:5000 # exposes REST-API to localhost:5000 
swagger_server:
  ports: 5001:8080 # exposes Swagger-UI to localhost:5001 
```

During development, it might be handy to use tools with GUIs. 
We recommend using Visual Studio Code which allows you to develop within a container. For more information about this check out the official doco [here](https://code.visualstudio.com/docs/remote/containers).
Additionally, it is possible instead of running the containers in a separate network to run them on the host-network. This allows us to easily use ROS RViz, rqt and Gazebo.

If network isolation and GUI tools are desirable NOVnc can be used for displaying X11 applications from other containers in a browser. https://hub.docker.com/r/theasp/novnc


#### Volumes:
All meshes and texture for each robot are stored within the MeshVolume. Therefore the ros1_ros-sharp container is able to access all texture and meshes and transmit them on request to unity.





