A few words on how the chipset is involved in the bring-up of the system.

## Intel Platform Controller Hub

### Hard Straps

#### Flash Descriptor Security Override (HDA_SDO)
+ Documented for 
+ Pulling this signal high disables access control as defined in the Flash Descriptor and halts the Management Engine after bring up
+ Sampled at the rising edge of PWROK