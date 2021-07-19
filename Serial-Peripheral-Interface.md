The Serial Peripheral Interface (SPI) is a four-wire serial bus often used in embedded systems and the de facto standard for communication
between a PC's chipset and the flash components that contain the firmware.
The SPI bus consists of the serial clock line (SCLK/SCK), the master output/slave input (MOSI), the master input/slave output (MISO), and the chip select line (SS/CS).
To establish communication via the SPI protocol, the master device (of which there can be only one on any given bus, and for our purposes will always be either the chipset or an embedded controller) selects the slave device via the CS line and drives the SCLK at a frequency less or equal to the maximum frequency supported by the slave (in Intel systems that will typically be 20, 33, or 50Mhz depending on the configuration of the PCH).
Each clock cycle the master sends 1 bit to the slave and the slave sends 1 bit to the master, so communication is full-duplex.

## Dual/Quad SPI
