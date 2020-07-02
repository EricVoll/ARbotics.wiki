Sensor Simulation and Visualization part deal with Unity Assets such as Camera, 2D lidar and 3D lidar deployment. The assets will be described as well as the scripts required to configure. Rest of the page is formatted as: 

**Section 1-** The Overall Sensor Simulation Setup

**Section 2-** One by One Explanation of Scripts

**Section 3-** Demo Scene Explanation

**Section 4-** Known Issues

# Section 1- Describing the overall Sensor Simulation Setup
In our framework accessing to the sensors is easily done with a _Sensor Main Menu_ as in Fig 1.

![Fig 1. Sensor Main Menu](images\ARRobotInteraction.Sensor\SensorMainMenu.PNG)

Under the Sensor Main Menu options for sensors to deploy can be selected. This is shown in Fig 2. below.

![Fig 2. Sensor Main Menu Options](images\ARRobotInteraction.Sensor\SensorMainMenu_Selection.PNG)

After the selection, the selected sensor will pop-up in a pre-defined coordinate in your visual environment and at (0,0,0) in runtime. There 3 sensor categories to mention.

## Camera

Camera sensor allows for simulation the field of view that the camera to deploy. With such a simulation, selecting the correct camera model and lenses is a very intuitive task. Camera provides few options to configure according to your needs, these options can be seen in Fig 3. below.

![Camera Options](images\CameraOptions.JPG)

**Frustum**: Allows users to toggle a basic [Camera Frustum](https://docs.unity3d.com/Manual/UnderstandingFrustum.html) view originating from the camera.

**Advanced Frustum**: Allows users to toggle more visual camera frustum view originating from the camera. If the camera frustum view is blocked by an asset the rays that interact will become red.

**Field of View**: As it sounds, this slider option allows to change the Field of View(FoV) of the camera. By default Vertical FoV axis is altered in unity and this option is preserved in our framework.

**Near Plane**: This slider allows users to change the distance of the near clipping plane from the camera. This option allows to simulated cameras that have lenses that don't allow near un-blurred sight.

**Far Plane**: This slider allows users to change the distance of the far clipping plane from the camera. This option allows to simulated cameras that have lenses that don't allow far un-blurred sight.

**Physical Camera**: This option allows user to alter the Focal Length of the camera, if direct influence to FoV is not preferred or Focal Length of the lenses deployed is available this option can be used.

## 2D-Lidar

2D-Lidar sensor allows user to simulate Lidar rays on a horizontal plane. Such a sensor is applicable when laser-based applications are needed. The options provided for the 2D-Lidar is intuitive and these options can be seen in Fig 4. below.

![Camera Options](images\2DLidarOptions.JPG)

**Vision Angle**: Horizontal visual arc that the sensor sees. Increased values resulting in wider view FoV for the sensor.  

**Sight Depth**: This option refers to the depth of the lasers that originate from the lidar. The intersection with Unity assets depends on this parameter.

## 3D-Lidar
3D-Lidarsensors allows for simulation the field of view that the camera to deploy. With such a simulation, selecting the correct camera model and lenses is a very intuitive task.