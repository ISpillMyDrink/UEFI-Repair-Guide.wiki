Technical background on flash memory, specifically NOR flash.

## NAND vs NOR



## Erase, Read, Write
Modern flash is divided into erase segments and write segments, where an erase segment will have a size that is a multiple
of a write segment. In NOR flash a typical erase segment (or block) is 4K bits in size while a write can generally be done on
a per-byte basis.

## Reliability
NAND flash typically has a certain amount of defective cells straight out of production; this is due to the denser layout
of the transistors in NAND memory whilst NOR flash is generally expected to be fault-free.