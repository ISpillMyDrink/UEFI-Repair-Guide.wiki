Embedded Controller (EC), in desktop systems often times also called SuperIOs (SIO), on server platforms also called Baseboard Management Controllers (BMC), are small microcontrollers that play a pivotal role in a system's bringup. They connect to the power button, are responsible for powering up further power rails, play a role in power management, battery life control, charger identification, thermal control, and many others. They connect the keyboard, trackpad, and other "legacy" peripherals to the chipset. They can also be involved in security implementations or used as secure storage outside the UEFI firmware, for example to store the setup's supervisor password.

Most of these ECs (especially on mobile platforms) are programmable and either contain a writeable internal flash memory, have a seperate ROM on the board, or share storage components with the UEFI.

For typical problems that can arise due to bad EC firmware refer to [6. Embedded Controller Firmware](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Embedded-Controller-Firmware).

## Power Management (ACPI)


## Keyboard / KeyScan