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
- Download the [MRTK](https://github.com/Microsoft/MixedRealityToolkit-Unity/releases)


# Unity Build Phase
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
- Import the project TODO LINK to unity hub.
- Start the project, then import MRTK to the assets, using this [guide](https://microsoft.github.io/MixedRealityToolkit-Unity/Documentation/GettingStartedWithTheMRTK.html)
- Find the demo scene in the assets.
- Start a build (SCREENSHOT)


# Hololens Build Phase





# Import a new Robot



