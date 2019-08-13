If you don’t see the NVIDIA graphics card listed under Device Manager, this means that the graphics card might be incorrectly detected by Windows. This guide will show the top methods to fix the problem.

## Method 1: Show Hidden Devices and Reinstall Graphics Driver 
This method is especially useful for fixing the problem caused by leftover drivers after replacing a video card . Follow these steps:

1. Open **Command Prompt** as **administrator**.
2. In Command Prompt, type 

   `set devmgr_show_nonpresent_devices=1` 

   and then press **Enter**.
3. Next type 

   `start devmgmt.msc`

   and then press **Enter**. This will open the Device Manager window for you to check for the graphics driver.

### If your gpu appears in the Device Manager List under **Display Adapters** then congratulations! You can now reboot your machine, and then just launch Device Manager again to update the device drivers.

4. Otherwise, click the **View menu** and select **Show hidden devices** from the drop-down menu. After that, Any devices that are not connected to the computer will be shown, and should include the NVIDIA Graphics card.
5. Uninstall each instance of the NVIDIA card and unknown device _(The unknown device will be listed under category Other devices. )._
_Note: NVIDIA graphics card may not be shown as its own device name. It could be unknown device, video controllers, etc. If you are not sure how to identify it, just uninstall the device that has a yellow mark on it._
6. After uninstalling, restart your computer then Windows will reinstall the driver automatically. However, for best practices you should re-launch Device Manager and check for updated drivers manually.

## Method 2: Loading the Default BIOS Profile 
This method could work as your system could be holding on to old information from a previous card. Simply reboot you machine and mash F2 (Might be different for different systems) to access the BIOS menu. From there just look for a settings section and look for something about resetting defaults.

## Method 3: Updating BIOS
Finally, if none of the previous steps have worked, you can check to see if your manufacturer has released a newer BIOS version than the one that you are currently running. For this navigate to your manufacturer's support or driver page and download the latest driver. _Note: Some BIOS revisions require you to step from one version to another before installing the latest one. Please read all documentation on their website about this before proceeding as failing to do so can result in "Bricking" your system._

This guide could not have been completed without the resources created by Camilla Mo at Drivereasy.com
More by Camilla (https://www.drivereasy.com/author/camilla-mo/)
Original post (https://www.drivereasy.com/knowledge/fix-nvidia-graphics-card-not-showing-device-manager/)