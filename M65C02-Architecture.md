[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core)
##M65C02 Architecture
The M65C02 is an example of a microprogrammed microprocessor. The original 65C02 may also be considered to be microprogrammed, but it uses a Progammable Logic Array (PLA) for its control store instead of synchronous block RAMs. Although the M65C02 is not specifically targeted at Xilinx FPGAs, the HDL is written in a manner that infers block RAMs such as those provided by the RAM-based FPGAs of Xilinx and Altera. (There may be FPGAs from other vendors, Lattice, Atmel, and Actel (now Microsemi), that may also provide sufficient resources as to support the implementation of the M65C02.

As a microprogrammed microprocessor, the M65C02 is divided into random logic and a microprogram store. In fact, the complex nature of the addressing modes of the 65C02 architecture lead to the implementation of a split microprogram store:

    (1) a Fixed Microprogram Store
    (2) a Variable Microprogram Store

The fixed microprogram store is addressed once per instruction cycle, and the variable microprogram store controls the instruction sequences. The fixed microprogram provides a single 32-bit microword which provides statis information regarding the current instruction, and control signals that are applied to the ALU when the variable microprogram has fetched all of the required operands from memory. The split microprogram architecture was adopted because the ALU control signals are fixed for each opcode, and there was no easy way to share control signals generally used to implement the instruction sequencing needed by each opcode. Therefore, rather than expand the variable microcode by the width of the active fields in the fixed microcode, and carry that static data around with each variable microprogram microword, a separate microprogram ROM was used to look up during instruction decode the microword that needed to be applied to the ALU.

###Figure 1 - M65C02 Core Block Diagram.
![M65C02 Core Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_Core.JPG)

###Figure 2 - M65C02 Address Generator Block Diagram.

###Figure 3 - M65C02 Arithmetic and Logic Unit (ALU) Block Diagram
![M65C02 ALU Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_ALU.JPG)
