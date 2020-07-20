<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>

The AR Manager creates an `ar_state_publisher` ROS Node that publishes the systems `ar_state` as a ros topic. 
The state of the system is serialized as a string as documented in [State Message](https://github.com/EricVoll/ARbotics/wiki/State-Messages).

At the current state, no further topics and services are implemented. Given the current transition of the community to ROS2, we plan to provide a ROS2 package soon. The server allows ProtoBuff serialization integration and therefore is extandable to work with ROS2 