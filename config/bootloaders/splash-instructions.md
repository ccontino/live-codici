# Custom Splash Image

To use a custom splash image:
1.  Create a PNG image with resolution **640x480**.
2.  Name it `splash.png`.
3.  Place it in this directory (`config/bootloaders/isolinux` for BIOS and `config/bootloaders/grub-pc` for EFI, though usually just one is targeted depending on build).

The build process should pick this up if configured correctly, or the hook can be extended to copy it if `live-build` default handling is insufficient.
