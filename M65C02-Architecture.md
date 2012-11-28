[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core)
##M65C02 Architecture
The M65C02 is an example of a microprogrammed microprocessor. The original 65C02 may also be considered to be microprogrammed, but it uses a Progammable Logic Array (PLA) for its control store instead of synchronous block RAMs. Although the M65C02 is not specifically targeted at Xilinx FPGAs, the HDL is written in a manner that infers block RAMs such as those provided by the RAM-based FPGAs of Xilinx and Altera. (There may be FPGAs from other vendors, Lattice, Atmel, and Actel (now Microsemi), that may also provide sufficient resources as to support the implementation of the M65C02.

As a microprogrammed microprocessor, the M65C02 is divided into random logic and a microprogram store. In fact, the complex nature of the addressing modes of the 65C02 architecture lead to the implementation of a split microprogram store:

    (1) a Fixed Microprogram Store (256 x 24)
    (2) a Variable Microprogram Store (512 x 32)

The fixed microprogram store is addressed once per instruction cycle, and the variable microprogram store controls the instruction sequences. The fixed microprogram provides a single 24-bit microword which provides status information regarding the current instruction (4 bits), and control signals (20 bits) that are applied to the ALU when the variable microprogram has fetched all of the required operands from memory. The variable microcode provides a 32-bit microword each microcycle. The variable microword consists of a 4-bit **I** field for controlling the operation of the M65C02 Microprogram Controller (MPC); a 9-bit **uP_BA** field for providing microprogram branch addresses; a 1-bit _ZP_ field to control the zero page addressing page wrapping logic; a 2-bit **MemTyp** field to specify the memory type (page 0, page 1, data memory, or program memory) of the microcycle; a 4-bit **NA_Op** field to specify the next address output (AO); a 2-bit **PC_Op** field to specify the operation to be performed on the program counter (contained in the address generator module); a 2-bit **IO_Op** field to specify the I/O operation to be performed (data read/write, and instruction fetch); a 2-bit **StkOp** field for controlling the page 1 address, **StkPtr**; a 3-bit **Reg_WE** field to write registers in the ALU (A, X, Y, S, P); and finally, a 1-bit _ISR_ field for controlling the bit settings of the D and I flag in the Program Status Word (PSW) on entry into the trap handler routine.

The split microprogram architecture was adopted because the ALU control signals are fixed for each opcode, and there was no easy way to share control signals generally used to implement the instruction sequencing needed by each opcode. In fact, in many cases, it is not necessary for the sequencer to "know" what register is being affected by an ALU operation; the **Reg_WE** field in the variable microprogram acts as a write enable in these cases. Therefore, rather than expand the variable microcode by the width of the active fields in the fixed microcode, and carry that static data around with each variable microprogram microword, a separate microprogram ROM was used to look up during instruction decode the microword that needed to be applied to the ALU.

***
###M65C02 Core
Figure 1 provides a top level block diagram of the M65C02 core logic module, [M65C02_Core.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_Core.v). A top to bottom view of the block diagram corresponds roughly to the internal organization of the M65C02 core module. There are three (3) major instantiated sub-modules: (1) _**MPC**_ - [M65C02_MPCv3.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_MPCv3.v), (2) _**Address Generator**_ - [M65C02_AddrGen.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_AddrGen.v), and (3) _**ALU**_ - [M65C02_ALU.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_ALU.v). Each of these modules will be discussed in greater detail below.

In addition to these three sub-modules, there are two inferred block RAMs in the module to hold the fixed microcode, [M65C02_Decoder_ROM.coe](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Memory-Images/M65C02_Decoder_ROM.coe), and the variable microcode, [M65C02_uPgm_V3a.coe](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Memory-Images/M65C02_uPgm_V3a.coe). These memory image files are used by the synthesizer to initialize the block RAMs. The current implementation does not support the concept of a writable control store, but that capability is may be added in the future. The source files corresponding to the memory image files are found here: [M65C02_Decode_ROM.txt](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Microprogram-Sources/M65C02_Decoder_ROM.txt) and [M65C02_uPgm_V3a.txt](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Microprogram-Sources/M65C02_uPgm_V3a.txt).

####Figure 1 - M65C02 Core Block Diagram.
![M65C02 Core Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_Core.JPG)

Inputs to the core are the signals shown outside the left boundary of the diagram: *Int*, **Vector**, *Wait*, **uLen**, and **DI**. Outputs of the core are the signals shown outside the right boundary of the diagram: *IRQ_Msk*, *IntSvc*, **MC**, **MemTyp**, *Rdy*, **Mode**, *RMW*, *Done*, *SC*, **IO_Op**, **AO**, and **DO**. Although not shown as an input, **pIntHndlr** is a parameter that must be specified; **pIntHndlr** determines which microword in the microprogram is the start of the interrupt/trap handler sequence. If **pIntHndlr** is not set, then the interrupt/trap handler will default to 0, and any interrupt/trap taken by the core will reset/reinitialize the core.

At the top of the diagram is the _**MPC**_

***
####Figure 2 - M65C02 Address Generator Block Diagram.
***
####Figure 3 - M65C02 Arithmetic and Logic Unit (ALU) Block Diagram
![M65C02 ALU Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_ALU.JPG)
