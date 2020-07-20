<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>
The AR Manager creates a **ar_state_publisher** ROS Node that publishes the systems **ar_state** as an ros topic. 
The state of the system is serialized as a string as documented in `Communication/State Message`.

At the current state no further topics and services are implemented. Given the current transition of the community to ROS2, we plan to provide a ROS2 package soon. The server is currently already planned with the capability to use ProtoBuff serialization and therfore integration is feasible with the current concept. 