OpenHMD does not support direct mode by itself, therefore for running OpenHMD applications with well known HMDs it is usually necessary to enable extended mode.

When using a XR runtime with support for direct mode like SteamVR (e.g. with SteamVR-OpenHMD) or Monado, enabling extended mode as described here is NOT necessary and will rather prevent the use of direct mode.

# Extended Mode and Direct Mode Background

Extended mode and direct mode are (usually) not implemented as part of the HMD hardware. It is the graphics drivers' responsibility to prevent the desktop to be extended to an HMD when direct mode is used.

The Vive display controller for example presents itself as one 2160x1200 HDMI monitor. Without any trickery from the graphics drivers the desktop can be extended to this monitor by using standard desktop configuration tools.

Usually this is not desirable because a window that appears on the HMD screen is not really usable. The left and the right eye see a different part of the screen, the lenses on most HMDs will distort the image heavily and the visibility towards the edges and especially the corners of the display is very limited.

Only content that is specifically rendered to counteract these effects will be usable. The window rendered by OpenHMD's opengl example will do this: It renders the OpenGL scene from each eye's point of view and render them in the window such that the view of the left eye is on the left half of the window and view of the right eye is on the right half. Then a distortion correction shader is applied to each eye.

This means that for an application with a VR "window" to show up on the HMD in extended mode, before starting the application the user first has to *extend* the desktop to the HMD display so that a window can be moved and shown there.

Note that on some devices like the Oculus Rift CV1 the HMD display will only power on for real when OpenHMD's driver sends a specific command to the HMD. On hardware where this is necessary, OpenHMD will do this automatically when an application opens the HMD through OpenHMD. Similarly the PSVR linkbox has two different modes: a "standalone" VR mode where the HDMI input is rendered as a 2D window in a head tracked 3D space, and a "proper" VR mode which OpenHMD will automatically enable.

Graphics driver vendors have decided to implement direct mode as default behavior for known HMDs, which means that those HMD displays are not visible to monitor configuration tools and rendering VR content to a HMD requires the use of specific APIs.

On Windows those APIs are part of Direct3D and for a long time there has been no public documentation about them - only HMD vendors were supposed to implement VR compositors that use direct mode. Microsoft released [an example and some documentation about their EDID extensions](https://github.com/microsoft/Windows-classic-samples/tree/master/Samples/DisplayCoreCustomCompositor) but to date there is no open source compositor demonstrating the use of these APIs in a real world setting.

On Linux the common direct mode API for Nvidia, AMD and Intel is VK_EXT_direct_mode_display, which is a Vulkan extension. On the AMD and Intel graphics drivers this Vulkan extension is implemented on top of the DRM leases API, which can theoretically be used directly to implement direct mode without Vulkan.

On Linux the [Monado OpenXR Runtime](https://monado.freedesktop.org/) implements direct mode, including when using an OpenHMD as HMD driver implementation. Though applications have to be written for the OpenXR API instead of the OpenHMD API. In a similar way, SteamVR implements direct mode when using SteamVR-OpenHMD, though applications have to be written for the OpenVR or OpenXR API to run on SteamVR.

Therefore, unless an OpenHMD application implements direct mode itself (at this time there is no application that does), extended mode has to be used with applications written for OpenHMD.

# Extended mode on Linux

Nvidia's proprietary driver and the open source AMD & Intel drivers on a recent (Ubuntu 18.10) X11 driver stack maintain a list of known HMD displays and automatically use direct mode for them.

Nvidia and Mesa use different methods to disable this special direct mode treatment.

## Using extended mode on Nvidia (Linux)

:warning: Enabling extended mode with the `AllowHMD` Xorg option will disable the nVidias direct mode support, until this setting is removed or disabled. :warning:

To put all HMD displays in extended mode using the nvidia driver [the Xorg option "AllowHMD" has to be set](https://github.com/OpenHMD/OpenHMD/wiki/Xorg).

## Using extended mode on AMD/Intel (Linux)

Each monitor connected to an output of the GPU has an individual property "non-desktop" that is automatically enabled for displays known by the kernel to be a HMD display. For more information [have a look here](https://haagch.frickel.club/#!drmlease.md).

`xrandr --props` lists all the outputs with their `non-desktop` status. xrandr will read the list of resolutions (modes) from displays with the `non-desktop` property set, but it will show their status as "disconnected". Showing a monitor output as "disconnected" prevents monitor configuration tools from attempting to activate these monitors. For direct mode implementations, this `non-desktop` property can be used by compositors to find displays that should be used for direct mode.

To disable the `non-desktop` property of a specific output like HDMI-A-0, run `xrandr --output HDMI-A-0 --set non-desktop 0`.
xrandr should now show this monitor as connected and the standard monitor configuration tool of the desktop environment should be able to extend the desktop to the HMD display.