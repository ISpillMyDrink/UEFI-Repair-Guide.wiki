When replacing SPI flash, it's usually a good idea to use the exact same chip as was originally on the board though
it is possible to replace with similar ones. When doing so, there are a few things that have to be taken into account.

## Vendor Specific Component Capabilities
For Intel-based systems it's important to choose replacement flash that is contained in the Management Engine's
Vendor Specific Component Capabilities (VSCC) table. If the replacement chip is not contained in this table the ME
may not be able to communicate with the chip.
To check this we can open the dumped UEFI image from our original flash with UEFITool and read the VSCC table
from the Descriptor region.
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/VSCC_Table.PNG)