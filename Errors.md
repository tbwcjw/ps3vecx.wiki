* **Configuration file failed to parse**: There's something amiss about your config.txt file. Recreate it from the config.txt found in MENU/build/pkgfiles/USRDIR/config.txt.

* **Vectrex ROM (BIOS) was not found**: The rom.dat in USRDIR/rom is missing or corrupted. Redownload it from MENU/build/pkgfiles/USRDIR/rom/rom.dat

* **Failed to initialize audio thread**: The emulator failed to initialize the PPU thread for processing audio. Retry, or reboot the application, or reboot the system. (I'll work on it, honest)

* **Failed to initialize vecx emulator**: Probably a bug, usually comes from an audio thread/processing error.

* **Config file not found, creating it**: A bit of a non issue, recreates itself...

* **Failed to create a config file**: ...In theory. The system won't let us create a config.txt after not being able to find one. No sweat though; Recreate it from the config.txt found in MENU/build/pkgfiles/USRDIR/config.txt.

* **Failed to read one or more carts**: This could indicate a corrupted cartridge.

* **Failed to read one or more overlays**: Something about one of your overlays is incompatible or corrupted.

* **Failed to find the VECXEMU.SELF**: VECXEMU.SELF from USRDIR/ has gone missing. It can be redownloaded using an UPDATE_X.XX.zip found in releases.

* **Failed to find the VECXMENU.SELF**: Same as above, just for VECXMENU.SELF**.

* **Failed to find about.vec**: Not strictly necessary for anything, but can be redownloaded from VECTREXASM/about.vec

* **Failed to find controls.vec**: A little more necessary than the prior, if you want to know what the controls are, that is. Can be redownloaded from VECTREXASM/controls.vec