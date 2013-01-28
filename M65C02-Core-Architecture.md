[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Controller)

Figure 1 below provides a top level block diagram of the M65C02 core logic module, [M65C02_Core.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_Core.v).

####Figure 1 - M65C02 Core Block Diagram.
![M65C02 Core Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_Core.JPG)

A top to bottom view of the block diagram corresponds roughly to the internal organization of the M65C02 core module. There are three (3) major instantiated sub-modules:

1. _**MPC**_ - [M65C02_MPCv3.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_MPCv3.v);

2. _**Address Generator**_ - [M65C02_AddrGen.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_AddrGen.v); and

3. _**ALU**_ - [M65C02_ALU.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_ALU.v).

Each of these modules will be discussed in greater detail in sections which follow.

In addition to these three sub-modules, there are two inferred block RAMs acting as microprogram ROMs:

1. [Fixed Microword ROM](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Fixed-Microprogram-ROM#wiki-Fixed-Microprogram-ROM-Format),

2. [Variable Microword ROM](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM#wiki-Variable-Microprogram-ROM-Format).

These ROMs are initialized using memory initialization files [M65C02_Decoder_ROM.coe](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Memory-Images/M65C02_Decoder_ROM.coe), and
[M65C02_uPgm_V3a.coe](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Memory-Images/M65C02_uPgm_V3a.coe), respectively. The source files corresponding to the memory image files are [M65C02_Decode_ROM.txt](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Microprogram-Sources/M65C02_Decoder_ROM.txt), and [M65C02_uPgm_V3a.txt](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Microprogram-Sources/M65C02_uPgm_V3a.txt), respectively. The [architecture](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture) and design of these [fixed](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Fixed-Microprogram-ROM) and [variable](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM) microprogram files have been previously discussed. _(The current implementation does not support the concept of a writable control store, but that capability may be added in the future.)_ 

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Controller)
