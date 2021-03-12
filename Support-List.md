# VR

|         Device          |           Supported         |      Rotation      | Position | Distortion Correction | Additional Notes          |
|:-----------------------:|:---------------------------:|:------------------:|:--------:|:---------------------:|:----:|
| Oculus Rift DK1         | Yes (0.1.0)                 | Yes                | -        | Yes                   |
| Oculus Rift DK2         | Yes (0.2.0)                 | Yes                |[Experimental](https://github.com/thaytan/OpenHMD/tree/rift-kalman-filter) | Yes | Experimental (working) branch on contributor's repository |
| Oculus Rift CV1         | Yes (0.3.0)                 | Yes                |[Experimental](https://github.com/thaytan/OpenHMD/tree/rift-kalman-filter) | Yes | Experimental (working) branch on contributor's repository |
| Oculus Rift S           | Yes (master)                | Yes                | No       | Preliminary           | Distortion taken from CV1, not perfect but works
| HTC Vive                | Yes (0.3.0)                 | Yes                | No       | [preliminary](https://github.com/OpenHMD/OpenHMD/pull/90) |
| HTC Vive Pro            | Yes (0.3.0)                 | Yes                | No       | No                    |
| Playstation VR (PSVR)   | Yes (master)                | Yes                | No       | No                    |
| Deepoon E2              | Yes (0.3.0)                 | Yes                | -        | Warpless Lenses       |
| Samsung GearVR(Gen1)    | Yes (0.3.0)                 | Yes                | -        | -                     | Hooked up to a PC with microusb-usb a adapter |
| Microsoft Mixed Reality | Yes (0.3.0)                 | Yes                | No       | No                    | |
| 3Glasses D3             | Yes (0.3.0)                 | Yes                | -        | Yes                   |
| LG R100 (LG 360 VR)     | Yes (branch)                | Yes                | -        | No                    |
| WVR1 (SpearI FHD)       | Yes (master)                | Yes                | -        | No                    | |
| WVR2 (SpearI 2K)        | Yes (master)                | Yes                | -        | Yes                   | |
| WVR3 (SpearII)          | Yes (master)                | Yes                | -        | Yes                   | |

# AR

|         Device          |           Supported         |      Rotation      | Position | Distortion Correction | Additional Notes          |
|:-----------------------:|:---------------------------:|:------------------:|:--------:|:---------------------:|:----:|
| DreamWorld DreamGlass   | Yes (Branch)                | Yes                | No       | No                    |

# Peripherals

|         Device          |           Supported         |      Rotation      | Position | Additional Notes      |
|:-----------------------:|:---------------------------:|:------------------:|:--------:|:---------------------:|
| NOLO                    | Yes (0.3.0)                 | Yes                | Yes      |                       |
| WMR Controllers         | Yes (branch)                | Yes                | No       | hidapi-hidraw only for now (linux only)|
| Playstation Move        | Yes (branch)                | Yes                | No       | hidapi-hidraw only for now (linux only)|
| Playstation DualShock 4 | Yes (branch)                | Yes                | No       | hidapi-hidraw only for now (linux only)|
| Oculus Touch + Remote   | Yes (master)                | Yes                | No       | Requires to be pre-paired to a HMD before|
| Oculus Touch 2nd Gen (Rift S, Quest)   | Yes (master) | Yes                | No       | Requires to be pre-paired to a HMD before|