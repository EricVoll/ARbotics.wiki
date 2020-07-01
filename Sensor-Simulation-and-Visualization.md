Sensor Simulation and Visualization part deal with Unity Assets such as Camera, 2D lidar and 3D lidar deployment. The assets will be described as well as the scripts required to configure. Rest of the page is formatted as: 
**Section 1-** The Overall Sensor Simulation Setup

**Section 2-** One by One Explanation of Scripts

**Section 3-** Demo Scene Explanation

**Section 4-** Known Issues

# Section 1- Describing the overall Sensor Simulation Setup
In our framework access to the sensors are easily done with a _Sensor Main Menu_ as in Fig 1.

![Fig 1. Sensor Main Menu](images\ARRobotInteraction.Sensor\SensorMainMenu.PNG)

Under the Sensor Main Menu options for sensors to deploy can be selected. This is shown in Fig 2. below.

![Fig 2. Sensor Main Menu Options](images\ARRobotInteraction.Sensor\SensorMainMenu_Selection.PNG)

After the selection the selected sensor will pop-up in a pre-defined coordinate in your visual environment and at (0,0,0) in runtime. There 3 sensor categories to mention.

## Camera

Camera sensor allows for simulation the field of view that the camera to deploy. With such a simulation, selecting the correct camera model and lenses is a very intuitive task. Camera provides few options to configure according to your needs, these options can be seen in Fig 3. below.
![Fig 3. Camera Options](images\ARRobotInteraction.Sensor\CameraOptions.PNG)

**Frustum**: Allows users to toggle a basic [https://docs.unity3d.com/Manual/UnderstandingFrustum.html](Camera Frustum) view originating from camera.

## 2D-Lidar

2D-Lidarsensors allows for simulation the field of view that the camera to deploy. With such a simulation, selecting the correct camera model and lenses is a very intuitive task.

## 3D-Lidar
3D-Lidarsensors allows for simulation the field of view that the camera to deploy. With such a simulation, selecting the correct camera model and lenses is a very intuitive task.