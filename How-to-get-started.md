Explains how run the Demo applications from scratch.

# Requirements

## Server (pref. Linux / Windows)
Windows as a host performs not very stable for complex docker network scenarios. The machine might crash severely (blue-screen).
We recommend using Linux for this machine but it  can be the same computer as the development machine.

- Install a container environment. For beginners, we recommend [docker](https://docs.docker.com/get-docker/).
- Install [docker-compose](https://docs.docker.com/compose/install/)
- Follow the post installation [steps](https://docs.docker.com/engine/install/linux-postinstall/)

## Development Machine (Windows)
Might work with the new (2020) Unity for Linux versions, but we could not test it during development.

- Install [Unity](https://unity3d.com/de/get-unity/download) version: 2019.3.7f1 (newer versions probably work. Experience shows, that upgrades might break things)
- Install python 3 (we recommend [miniconda](https://docs.conda.io/en/latest/miniconda.html))
- Install python packages: `pip install roslibpy TODO OTHER PACKAGES`

- Download the [MRTK](https://github.com/Microsoft/MixedRealityToolkit-Unity/releases) version 2.3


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



