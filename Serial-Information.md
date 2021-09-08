How we can find and recover serial information from BIOS dumps and transplant them to our new image.
Will quickly go over Windows activation keys and other stuff that can be found in dumps.

## ASUS Machines with AMI Firmware
Most Intel-based ASUS laptops have serial information, Windows activation key, and a few other settings stored in what UEFITool parses as the second Padding section of the BIOS region (the non-empty space after the FS containing the NVRAM and before the next FS). It can be extracted from the original image and replaced as is in the new one.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/ASUS_Serial_Information.PNG)

ME Injector can be used to quickly check whether the Windows activation key was transferred correctly in these cases.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/ASUS_Windows_Key.PNG)