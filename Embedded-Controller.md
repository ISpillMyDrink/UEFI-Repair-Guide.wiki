Embedded Controller (EC), sometimes also called SuperIOs, are small (generally) 32-bit microcontrollers that connect to the power button, the keyboard, trackpad, and other peripherals. They can also play a role in power management, battery life control, thermal control, and can even be involved in security implementations or used as secure storage outside the UEFI firmware.

OEMs therefore have to program such chips before they can be used on a machine.
Most of these ECs contain a small flash memory that is programmed pre-deployment, some have an external flash memory on the board,
and some contain the firmware in the main SPI flash that also contains the UEFI firmware.
Those BIOS-programmed ones are the ones we will be focusing on here.

## [6.1. Identifying EC Firmware](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Identifying-EC-Firmware)



## [6.2. Replacing EC Firmware](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Replacing-EC-Firmware)