It is generally impossible to determine whether any given firmware image is corrupted in some way or another but there are some obvious indicators
of corruption that can still be checked.

## Invalid Checksums
A section with corrupted body might be marked by [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) as having an invalid checksum. By comparing a dump with a known-working or update image we can easily spot those. _Note that UEFITool might mark perfectly valid sections as having an invalid checksum. Comparison with a good image is still required!_

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Comparison_UEFITool_HP.PNG)

## Missing Sections
A section with corrupted header will show up as a "Non-Empty Padding" section in [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft). By comparing a dump to a known-working or update image we can easily spot those.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Compairson_UEFITool_Dell.PNG)