# Instructions for Jetson
1. Use a personal PC with `Ubuntu 18` as its host OS or with a VM
2. Download [nvidia sdk manager](https://developer.nvidia.com/sdk-manager) to this personal PC
3. Modify the software to be flashed to the Jetson to add support for the carrier board using [these instructions](https://connecttech.com/resource-center/kdb373/)
4. Flash the Jetson with the `nvidia sdk manager`
5. Register the Jetson with `iot.gonzaga.edu`

# Instructions for Libre
1. From [Libre Distro Server](https://distro.libre.computer/ci/ubuntu/22.04/) download [ubuntu-22.04.1-preinstalled-desktop-arm64+aml-s905x-cc.img.xz](https://distro.libre.computer/ci/ubuntu/22.04/ubuntu-22.04.1-preinstalled-desktop-arm64%2Baml-s905x-cc.img.xz)
2. Download an image flashing tool to your host PC
3. Use the image flashing tool to flash the `.img.xz` file to the microSD card for the Libre
4. Put in microSD card and turn on Libre
5. Follow [Ubuntu 22.04.1 Jammy LTS Desktop Release Notes](https://hub.libre.computer/t/ubuntu-22-04-1-jammy-lts-desktop-release-notes/64). 

# Instructions for Jetson or Libre
1. Connect the Jetson to the ethernet outlet in the wall
2. Enter `git clone https://github.com/GonzagaRobotics/ManualRoverControlSystem.git`
3. Follow: [Instructions if using the host PC and Jetson](https://github.com/GonzagaRobotics/ManualRoverControlSystem#instructions-if-using-the-host-pc-and-jetson)