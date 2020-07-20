<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>
# Augmented Reality Plots

Augmented reality plots provide the functionality to display any rendered 2D data inside the augmented reality. We do not use Unity as plot renderer, controversially to what one might expect.
That is because we believe that there are sophisticated frameworks out there to do that already.
In our applications, we mostly used [MatplotLib](https://matplotlib.org/).



## BezierExternalPlot Prefab
The external plot prefab is a modified version of the [MRTK Tooltip](https://microsoft.github.io/MixedRealityToolkit-Unity/Documentation/README_Tooltip.html)

The extra functionality consists of:

- Managed lifecycle API (spawn, destroy in `AttachableManager`).
- Follow / Stay functionality
- Hide / Show Functionality.
- Generic backplane that supports any kind of plot `Texture`.


The prefab has the following structure:

![External Plot Prefab](images/tooltip_prefab_structure.JPG)

`BezierExternalPlot` contains an instance of `ToolTipController`. `ToolTipController.ImageRenderer` is used as a renderer for an external texture. One might use any script to change this texture but we advise to first check the ROS `TextureProvider`  as an example.


## AttachableManager
The `AttachableManager` is responsible to track all available active as well as inactive plots in a scene. Therefore, this class is designed as `Singleton`. We recommend to structure it to be under a separate root object. All tooltip game objects are stored under `AttachablesManager/Attachables`

![Attachables Manager Project](images/attachables_manager_project_struct.JPG)

The manager has a very simple API:

```
    // Start is called before the first frame update
    void Start()
    {
        Debug.Log("Attachables Demo");
        // Hypothetical Knowledge from URDF
        GameObject robot = GameObject.Find("Robot").gameObject;
        GameObject upperArm = GameObject.Find("EndNozzle").gameObject;
        AttachablesManager am = AttachablesManager.Instance;
        am.Subscribe("test/robot", robot);
        am.Subscribe("test/arm", upperArm);
    }
```

This example finds two game objects and attaches plots to them that are available under the two ROS topics: `test/robot` and `test/arm`. One of the tooltips is in a hidden state, the other is currently visible:
![Tooltip Move](images/tooltip_move.gif)


Tooltips may be enabled and disabled by the user:
![Tooltip Move](images/external_plot_show_hide.gif)


## Data Flow
The plots listen directly to a ros topic. Such a topic needs to provide base64 encoded image data of type `std_msgs/String`. We choose a less optimal format compared to the ROS image message types because it is supported by any 3rd party ROS library and allows clients without installed ROS / Catkin toolchain to send messages.
In our case, we stream data using [roslibpy](https://roslibpy.readthedocs.io/en/latest/) which can be installed quickly via `pip`.