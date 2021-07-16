Relevant specifications to look out for when replacing SPI flash.

### Vendor Specific Component Capabilities
For Intel-based systems with Management Engine firmware it's important to choose replacement flash that is contained in the ME's
Vendor Specific Component Capabilities (VSCC) table. To check this we can open the dumped UEFI image from our original flash with
UEFITool.
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/VSCC_Table.PNG)