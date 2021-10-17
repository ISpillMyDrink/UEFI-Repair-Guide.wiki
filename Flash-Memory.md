Technical background on flash memory, specifically NOR flash.

## NAND vs NOR



## Erase, Read, Write
Modern flash is divided into erase segments and write segments, where an erase segment will have a size that is a multiple
of a write segment. In NOR flash a typical erase segment (or block) is 4KB in size while a write can generally be done on
a per-byte basis. A block first needs to be erased before any writes can be done to it.

## Reliability
NAND flash typically has a certain amount of defective cells straight out of production; this is due to the denser layout
of the transistors in NAND memory whilst NOR flash is generally expected to be fault-free.



## SPI Flash
_TODO_