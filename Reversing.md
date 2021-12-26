A few notes on reverse engineering UEFI firmware. _Don't expect much._

## Software Setup

+ [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
+ [efiSeek](https://github.com/DSecurity/efiSeek)
+ [Ghidra Firmware Utils](https://github.com/al3xtjames/ghidra-firmware-utils)

## The Reset Vector
All x86 processors start off in 16-bit mode and begin executing from the so-called Reset Vector at the address 0xFFFF:FFF0 (at least in theory).
Let's have a look at what that actually means in the context of a modern UEFI image. We'll use UEFITool to locate the reset vector in the firmware image of an ASUS ROG Z370-I mainboard by scrolling down to the end of the image where we can find a "Raw section" inside of a "Volume Top File" inside the "SEC Core".
![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Reversing/Reset_Vector_UEFITool.PNG)
Disassembly of the opcodes at the reset vector yields the following result:
`0:  90                      nop<br>
1:  90                      nop
2:  e9 3b fc 00 00          jmp    0xfc42
7:  00 fc                   add    ah,bh
9:  00 00                   add    BYTE PTR [eax],al
b:  00 00                   add    BYTE PTR [eax],al
d:  00 f0                   add    al,dh
f:  ff                      .byte 0xff `