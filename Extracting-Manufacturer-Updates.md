Getting UEFI images from manufacturer updates is not always easy, many OEMs only offer executable firmware update programs that flash the firmware from Windows
with no obvious binary file we can use for external flashing.
Some OEMs use AMI's capsule format (.cap files), those are just the UEFI image with an additional header added to the beginning of the file.

## AMI Capsule Format
Files in AMI's capsule format can be easily extracted by opening them in UEFITool, right-clicking on 
ASUS Z170-A ATX motherboard firmware update file in AMI capsule format.
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/AMI_Capsule_UEFITool.PNG)

## Insyde Flash Firmware Tool (H2OFFT) Updates
Insyde FFT update file for an Acer Aspire E1-572G
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Installer.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_7zFolder.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_IsFlash_UEFITool.PNG)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Insyde_FFT_Extracted_UEFITool.PNG)