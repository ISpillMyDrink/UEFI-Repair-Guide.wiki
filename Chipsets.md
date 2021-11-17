A few words on how the chipset is involved in the bring-up of the system.

## Intel Platform Controller Hub

### Hard Straps

#### HDA_SDO (Flash Descriptor Security Override)
+ Pulling this signal high disables access control as defined in the Flash Descriptor and halts the Management Engine after bring up
+ Sampled at the rising edge of PWROK