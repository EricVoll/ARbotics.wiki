Sensor Simulation and Visualization part deal with Unity Assets such as Camera, 2D lidar and 3D lidar deployment. The assets and their usage will be described. The overall structure consists of a Sensor Main Menu, Individual Sensor Option Menus and the sensors.  

# Section 1- Describing the overall Sensor Simulation Setup
In our framework access to the sensors is easily done with a _Sensor Main Menu_ as in Fig 1. The _Sensor Main Menu_ can be accessed from sensor option menus from each sensor as well.

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/SensorMainMenu.PNG" width="450" height="250">
</p>
<p align="center">
<b>Fig 1. Sensor Main Menu</b>
</p>

Under the _Sensor Main Menu_ options for sensors to deploy can be selected. This is shown in Fig 2. below. The dropwdown menu can be extended.

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/SensorMainMenu_Selection.PNG" width="450" height="280">
</p>
<p align="center">
<b>Fig 2. Sensor Main Menu Options</b>
</p>

After the selection, the selected sensor will pop-up in a pre-defined coordinate in your visual environment and at (0,0,0) in runtime. There 3 sensor categories to mention.

## Camera

Camera sensor allows for the simulation of the Field of View (FoV) of the camera to deploy. With such a simulation, selecting the correct camera model and lenses is a very intuitive task. The camera provides few options to configure according to your needs, these options can be seen in Fig 3. below.

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/CameraOptions.PNG" width="450" height="380">
</p>
<p align="center">
<b>Fig 3. Camera Options</b>
</p>

