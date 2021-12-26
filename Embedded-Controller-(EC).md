Embedded Controller (EC) are low-power, single-chip microcontroller embedded into most mobile computer platforms. They manage key system functions such as power distribution including the power on process and thermal management, and control a multitude of peripherals such as keyboard and trackpad.

The EC is typically connected to the southbridge through the Low Pin Count (LPC) bus or the Extended Serial Peripheral Interface (eSPI) bus.

Typical manufacturers for ECs are ENE, ITE, Nuvoton, SMC, and Renesas.

## The Power On Process
On a typical mobile computer platform the EC is powered the second either the primary battery or AC adapter power is present.
Once the EC is powered up it will start to load its firmware which could either be stored in internal flash or on an externally connected flash component. The EC listens to the power button signal and once detected begins the power on process.

## Super I/O (SIO)
_TODO_


## Baseboard Management Controller (BMC)
_TODO_

For typical problems that can arise due to bad EC firmware refer to [6. Embedded Controller Firmware](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Embedded-Controller-Firmware).