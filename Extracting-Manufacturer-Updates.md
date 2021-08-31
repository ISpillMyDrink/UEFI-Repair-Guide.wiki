Getting UEFI images from manufacturer updates is not always easy, many OEMs only offer executable firmware update programs that flash the firmware from Windows
with no obvious binary file we can use for external flashing.

## AMI Capsule Format
Files in AMI's capsule format are extracted easiest by opening them in UEFITool, right-clicking on the image inside,
and extracting it as is.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_UEFITool.PNG)

These capsule files simply contain an additional header 2kB in size, so it's also possible to just remove the first 2kB of data with a hex editor.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_HexPNG.PNG)

## Insyde Flash Firmware Tool (H2OFFT) Updates
Executable updaters for Insyde firmware are best extracted by opening (and keeping open) the updater and locating the
folder that is decompressed into the temporary file directory (%TEMP%).
_With some versions of Insyde Flasher executables it is possible to open the program directly with something like 7-Zip and extract the files directly without going through the trouble of running the program._

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Installer.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_7zFolder.PNG)

In the temporary directory locate the files with .bin or .fd file extension and copy them to another location.
At this point the updater program can be closed which will result in the temporary directory being deleted.
The files that we just copied need to be extracted before we can use them to flash.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_IsFlash_UEFITool.PNG)

Extraction can easily be done with the [Insyde Image Extractor](https://github.com/LongSoft/InsydeImageExtractor/).

`extractor.exe PATH\TO\INPUT.fd PATH\TO\OUTPUT.bin`

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Extracted_UEFITool.PNG)