# Build container

## Install docker

`sudo ~/true_battlebot/docker/scripts/install_docker_dependencies ${USER}`

When it asks for a username and password, use your docker login credentials.

Create an account here: https://hub.docker.com/signup

## Install NVidia Container Toolkit

If you have an NVidia GPU, install relevant drivers.
This section is only required if you are training a model or running a robot.

https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html

Install the toolkit

`sudo ~/true_battlebot/docker/scripts/install_nvidia_container_toolkit`

## Build container

`~/true_battlebot/docker/scripts/build_container`

- This will take a while.

`~/true_battlebot/docker/scripts/clean_build_ros_ws simulation simulation`

- `simulation` key should be replaced with the robot name if the machine is running a robot.
- The second `simulation` key should be replaced with the name of the map. For example: `3lb_arena`

To use a cached build for quicker build times, run this:

`~/true_battlebot/docker/scripts/build_ros_ws`

# Setup VS Code

## Installation

Recommended editor: https://code.visualstudio.com/download

- Install dev container extension: `code --install-extension ms-vscode-remote.remote-containers`

## Open dev container

Open project in VS Code and reopen in container

Press ctrl+shift+p and type "reopen in container". Press enter.

![alt text](images/OpenProjectInContainer.png "OpenProjectInContainer")

# Ubuntu Unity Installation

Install Unity Hub

```bash
sudo dpkg -i libssl1.0.0_1.0.2n-1ubuntu5.10_amd64.deb
sudo sh -c 'echo "deb https://hub.unity3d.com/linux/repos/deb stable main" > /etc/apt/sources.list.d/unityhub.list'
wget -qO - https://hub.unity3d.com/linux/keys/public | sudo tee /etc/apt/trusted.gpg.d/unityhub.asc
sudo apt-get update
sudo apt-get install -y unityhub
```

Then use the Unity Hub app to install a license:

1. Select the settings gear icon in the upper left next to your account icon
1. Go to Licenses
1. Select "Add" and choose the free personal license

After installing and activating your license, in the Unity Hub app:

1. Switch to the Installs tab
1. Select "Install Editor"
1. Find version 2022.3.4f1 and install (for now, I'm keeping up with the latest release of Unity.
   The latest will probably work).

## Project Setup

Once the correct version of the Unity Editor is setup, you'll need to configure the editor.

1. In the Unity Hub app's Projects tab
1. Select "Open" and find the root directory for the Unity project `~/true_battlebot/simulation/TrueBattleBotSim`

The Unity Hub app should automatically select the correct version for this project,
but if you a message about a version mismatch,
you can download the editor corresponding to the project
or use the latest and potentially have to deal with errors.

To switch versions:

1. In the Unity Hub app
1. Find the TrueBattleBotSim project in the Projects list
1. In the Editor Version column, select the correct editor version (2022.3.4f1)

If you don't see that version, you must install it locally using the steps above.

## VS Code editor setup

To use VS Code as your primary Unity editor, [follow this guide](https://code.visualstudio.com/docs/other/unity).

[This guide from Microsoft](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu#2004) works
for installing dotnet. Install dotnet 7.

If Omnisharp fails to start, this could be the reason: https://github.com/OmniSharp/omnisharp-vscode/issues/5504

# Install Foxglove Studio

Follow instructions here: https://foxglove.dev/foxglove-studio/
