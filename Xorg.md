# Extended Mode
nVidia changed their driver (which version?) to hide HMDs from X. If you need to re-enable them, you can add (something like) the following stanza to your X configuration. The key part is the "AllowHMD" option.

For example, creating `/etc/X11/xorg.conf.d/99-HMD.conf`[1] and populating it with

    Section "Device"
        Identifier     "Device0"
        Driver         "nvidia"
    
        Option "AllowHMD" "yes"
    EndSection

[1] For Ubuntu, it should be `/usr/share/X11/xorg.conf.d/99-HMD.conf`