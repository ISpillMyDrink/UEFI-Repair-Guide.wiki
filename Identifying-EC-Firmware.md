Finding the EC Region of an image can be as easy as opening up UEFITool and looking at the first Padding section of the BIOS region,
these often contain the EC firmware and are easily identified by their size (between 64kB and 192kB) and content
("ENE" as part of the first couple of bytes, or "A5 A5 A5 A5 A5 A5" in hexadecimal for ITE chips).

![128kB ITE EC firmware of an ASUS X55UJ, located at the beginning of the BIOS region.](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/EC_Section_ITE_UEFITool.PNG)

![Hex representation of the data, "A5 A5 A5 A5 A5 A5" is part of the magic number identifying ITE firmware](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/EC_Section_ITE_Hex.PNG)

[Some Dells seem to have a specific EC region in Intel images, investigate further]