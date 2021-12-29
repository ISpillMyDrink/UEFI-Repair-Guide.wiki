A few notes on reverse engineering UEFI firmware. _Don't expect much._

## Software Setup

+ [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
+ [efiSeek](https://github.com/DSecurity/efiSeek)
+ [Ghidra Firmware Utils](https://github.com/al3xtjames/ghidra-firmware-utils)

## The FIT Pointer
_TODO_

## The Reset Vector
All x86 processors start off executing from the so-called Reset Vector at address 0xFFFF:FFF0 (at least in theory).
Let's have a look at what that actually means in the context of a modern UEFI image. We'll use [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) to locate the Reset Vector in the firmware image of an ASUS ROG Z370-I mainboard by scrolling down to the end of the image where we can find the "SEC core" containing the following "Raw section" body which [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) tells us would be mapped to address 0xFFFF:FFC0.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Reversing/Reset_Vector_UEFITool.PNG)

Disassembly of the opcodes at the Reset Vector yields the following result:

```Assembly
90                      nop
90                      nop
e9 3b fc 00 00          jmp    0xfc42
00 fc                   add    ah,bh
00 00                   add    BYTE PTR [eax],al
00 00                   add    BYTE PTR [eax],al
00 f0                   add    al,dh
ff                      .byte 0xff
```

As we can see one of the first instructions to run is a jump instruction to address 0xFFFF:FC42. [UEFITool](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/wiki/Tool-List#uefitool-by-longsoft) tells us that this address must be somewhere inside of the "TE image section" just before the Reset Vector.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Reversing/Entry_Point_TE_Image_UEFITool.PNG)

Extracting the body of the TE image and disassembling it with Ghidra we see that the address 0xFFFF:FC42 is shortly after what Ghidra identifies as the TE image's module entry point.

![](https://github.com/ISpillMyDrink/UEFI-Repair-Guide/blob/main/Pictures/Reversing/Entry_Point_TE_Image_Disassembly.PNG)