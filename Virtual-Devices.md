This page covers how to get a virtual Matter device via a Docker container. We will be using material provided by [Google](https://developers.home.google.com/codelabs/matter-device-virtual).


**This will only work with x86_64/amd64 devices.**

# Building the Virtual Device
1. Ensure you have Docker engine running on your machine.
2. Pull the Docker image.
```bash
docker pull us-docker.pkg.dev/nest-matter/docker-repo/virtual-device-image:latest
```
3. Start the Docker container.
```bash
docker run -it --ipc=host --net=host -e DISPLAY --name matter-container us-docker.pkg.dev/nest-matter/docker-repo/virtual-device-image:latest
```
4. Using a shell running in the Docker container, we build the matter device.
```bash
cd examples/chef
```
```bash
./chef.py -zbr -d rootnode_dimmablelight_bCwGYSDpoe -t linux
```
5. Now we actually run the Matter device.
```bash
./linux/out/rootnode_dimmablelight_bCwGYSDpoe
```

## Virtual Device Controller. 
1. We need to get another shell into the matter-container.
```bash
docker exec -it matter-container /bin/bash
```

2. Start the device controller.
```bash
cd ~/matter-virtual-device-gui/
```
```bash
electron main.js --s=localhost:33000 --no-sandbox
```

# Multiple Virtual Devices
The ensuing sections discuss how to launch multiple virtual device on the same host machine. To do so, we need to be able to differentiate amongst the different devices. Matter devices are distinguished by a discriminator as well as the MAC address associated with the network interface.
## Changing the MAC Address 
Each commission-able device should have a unique MAC address. Therefore when start the docker container we make use of the `--mac-address` parameter to give our container a specific value. Consequently, when building the Docker image, use the following command:
```
docker run -it --mac-address <MAC_ADDRESS_HERE> --ipc=host --net=host -e DISPLAY --name matter-container us-docker.pkg.dev/nest-matter/docker-repo/virtual-device-image:latest
```

## Changing the Device Discriminator 
Similar to the MAC address, each device should have a unique discriminator. Because the virtual devices implemented in the Docker container, are regarded as test devices, they use the test parameters as defined in [`TestOnlyCommissionableDataProvider.h`](https://github.com/project-chip/connectedhomeip/blob/309e9f1afc989cea5927063d8a592e5eecb0b3ea/src/include/platform/TestOnlyCommissionableDataProvider.h). Therefore for each virtual device, we need to alter the default test discriminator which is set on line 38 (as shown below).


![Device Discriminator Value](https://github.com/SPLICE-project/MatterInSPLICE/blob/3ee32ef532bd230497d4e1d8593cbffab57c44a1/docs/images/device_discriminator.png)