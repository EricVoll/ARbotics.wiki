The ARManager (Off-Device) periodically (about all 5 seconds) publishes state messages via a dedicated ROS topic.
Having a push-based system with these statemessages allows the ARManager to force all clients to update, even if a client did not request the update. This means that having multiple clients attached to one server is absolutely possible.
Another big advantage of having a state-less communication is, that in the scenario of the Unity-Application crashing or restarting, the previous state can immediatelly be re-generated from the first message. The history of messages is not important.

Every **state message conatins** information about **all instances of robots** (or other ros-based components) that are currently active. A client's request to add another instance of a specific component would result in the addition of one RunningInstance in this message. This message is parsed by the ARRobotInteraction.Base namespace and processed accordingly.

A State-Message is a json serialzied object with the following class-structure:


```C#
class ARStateRosMessage
{
   public RunningInstance[] data;
}

public class RunningInstance
{
   public Instance inst { get; set; }
   public Component comp { get; set; }
}


public class Instance
{
    public int inst_id { get; set; }
    public double start_time { get; set; }
    public object stop_time { get; set; }
    public bool active { get; set; }
    public bool running { get; set; }
    public bool killed { get; set; }
    public bool stop { get; set; }
    public string urdf_dyn { get; set; }
}

public class Component
{
    public string pretty_name { get; set; }
    public int max_instances { get; set; }
    public int instances { get; set; }
    public string comp_type { get; set; }
    public string urdf_stat { get; set; }
    public Docker docker { get; set; }
}
```

On the Unity side of things, the `RunningInstance.inst` property is most important. In there, the `urdf_dyn` and `inst_id` are mostly used.



### Other classes from the state messages
The contents of these fields is only used on the Off-Device ARManager to launch and stop containers dynamically. These contents are not used by our Unity-Scripts, but they are currently still parsed from the json.
```C#
public class Docker
{
    public string command { get; set; }
    public string image { get; set; }
    public string network { get; set; }
    public Ports ports { get; set; }
    public object environment { get; set; }
    public bool detach { get; set; }
    public Volumes volumes { get; set; }
}
public class Volumes
{
    public DockerMeshVolume docker_MeshVolume { get; set; }
}

public class Ports
{
    public int port { get; set; }
}

```

