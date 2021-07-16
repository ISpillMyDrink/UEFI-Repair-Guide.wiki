Finding EC firmware within a UEFI image can be as easy as opening up UEFITool and looking for either a complete "EC Region" or the first Padding section of the BIOS region, as these often contain the EC firmware and are easily identified by their size and content.

## ITE Firmware
Firmware for ECs manufactured by ITE can be identified by their magic number in the first couple of bytes which seems to always start with "A5 A5 A5 A5 A5 A5" in hexadecimal. Here is an example of an UEFI image from an ASUS X555UJ.
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ITE_UEFITool.PNG)

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ITE_Hex.PNG)

And here is an example of an UEFI image from a Lenovo NM-B911 board.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Region.PNG)

## ENE Firmware
Firmware for ECs manufactured by ENE can be identified by the string "ENE" within the first couple of bytes.
Here is an example of an UEFI image from an ASUS UX510UWK board.
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ENE_UEFITool.PNG)

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ENE_Hex.PNG)

[Some Dells seem to have a specific EC region in Intel images, investigate further]