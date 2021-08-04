Often times complete UEFI images are not available from the manufacturer, as they are not necessary for the firmware update process.
Some OEM updates only contain the BIOS Region, ME Region, or just the EC Region/Section. Even though we cannot flash those images directly, we may still be able to transplant the partial images to our original one. This is done easiest with the help of UEFITool.

In this example we'll take a look at an Acer Aspire V5-132. This is what UEFITool parses from our original image:
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Update_Image_Original.PNG)

And this is the available update image from Acer:
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Update_Image.PNG)