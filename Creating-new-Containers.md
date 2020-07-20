<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>
To use the full capability and maintaine a clean project structure we recommend virtualizing your application ROS code. To accomplish this you have to create a custom images containg your application code. 

This is done by Dockerfiles. We provided **ros1_base** and **ros2_base** containers which can be used as default templates to integrate your ROS packages or other code.
More information can be found in the [offical Docker reference](https://docs.docker.com/get-started/part2/).

Today it is common to virtualize yor ROS-packages so you might find a prebuild images at [DockerHub](https://hub.docker.com/) containing the relevant drivers and code for your target system. 

If no Docker image is provided creating your own one is as easy as running a few lines in the command line to install the package. 
The example ros1_ur Dockerfile looks like this. 
```yaml
# Inheriting from ros1_base image
FROM ros1_base:latest

RUN sudo apt-get install -y apt-utils

# Install offical universal_robot ros package
RUN mkdir -p /home/catkin_ws/src
# Clone the repo into the carkin workspace
RUN cd /home/catkin_ws/src/ && \
    git clone -b $ROS_DISTRO-devel https://github.com/ros-industrial/universal_robot.git 
# Build the workspace
RUN source /opt/ros/melodic/setup.bash && \
    cd /home/catkin_ws/ && \
    rosdep update && \
    rosdep install --rosdistro $ROS_DISTRO --ignore-src --from-paths src -y && \
    catkin_make

# Installing further dependencies
RUN apt-get install -y python-rospkg
RUN apt-get install -y ros-melodic-moveit 
..
..
RUN apt install -y ros-melodic-desktop-full
RUN apt-get install -y ros-melodic-ros-control 
RUN apt-get install -y ros-melodic-ros-controllers

# Sourcing the workspace
RUN echo 'source /home/catkin_ws/devel/setup.bash' >> ~/.bashrc
```

