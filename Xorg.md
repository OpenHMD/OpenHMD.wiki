# Extended Mode on nVidia

With Extended mode, the user is responsible for enabling the display and extending the desktop to it, as well as moving a VR view to the display.

:warning: If you want to use direct mode again while AllowHMD is enabled, make sure that the display is disabled. If the desktop is currently extended to the HMD display, acquiring the display for direct mode will fail. :warning:

Starting around the release of SteamVR for Linux, nVidia changed their driver to hide HMDs from X, making them only usable in direct mode. See the [Extended Mode](Extended-Mode) article for more background information.

If you need to re-enable the displays for extended mode, for example for running OpenHMD applications, you can add (something like) the following stanza to your X configuration and restart X. The key part is the "AllowHMD" option.

For example, creating `/etc/X11/xorg.conf.d/99-HMD.conf`[1] and populating it with

    Section "Device"
        Identifier     "Device0"
        Driver         "nvidia"
    
        Option "AllowHMD" "yes"
    EndSection

[1] For Ubuntu, it should be `/usr/share/X11/xorg.conf.d/99-HMD.conf`

# Extended Mode on Intel and AMD

On Intel and AMD graphics, you can switch between direct mode and extended mode without restarting X, by setting the `non-desktop` property with xrandr:

    xrandr --output HDMI-A-0 --set non-desktop 0