**Frustum**: Allows users to toggle a basic [Camera Frustum](https://docs.unity3d.com/Manual/UnderstandingFrustum.html) view originating from the camera.

**Advanced Frustum**: Allows users to toggle more visual camera frustum view originating from the camera. If the camera frustum view is blocked by an asset the rays that interact will become red.

**Field of View**: As it sounds, this slider option allows us to change the FoV of the camera. By default Vertical FoV axis is altered in unity and this option is preserved in our framework.

**Near Plane**: This slider allows users to change the distance of the near clipping plane from the camera. This option allows to simulated cameras that have lenses that don't allow near un-blurred sight. (Distance, m)

**Far Plane**: This slider allows users to change the distance of the far clipping plane from the camera. This option allows to simulated cameras that have lenses that don't allow far un-blurred sight.(Distance, m)

**Physical Camera**: This option allows users to alter the Focal Length of the camera, if direct influence to FoV is not preferred or Focal Length of the lenses deployed is available this option can be used.

## 2D-Lidar

2D-Lidar sensor allows users to simulate Lidar rays on a horizontal plane. Such a sensor is applicable when laser-based applications are needed. The options provided for the 2D-Lidar are intuitive and these options can be seen in Fig 4. below.

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/2DLidarOptions.PNG" width="450" height="320">
</p>
<p align="center">
<b>Fig 4. 2D Lidar Options</b>
</p>

**Vision Angle**: Horizontal visual arc that the sensor sees. Increased values resulting in wider view FoV for the sensor. (Angle, deg)  

**Sight Depth**: This option refers to the depth of the lasers that originate from the lidar. The intersection with Unity assets depends on this parameter. (Distance, m)

## 3D-Lidar
3D-Lidar sensor is a sensor that is originating from the [bachelor thesis](http://publications.lib.chalmers.se/records/fulltext/251700/251700.pdf) which the work for the thesis is shared under [this reporisatory](https://github.com/ptibom/Lidar-Simulator) all their work is published under the MIT Licence. The user interface is arranged to suit our framework. With this sensor, there are different options to configure from rotation speed to angle offset between rays. The options can be seen in Fig. 5 below. It should be noted that the sensor is not optimized for onboard deployment due to the high computational cost.

**Note**: All the scripts in `/Tooltips/Assets/ARRobotInteraction.Sensor/Scripts/3DLidarSensor/` are originating from [the original 3D Lidar Repository](https://github.com/ptibom/Lidar-Simulator)

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/3DLidarOptions.PNG" width="400" height="450">
</p>

<p align="center">
<b>Fig 5. 3D Lidar Options</b>
</p>

# Section 2- Explanation of Scripts

In this section, the main purpose of the written and used scripts will be explained.

`Change2DLidarProperties.cs`: Deals with the reading and assigning the properties for 2D Lidar. Coming from the option selection menu

`VisionCone.cs`: Makes the interaction calculation as well as the mesh drawing visuals for the 2D Lidar. 

`CameraFrustumInGame.cs`: Consists of the functionalities to calculate and draw the "Simple Camera Frustum" view.

`CameraMesh.cs`: Deals with the functionalities to calculate and draw the "Advanced Camera Frustum" view.

`CameraPropertiesChange.cs`: Camera option selection menu and how the menu operates is dealt in this script.

`DrawScript.cs`: This scrip's sole purpose is to draw lines in-game view and real-time. This script is needed to handle the `linerenderer` game objects.

`ActivateInactiveObject.cs`: As the name suggests, this script activates a given inactive object based on an event.

`ActivationWithButton.cs`: As the name suggests, this script activates a given inactive object based on a button click-event.

`ClosePanel.cs`: This script disables a panel based on an event. The activation and deactivation script were kept separate to enable easy debugging.

`IsHoveringCheck.cs`: This script checks whether the user pointer is actually hovering one of the sensors. This script is crucial for option selection menu pop-up system.

`MainMenuOpener.cs` and `MMOpen.cs`: Finds and Toggles the Main Sensor Menu. Special attention required here, disabled objects cannot be found.

`OpenPanel.cs`: Enables a disabled game object. 

`OpenPanelWithTimer.cs`: Deals with enabling a game object based on a predefined timer. (e.g Pop-up sensor option menus after 3.5 seconds.) 

`ParentingBoolController.cs`: Checks whether the active sensor has a parent or not. 

`ParentingScript.cs`: Deals with parent-child transformation between the robot and the deployed sensor. (The parent object has to `Robot` tagged.)

`ReadDropdown.cs`: This script reads and saves the DropDown menu selection. The menu is the main sensor selection menu.

`SpecialTrigger.cs`: Part 1 of the connection correction script between the Basic Camera Frustum View and Advanced Camera Frustum View. 

`SpecialTriggerAdvanced.cs`: Part 2 of the connection correction script. 

`ToStop.cs`: Is a script that stops the rotation of the 3D lidar.

`ISensorDataPublisher.cs`: Deals with the publication of the sensor data back to ROS side.

`SensorManager.cs`: Deals with the connection with the Sensor Main Menu and sensor initialization.

**For the remaining scripts related to 3D Lidar sensor please refer to the original project [github page](https://github.com/ptibom/Lidar-Simulator).**

# Section 3- Demo Scene Explanation
The demo scene `DemoScene.unity` located in `Tooltips/Assets/ARRobotInteraction.Sensor/Scenes/` allows the user to showcase the aforementioned features of the sensors and get used to the framework.
## Main Menu Interaction
Below visual illustrates how to operate the Sensor Main Menu initializing a camera sensor:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/Main%20Selection%20Menu.gif">
</p>
<p align="center">
<b>Main Menu Demo</b>
</p>

## Camera Sensor Capabilities

An illustration of how to access the camera options menu is shown in the visual below. The access to the option menus is a timer on the sensor itself.
<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/CameraOptionsMenu.gif" width="600" height="425">
</p>
<p align="center">
<b>Camera Options Menu</b>
</p>

The _Basic Camera Frustum View_ feature and related options are shown below:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/BasicFrustumView.gif">
</p>
<p align="center">
<b>Basic Camera Frustum View</b>
</p>

The _Advanced Camera Frustum View_ feature and related options can be seen below:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/AdvancedFrustumView.gif">
</p>
<p align="center">
<b>Advanced Camera Frustum View</b>
</p>



## 2D Lidar Sensor Capabilities
An illustration of how to access the 2D Lidar options menu is given as:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/2DLidarMenu.gif">
</p>
<p align="center">
<b>2D Lidar Menu Access</b>
</p>

Toggling the FoV of the 2D Lidar and related options are illustrated in the below visual:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/2DLidarOptions.gif">
</p>
<p align="center">
<b>2D Lidar Features</b>
</p>

## 3D Lidar Sensor Capabilities

How to access the 3D Lidar options menu is shown below:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/3DLidarOptionMenu.gif">
</p>
<p align="center">
<b>3D Lidar Menu Access</b>
</p>

The control interface of the 3D Lidar and the collected point cloud is illustrated in the visual:

<p align="center">
<img src="https://github.com/luchspeter/3D_Vision_AR_RobotVis/blob/Turcan/TurcanImages/3DLidarFeatures.gif">
</p>
<p align="center">
<b>3D Lidar Features</b>
</p>

# Section 4- Known Issues

* In the sensor simulation framework, the option selection menu dropdown bar known to not working visually as intended.
* Parent-Child connection of a sensor with an object sometimes renders sensor geometry briefly wrongfully.