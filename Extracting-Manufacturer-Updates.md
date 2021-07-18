Getting UEFI images from manufacturer updates is not always easy, many OEMs only offer executable firmware update programs that flash the firmware from Windows
with no obvious binary file we can use for external flashing.

## AMI Capsule Format
Files in AMI's capsule format are extracted easiest by opening them in UEFITool, right-clicking on the image inside,
and extracting it as is.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_UEFITool.PNG)

These capsule files simply contain an additional header 2kB in size, so it's also possible to just remove the first 2kB of data with a hex editor.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_HexPNG.PNG)

## Insyde Flash Firmware Tool (H2OFFT) Updates
Insyde FFT update file for an Acer Aspire E1-572G
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Installer.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_7zFolder.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_IsFlash_UEFITool.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Extracted_UEFITool.PNG)