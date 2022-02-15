Images in AMI's capsule format are most commonly (but not necessarily) found with a .CAP file extension and are the most common capsule format used on desktop motherboards and some laptop brands. They are easiest extracted by opening them in [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft), right-clicking on the _AMI Aptio capsule_ in the _Structure_ view, selecting _Extract Body..._, and saving the image.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Extracting_Updates/AMI_Capsule_Extract.png)

These capsule files simply contain an additional header 2kB in size, so it's also possible to just remove the first 2kB of data with a hex editor though as it is always more advisable to visually compare the structure of the update image and the taken backup it is not recommended.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_HexPNG.PNG)

Those capsules do not necessarily contain the entire flash image, it might be necessary to [stitch](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Partial-Images#stitching) the extracted image together with the backup image taken from the machine.