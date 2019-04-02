OpenHMD is a library that contains several open source drivers for HMDs ("head mounted display", or simply VR headset) many of which have been written after reverse engineering commercial HMDs like the HTC Vive or the Oculus Rift.

OpenHMD's drivers are complete self-contained reimplementations. They do not use or require any proprietary SDKs/runtimes like for example SteamVR. This makes OpenHMD's drivers very portable. They can be compiled and run on Windows, Mac OS X, Linux and BSD. They can also be used on ARM (e.g. Raspberry Pi) and other CPU architectures.

Unfortunately reimplementing drivers is arduous and many of the OpenHMD drivers are not yet as feature complete as their official counterparts.
Most OpenHMD drivers at this time only track the rotation of a HMD and lack the ability to track the position in space. But there has been some good progress in implementing some positional tracking systems. Another feature that some drivers lack is lens distortion correction so that viewing a VR scene through the HMD will have visible distortions.

OpenHMD is implemented as a library that applications can link to. There is no "service" or other "runtime" that has to be installed or run separately, an application using OpenHMD loads the OpenHMD library and starts using the hardware directly through the dlibrary.

## What OpenHMD provides

OpenHMD provides functionality required for applications to implement VR support. A selection of processed device data provided by OpenHMD:

* The current pose (rotation and - if OpenHMD supports it on the hardware - position) of a HMD as a quaternion and a vector.
* The current poses of VR motion controllers
* The trigger/touchpad/button input of VR controllers
* A projection matrix per eye, fitting the HMD's hardware specifics, that can be directly used in OpenGL.
* A model-view matrix per eye, simplifying rendering an OpenGL scene from the viewpoint of each eye.
* Lens distortion parameters including chromatic aberration in the [panotools distortion model](https://github.com/OpenHMD/OpenHMD/wiki/Universal-Distortion-Shader).
* OpenGL 2, 3 and ES shaders that can be used for rendering a scene by using the lens distortion correction parameters.
* Many hardware specific values that can be interesting for advanced use cases like field of view, IPD, the exact position of the lenses, ...


## What OpenHMD does not provide

* A compositor or other framework for rendering to a HMD. An application using OpenHMD is responsible for creating a window the size of the HMD display and applying the lens distortion shader itself. Example code how to do this can be found in `examples/opengl`. This means unless an application implements direct mode on its own (basicall no application does this), OpenHMD applications will not support direct mode and [extended mode must be used](https://github.com/OpenHMD/OpenHMD/wiki/Extended-Mode).
* All drivers at the same support level as official drivers. The current support status can be found [on the OpenHMD website](http://www.openhmd.net/index.php/devices/).
* A drop in replacement for other VR runtimes or SDKs. To use an application with OpenHMD, it has to be developed for using OpenHMD's API.
  * Examples of applications that use OpenHMD: Blender, Godot games that include the godot-openhmd addon, VLC 4.0 (not yet released).
  * If other Runtimes/SDKs provide an interface for device plugins, a device plugin using OpenHMD as backend can be developed. For an example See SteamVR-OpenHMD below.

## SteamVR-OpenHMD

SteamVR is Valve's closed source VR runtime which comes with a closed source driver for the Vive (Linux, Windows) and wrappers for closed source drivers from Oculus (Windows) and Microsoft WMR (Windows).

SteamVR provides a plugin architecture that allows anyone to write a HMD hardware driver for SteamVR. [SteamVR-OpenHMD](https://github.com/ChristophHaag/SteamVR-OpenHMD) is such a driver plugin that uses OpenHMD's drivers in the background, which makes all HMDs supported by OpenHMD available in SteamVR. In this use case applications that are written for OpenVR/SteamVR are run on top of SteamVR, while SteamVR will make use of OpenHMD's HMD drivers.

Note that SteamVR contains a compositor that supports direct mode (Linux: Vulkan based, Windows: Direct3D based) which will always perform rendering to the HMD. The SteamVR compositor can also run in extended mode, but running in direct mode is more desirable and extended mode should not be used with SteamVR-OpenHMD.

## Getting started with code

OpenHMD comes with two examples: examples/simple and examples/opengl. The opengl example is not built by default, use `cmake -DOPENHMD_EXAMPLE_SDL=ON` or `meson -Dexamples=simple,opengl` to enable it.

The simple example takes one argument, which is the number of the device to open. OpenHMD assigns a sequential number to each of the devices that are attached, in the order of the drivers that are initialized. This means that the numbering can change between runs when additional devices are connected or disconnected. Applications can query the list of attached devices for the name and type of the device and let the user choose a device at runtime. The examples omit this to keep things simple.

To compile an application for OpenHMD, `<install prefix>/include/openhmd` should be in the include path and the application should link to `openhmd`, on Linux OpenHMD installs an `openhmd` pkg-config file for this. To make sure an application is compiled with an up to date version of OpenHMD on all distributions (in Ubuntu 18.10, Debian Buster only 0.2 is available which is several years old), it might be a good idea to include OpenHMD as a git submodule and compile it with the application. Both static and shared linking can be used.

A simple example should follow these steps:

Create a context:

    ohmd_context* ctx = ohmd_ctx_create();

Open a device (device_idx = 0 is usually a HMD, but giving the user a choice is nicer):

    ohmd_device* hmd = ohmd_list_open_device(ctx, device_idx);

By default OpenHMD asynchronically polls devices at an appropriate rate, so there is no requirements for applications to poll the devices at specific timings to keep the usb connection happy. However, when an application wants to query up to date values like the device's pose, it must first call an update function:

    ohmd_ctx_update(ctx);

Get values necessary for rendering the scene and then render the final output:

    ohmd_device_getf(hmd, OHMD_LEFT_EYE_GL_PROJECTION_MATRIX, &projection_matrix_left);
    ohmd_device_getf(hmd, OHMD_RIGHT_EYE_GL_MODELVIEW_MATRIX, &projection_matrix_right);
    ohmd_device_getf(hmd, OHMD_RIGHT_EYE_GL_MODELVIEW_MATRIX, &model_view_matrix);
    // render output

And lastly, clean up:

    ohmd_ctx_destroy(ctx);