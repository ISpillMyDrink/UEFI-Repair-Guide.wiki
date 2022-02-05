A few words on some of the more popular programming devices that can handle SPI flash, their benefits,
and disadvantages.
TODO: Instructions on how to use any of these programmers.

## 24xx/25xx Programming Hardware

### CH341A
The CH341A is a cheap programmer that can cost around 8€, works well with Flashrom on Linux and has been well tested by the community.

There is one problem with the CH341A though; whilst VCC is powered by a 3.3V LDO, in a lot of cases the CH341A itself is powered by 5V,
so all logic signals sent to the SPI flash will be at 5V level, which in theory can lower the life expectancy of the flash chips.
Not all versions of the CH341A have this problem and it can be fixed by modifying the PCB on those models that are affected.
Probing the MISO line of the CH341A with an oscilloscope whilst programming shows whether a given model is affected.

![Oscilloscope reading of the MISO line whilst programming with the CH341A](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/CH341A_Logic_Level.jpg)


### EZP2019
The EZP2019 is a programmer based on the CH552G that is almost as cheap as the CH341A and doesn't have any of its problems. It's a reliable tool and works with pretty much any given 25 series chip.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/EZP2019_Software.png)



### Raspberry Pi
- functional alternative to specialized programmers


### RT809F/H
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/RT809F_Hardware.jpg)
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/RT809F_Software.png)

### Xgecu TL866II+/T56
- powerful allround programmers
- functional software, easy to use, with powerful features
- expensive compared to stated alternatives, 50€ for the TL866II+ and around 150€ for the T56

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Xgecu_Software.PNG)