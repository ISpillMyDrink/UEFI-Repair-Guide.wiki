Dell firmware updates are usually delivered as executable files and are easiest extracted with the help of [Dell PFS Extractor](https://github.com/platomav/BIOSUtilities/tree/master/Dell%20PFS%20BIOS%20Extractor).
```Batch
> python3 Dell_PFS_Extract.py /PATH/TO/INPUT.exe
```

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Dell_PFS_Extractor_Folder.PNG)

As the extracted images are only part of a full SPI ROM image, they will need to be [stitched](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Partial-Images#stitching) together with the help of the backup image taken of the machine.