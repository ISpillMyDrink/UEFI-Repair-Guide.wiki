Often times complete UEFI images are not available from the manufacturer, as they are not necessary for the firmware update process.
Some OEM updates only contain the BIOS Region, ME Region, or just the EC Region/Section. Even though we cannot flash those images directly, we may still be able to transplant the partial images to our original one. This is done easiest with the help of UEFITool.

In this example we'll take a look at an Acer Aspire V5-132. This is what UEFITool parses from our original image:
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Update_Image_Original.PNG)

And this is the available update image from Acer:
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Update_Image.PNG)

We note that the structure of the original BIOS Region looks very similar to the one we find within the sub-partition of the update capsule from Acer, only the FpNvStorage volume seems to be different, which we would expect as this volume contains the Non-Volatile RAM (NVRAM) and needn't be populated in a clean image. The size of the BIOS Region and the body of the file are also the same. So we can just extract the body of the file and use UEFITool (old engine version) to replace the entire BIOS Region of our original image as is with the one extracted from the update.