# TWRP-Redmi-K40-Gaming-Poco-F3-GT
TWRP 3.5.2 custom recovery builds for Redmi K40 Gaming and Poco F3 GT

* Tested on the detailed versions, it should work fine.
* Download the version that exactly matches your current firmware, using the wrong version could cause your device to get stuck in Fastboot mode or enter a continuous boot loop.
* Note: It is recommended to have a backup file of the original `boot.img` from your current firmware version, in the event that something goes wrong, you can flash it back.
* At present, the basic, full-featured passcode-based lock screen version has been omitted.
* The recovery options are compiled by using a ramdisk from a different version and repacking it into the firmware's `boot.img`, I use `magickboot` to perform the repacking on Linux.

* Driver adb fastboot www.mediafire.com/file/14amsrrt4c4hxit/driver_adb_fastboot_installer.zip/file
