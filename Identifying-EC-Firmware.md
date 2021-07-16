Finding EC firmware within a UEFI image can be as easy as opening up UEFITool and looking at the first Padding section of the BIOS region,
these often contain the EC firmware and are easily identified by their size (between 64kB and 192kB) and content
("ENE" as part of the first couple of bytes, or "A5 A5 A5 A5 A5 A5" in hexadecimal for ITE chips).

## ITE Firmware
Firmware for ECs manufactured by ITE can be identified by their magic number in the first couple of bytes which seems to always start with "A5 A5 A5 A5 A5 A5" in hexadecimal.
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ITE_UEFITool.PNG)

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ITE_Hex.PNG)

## ENE Firmware
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ENE_UEFITool.PNG)

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EC_Section_ENE_Hex.PNG)

[Some Dells seem to have a specific EC region in Intel images, investigate further]