Often times complete UEFI images are not available from the manufacturer, as they are not necessary for the firmware update process.
Some OEM updates only contain the BIOS Region, ME Region, or just the EC Region/Section. Even though we cannot flash those images directly, we may still be able to transplant the partial images to our original one. This is done easiest with the help of [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft).

## Comparing Sections

In this example we'll take a look at an Acer Aspire V5-132. This is what [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) parses from our original image:

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Updates/Acer_Aspire_V5-132_Original.PNG)

And this is the available update image from Acer:

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Updates/Acer_Aspire_V5-132_Update.PNG)

We note that the structure of the original BIOS Region looks very similar to the content of the file we find within the sub-partition of the update capsule from Acer, only the FpNvStorage volume seems to be different, which we would expect as this volume contains the Non-Volatile RAM (NVRAM) and needn't be populated in a clean image. The size of the BIOS Region and the body of the file are also the same.

We can now extract the body of the file with [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) to get the BIOS Region that we'd like to replace.


***


In this next example, we'll look at an update for an ASUS FX705GM. The original image as parsed by [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) looks like this:

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Updates/ASUS_FX705GM_Original.PNG)

And the available update capsule from ASUS looks like this:

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Updates/ASUS_FX705GM_Update.PNG)

To note here is that the image contained within the AMI capsule matches our original BIOS region both in size as well as structure up to the last volume at offset 0xC00000 (which is also the size of our original BIOS region). This last volume seems to contain an update for the Management Engine of this machine and is likely executed during the update procedure. As it isn't required for stitching together our backup with the update, we will cut it out of the image after extracting the image from the capsule by opening the resulting file in a hex editor and removing any content starting at offset 0xC00000 to the end of the file. The resulting image looks like this:

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Partial_Updates/ASUS_FX705GM_Update_Extracted.PNG)

## Stitching

Having identified correct replacement sections, we can now continue with stitching together our backup image taken from the machine with the extracted parts from update images.

Continuing the example of the Acer Aspire V5-132, we can now open the backup image with [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) (old engine version), click on the BIOS Region to select it and press "Ctrl+R" (or "Replace as is..." in the right-click menu) to replace the entire Region with the file we have extracted before.

After doing so we are left with a new image, containing the old Descriptor and ME Region and the BIOS Region extracted from the Update image.
When faced with a no-POST situation as was the case in this particular example, it's a good idea to afterwards [clean the ME Region](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/ME-Cleaning) of the image (on Intel platforms) to be left with a clean image that can be used with any machine of that particular model.