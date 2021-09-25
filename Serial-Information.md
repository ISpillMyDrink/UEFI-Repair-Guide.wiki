It's often times necessary to transfer serial information, Windows activation keys, etc. from corrupted to functional dumps.
As there is no universal tool to achieve this, it is often times a matter of looking for differences between images with something like a hex editor.

Serial information is usually contained in what UEFITool parses as Padding between UEFI structures, which greatly reduces the amount of data we need to manually compare.

## ASUS Machines with AMI Firmware
Most Intel-based ASUS laptops have serial information, Windows activation key, and a few other settings stored in what UEFITool parses as the second Padding section of the BIOS region (the non-empty space after the FS containing the NVRAM and before the next FS). It can be extracted from the original image and replaced as is in the new one.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/ASUS_Serial_Information.PNG)

ME Injector can be used to quickly check whether the Windows activation key was transferred correctly in these cases.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/ASUS_Windows_Key.PNG)