### Responsibility: 

<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>

The AR-Manager is responsible for the following tasks: 

- Monitoring all containers and tracking the systems state. 
- Starting and stopping containers.
- Offering REST-User Interface. 
- Publishing the systems state.

### Components: 
We introduced the term ROS-Component and Unity-Component. Each component offers a certain functionality that can be started. ROS-Components are contained in Docker-Containers. A short example and further reference on how to virtualize your application code is given in [Creating new Containers](Creating-new-Containers). Each component has to be configured by the user container and registered to the AR-Manager by the user. How to register new components is illustrated in [Registering new Containers](Registering-new-Containers) and can be performed on-and offline.

Each component includes the following information: 
``` python
@dataclass_json
class AvailCompInfo:
	pretty_name: str     # Unique name for GUI
	max_instances: int   # Max number of instances of this component
	instances: int       # Number of currently active instances
	comp_type: str       # ros or unity
```
ROS components additionally contain information about the URDF and how to start the container. 
``` python
@dataclass_json
class RosCompInfo:
	urdf_stat: str       # URDF describing the component
	docker: dict         # Docker run information
```

### Instances:
Instantiating an available component creates an instance of the given component. This allows running multiple instances of the same component. For example multiple robots or sensors of the same kind in parallel. 
Instances can be started and stopped via the REST-API which is documented in the [Communication](Communication) section.

An instance contains the following information and is linked to the component it is created from: 
``` python
@dataclass_json
class InstInfo:
	inst_id : int     # unique ID 
	start_time: float # time when the instance was started
	stop_time: float  # time when the instance was stopped
	active: bool      # indicates activity
	running: bool     # indicates running
	killed: bool      # indicates terminated
	stop: bool        # indicates external stop signal received
	urdf_dyn: str     # urdf containing costume XML tags
```
In contrast to the component information which is configured by the user, the instance information is automatically inferred during runtime.

### Systems State: 
The systems state is represented by the configured Components and running Instances. The state is summarized as a state message and published via an AR-Manager ros-node and accessible via the REST-API.

More information about State Messages representing the systems state and how to modify the state of the system via a REST-API can be found in the Communication section. 

### Implementation Details:
#### REST-API: 
To Implement the REST-API we used [Flask](https://flask.palletsprojects.com/en/1.1.x/) an OpenSource lightweight python web development framework.
#### Containerizing the AR-Manager: 
To allow the AR-Manager to start and stop containers on the host system, we had to break the sandbox between the host system and the AR-Manager container. We included the running docker daemon of the host system into the AR-Manager container. This can be done in the docker run command by mapping the following volume:
``` yaml
volumes:
   - /var/run/docker.sock:/var/run/docker.soc
```
This is currently only tested under linux.

For more information about the [docker run command](https://docs.docker.com/engine/reference/run/)

