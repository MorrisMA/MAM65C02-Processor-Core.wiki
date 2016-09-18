[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Address-Generator)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-ALU-Functional-Units)

This section provides details regarding the M65C02 core's implementation of the Arithmetic and Logic Unit (ALU) of the 6502/65C02 microprocessor. The M65C02 ALU is implemented as three modules: (1) [ALU](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_ALU.v), (2) [Binary Adder](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_BIN.v), and (3) [BCD Adder](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_BCD.v).

The block diagram provided below provides a top-level view of the M65C02 core's ALU module. The Binary Adder module is used for binary mode ADC/SBC instructions as well as DEC/DEX/DEY, INC/INX/INY, and CMP/CPX/CPY instructions. The BCD Adder module is only used for decimal ADC/SBC instructions. The remaining "functional" units described in the ALU block diagram below are behavioral blocks of RTL in the top-level ALU module. 

There is one discrepancy between the block diagram and then implementation of the M65C02 ALU. The transfer unit accesses the A, X, Y, S, P, and M ({OP2, OP1}) registers directly instead of through the Q multiplexer as implied in the block diagram below. This additional multiplexer is not shown in the diagram, but was incorporated into the M65C02 ALU to improve performance at the expense of more logic.

####Figure 4 - M65C02 Arithmetic and Logic Unit (ALU) Block Diagram
![M65C02 ALU Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_ALU.JPG)

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Address-Generator)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-ALU-Functional-Units)
