Embedded Controller (EC), sometimes more specifically called Keyboard Controller (KBC) or SuperIO (SIO), are small general-purpose ICs
that connect to the power button, the keyboard, trackpad, and other legacy peripherals on many modern system.
Some ECs have GPIOs (General Purpose Input Output pins) that can be programmed and made to function as charger detection pins for example [More research on EC GPIOs necessary].
OEMs therefore have to program such chips before they can be used on a machine.
Most of these ECs contain a small flash memory that is programmed pre-deployment, some have an external flash memory on the board,
and some are programmed by the system's main BIOS at powerup [Citation needed].
Those BIOS-programmed ones are the ones we will be focusing on here.