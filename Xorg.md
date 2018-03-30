# Extended Mode
nVidia changed their driver (which version?) to hide HMDs from X. If you need to re-enable them, you can add (something like) the following stanza to your X configuration. The key part is the "AllowHMD" option.

    $ cat /etc/X11/xorg.conf.d/99-HMD.conf 
    Section "Device"
        Identifier     "Device0"
        Driver         "nvidia"
    
        Option "AllowHMD" "yes"
    EndSection