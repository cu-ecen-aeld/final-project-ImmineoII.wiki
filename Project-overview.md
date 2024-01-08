# Overview
This project aim to create a custom Linux image for Raspberry Pi 4 model B running a software that infer human presence inside the house using bluetooth and then publish the status to a MQTT broker.

# Target build system
To build the custom linux image for the project will be used Yocto.

# Hardware platform
The hardware used is a Raspberry Pi 4 model B.

# Open source projects used
Other than Yocto Poky packages the Raspberry meta layer is used to import Raspberry hardware integrations.
Also, on top of Yocto, KAS will be used to manage layer import, environment setup, build customization and image build.
At system level will be added the support for Bluetooth and WiFi networks.
For application development will be included in the image the following libraries:
* bluetooth
* MQTT

# Previously discussed content
I will use all the Yocto material proposed during the course and the application structure will be the same as the one used in the asdcharsocket assignments, so it will be multithread and daemonizable.

# New content
If needed Kernel and DTB will be customized for the porpouse.
WiFi and Bluetooth packages will be explored.

# Source code organization

The used repositories are the followings:
* [Yocto Poky](https://git.yoctoproject.org/poky)
* [meta-openembedded](git.openembedded.org/meta-openembedded)
* [meta-raspberry](https://git.yoctoproject.org/meta-raspberrypi)
* [meta-immineo](https://github.com/ImmineoII/meta-immineo)
* [Application](https://github.com/ImmineoII/bt-human-presence)
* [final-project-container](https://github.com/ImmineoII/final-project-ImmineoII)

# Schedule page
TBD: Include link to shared schedule wiki page below.