#### Responsibility: 
The following task are done by the AR-Manager: 

- Monitoring all containers and tracking the systems state. 
- Starting and stopping containers.
- Offering REST-User Interface. 
- Publishing the systems state.

#### Components: 
We introduced the term ROS-Component and Unity-Component. Each component offers a certain functunality that can be started. ROS-Components are contained in Docker-Containers. A short example and further reference on how to virtualize your application code is given in [Registering new Containers](Registering-new-Containers). Each component has to be configured by the user container and registered to the AR-Manager by the user. How to register new components is illustrated in [Registering new Containers](Registering-new-Containers) and can be performed on-and offline.

#### Instances:
Instancating an availalbe component creats an instance of the given component. This allows running mutiple instances of the same component. For example mutiple robots or sensors of the same kind in parallel. 
Instances can be started and stopped via the REST-API which is documented in the [Communication](Communication) section.

#### Systems State: 
The systems state is represented by the configured Compnents and running Instances. The state is summarized as an state message and pubished via an AR-Manager ros-node and accessibible via the REST-API.


More information about State Messages representing the systems state and how to modify the state of the system via a REST-API can be found in the Communication section. 

