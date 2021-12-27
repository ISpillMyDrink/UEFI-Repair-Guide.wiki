Files in AMI's capsule format are extracted easiest by opening them in [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft), right-clicking on the image inside,
and extracting it as is.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_UEFITool.PNG)

These capsule files simply contain an additional header 2kB in size, so it's also possible to just remove the first 2kB of data with a hex editor.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_HexPNG.PNG)

Those capsules do not necessarily contain the entire flash image, it might be necessary to [stitch](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Partial-Images#stitching) the extracted image together with the backup image taken from the machine.