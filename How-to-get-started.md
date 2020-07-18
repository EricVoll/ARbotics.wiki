Explains how run the Demo applications from scratch.

# Requirements

## Server
Can be the same computer as the client.
- Install a container environment. For beginners, we recommend [docker](https://docs.docker.com/get-docker/).
- Install [docker-compose](https://docs.docker.com/compose/install/)
- Follow the post installation [steps](https://docs.docker.com/engine/install/linux-postinstall/)

## Development Machine
- Install [Unity](https://unity3d.com/de/get-unity/download) version: TODO VERSION
- Install python


# Build Phase
We are going to clone the [mono repository](https://github.com/EricVoll/ARbotics) to the server as well as the development machine.
Preparing the client and the server can be done simultaneously.

## Server Steps
```
git clone https://github.com/EricVoll/ARbotics
cd ARbotics/Docker
docker-compose build .     # (takes a while)
docker-compose up
```


## Client Steps
```
git clone https://github.com/EricVoll/ARbotics
```




