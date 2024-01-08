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
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Source code organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Schedule page
TBD: Include link to shared schedule wiki page below.