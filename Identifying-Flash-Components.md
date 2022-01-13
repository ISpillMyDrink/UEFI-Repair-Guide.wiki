A few words on how to identify different flash components on any given board.

***

The following shows an Acer Aspire 5 mainboard where UEFI/BIOS is stored on a single, non-shared ROM (XM25QH64AHIG) with a capacity of 64 MBit close to the CPU/PCH package. Firmware for the Embedded Controller (ENE KB9022Q-D)  is stored in its internal 1 MBit flash.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Identifying_Flash/Acer_Aspire_5_Layout.png)

_On this board a corrupted or missing ROM would still allow the system to enter S5 and begin the S5-to-S0 sequence._

***

The following shows a Dell Vostro 15 mainboard where UEFI/BIOS aswell as EC firmware are stored on a single, shared ROM (MX25L12873F) with a capacity of 128 MBit close to the Embedded Controller (MEC1404-NU). On EC power-up the EC executes its internal Boot ROM code, enables power to the shared ROM, and reads its user firmware into embedded SRAM. The SPI bus connected to the ROM is shared by both EC and PCH, they also share the same chip select line and we can therefore assume that EC firmware read is only done at EC power-on and not during PCH operation.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Identifying_Flash/Dell_Vostro_15_Layout.png)

The firmware for the Embedded Controller is stored within the first filesystem of the BIOS Region containing the raw file with GUID "05CA0203-0FC1-11DC-9011-00173153EBA8".

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Identifying_Flash/Dell_Vostro_15_EC_Firmware.png)

_On this board a corrupted or missing ROM could stop the system from beginning the S5-to-S0 sequence._