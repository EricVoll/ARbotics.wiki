## Docker compose
An easiesy way to manage and run mutiple containers is using docker-compose.
You can create one yaml-file that includes the configuration for all containers.

We provided one yaml file for useing prebuild docker images from DockerHub and the development yaml file that builds each image from scratch.

### PreBuild Images: 
Simply run:
``` bash 
cd Docker
sudo docker-compose up
```
to pull the prebuild images from DockerHub and start the demo application.

### Development
Building the docker containers: 
``` bash 
cd Docker
sudo docker-compose -f ./docker-compose-dev.yml build
```
Runnning all containers:
``` bash
sudo docker-compose -f ./docker-compose-dev.yml up
```

### Closer look at the docker-compose file:


#### Networking:
We have choosen to establish connectivity within the containers by a bridge network **rosnet**. This bridge network is isolated from the host machine. By looking at the docker-compose.yml ports argmunet for each service we can tell the exposed ports. 
```
ros1_ar_manager: 
  ports: 5000:5000 # exposes REST-API to localhost:5000 
swagger_server:
  ports: 5001:8080 # exposes Swagger-UI to localhost:5001 
```
During development it might be handy to use tool with GUIs. 
We recommend using Visual Studio Code which allows you to develop within a container. For more information about this check out the offical doco [here](https://code.visualstudio.com/docs/remote/containers).
Additionally it is possible instead of running the containers in a seperate network to run them on the host-network. This allows to easly use ROS RViz, rqt and Gazebo.

If network isolation and GUI tools are desirable NOVnc can be used for displaying X11 applications from other containers in a browser. https://hub.docker.com/r/theasp/novnc



