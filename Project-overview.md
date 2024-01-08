# Overview
This project aim to create a custom Linux image for Raspberry Pi 4 model B running a software that infer human presence inside the house using bluetooth and then publish the status to a MQTT broker.

![final-project](https://github.com/cu-ecen-aeld/final-project-ImmineoII/assets/94847314/8265a8c5-d532-4aed-8a85-f364d9908fcf)

The app will leverage on a previously known Bluetooth MAC address to make an inquiry, if someone anwers a human presence inside the house is asserted, given the relatively low range of the bluetooth the inquired device have to be at least near the home to receive the inquire.
For smart home automation this should be enought to trigger some actions such as:
* arm/disarm alarm
* switch off light to avoid waste
* whatever you want to do that need a presence or no presence 

In the demo i will use my smartphone bluetooth to detect if I am at home or not, of course this approach is not a totally safe approach for human presence detection, some corner case can happen such as:
* device bluetooth is off
* moving near the max bluetooh range can lead to spurious signal
* detection is not within the house border but within bluetooth range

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
If needed uboot, kernel and/or DTB will be customized for the porpouse.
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
* [Project schedule](https://github.com/users/ImmineoII/projects/4)