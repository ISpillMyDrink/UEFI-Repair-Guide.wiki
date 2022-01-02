A few words on how the chipset is involved in the bring-up of the system.

## Intel Platform Controller Hub

### Power Planes

#### Processor
+ Controlled by [SLP_S3#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_s3-s3-sleep-control)

#### Main
+ Controlled by [SLP_S3#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_s3-s3-sleep-control)

#### Memory
+ Controlled by [SLP_S4#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_s4-s4-sleep-control) / [SLP_S5#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_s5-s5-sleep-control)

#### Management Engine
+ Controlled by [SLP_A#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_a-active-sleep-well-control)
+ Signal may be used to control ME, LAN subsytem, and SPI flash power.

#### LAN
+ Contrlled by [SLP_LAN#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_lan-lan-subsystem-sleep-control)

#### Suspend Well
+ Controlled by [SLP_SUS#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#slp_sus-deep-sx-indication)

### Hard Straps

#### SPI Operation Voltage Select (SPIVCCIOSEL)
+ Pulling this signal high will configure the SPI bus to use 1.8v logic, pulling it low will configure the SPI bus to use 3.3v logic

#### Boot BIOS Strap
+ GPP_B22/GSPI1_MOSI on 100 Series, C230 Series, 300 Series
+ Pulling this signal high will configure the PCH to read firmware from LPC, pulling it low will configure the PCH to read from SPI (Default)
+ SATA1GP/GPIO19 (BBS0) and GPIO51 (BBS1) on 7 Series, 9 Series, X99 Series, C610 Series
+ Pulling BBS0 and BBS1 high will configure the PCH to read firmware from SPI, pulling them low will configure the PCH to read from SPI
+ Sampled at the rising edge of [PWROK](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#pwrok-power-ok)

#### Flash Descriptor Security Override (HDA_SDO)
+ Pulling this signal high disables access control as defined in the Flash Descriptor and halts the Management Engine after bring up
+ Sampled at the rising edge of [PWROK](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#pwrok-power-ok)


### Boot-Block Update Scheme / Top-Block Swap
_TODO_

## Intel Apollo Lake SoC

### Hard Straps

#### Flash Descriptor Security Override (GPIO_118)
+ Pulling this signal high disables access control as defined in the Flash Descriptor and halts the Management Engine after bring up
+ Strap will be ignored if Flash Descriptor Pin-Strap Ignore soft strap has been set
+ Sampled at the rising edge of [RSMRST#](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Signals-List#rsmrst-resume-well-reset)