# Getting a capture from a Head Mounted Display

To get started with reverse engineering a HMD with a existing driver, the first step would be to take a capture the traffic between the HMD and a running application. This way we can see what the negotiation between the driver and the HMD consists of and figure out the USB package layouts.

## Setting up a system

The first step is setting up a system capable of capturing USB data.
The most common way will be using Wireshark and either using a native capture, or a setup with virtualization.
Currently, we assume that the capture will be done on a Windows installation of some sorts.

### Native

The Steps:
* Setup HMD as normal and make sure it works
* Install Wireshark with the usb pcap driver (https://www.wireshark.org/#download)
* Install a game/application making use of the HMD driver (everything that does tracking).

UNDER CONSTRUCTION

### Virtualization (Linux Host, Windows Guest)

UNDER CONSTRUCTION

## Taking the Capture

https://desowin.org/usbpcap/tour.html

UNDER CONSTRUCTION