Executable updaters for Insyde firmware are best extracted by opening (and keeping open) the updater and locating the
folder that is decompressed into the temporary file directory (%TEMP%).
_With some versions of Insyde Flasher executables it is possible to open the program directly with something like 7-Zip and extract the files without going through the trouble of running the program._

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Installer.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_7zFolder.PNG)

In the temporary directory locate the image files and copy them to another location. They usually have an extension of ".rom", ".bin", or ".fd" and should have a similar size to the ROM on the actual board.
At this point the updater program can be closed which will result in the temporary directory being deleted.
The files that we just copied need to be extracted before we can use them to flash.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_IsFlash_UEFITool.PNG)

Extraction can easily be done with the [Insyde Image Extractor](https://github.com/LongSoft/InsydeImageExtractor/) using the following command:

```Batch
extractor.exe PATH\TO\INPUT.fd PATH\TO\OUTPUT.bin
```

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Extracted_UEFITool.PNG)