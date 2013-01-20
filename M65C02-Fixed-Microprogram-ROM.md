[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Instruction-Microprogram-Architecture)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)

The fixed microprogram provides a single 24-bit microword which provides status information regarding the current instruction (4 bits), and control signals (20 bits) that are applied to the M65C02 [ALU](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_ALU.v) when the variable microprogram has fetched all of the required operands from memory. The fixed microprogram consists of a 3-bit **Mode** field that defines the instruction mode of the current instruction; a 1-bit _RMW_ field that signals a Read-Modify-Write operation on memory; a 4-bit **Op** field the determines the _**ALU**_ function; a 3-bit **QSel** field which selects the left _**ALU**_ operand; a 1-bit _RSel_ field which selects the right _**ALU**_ operand; a 1-bit _CSel_ field whch selects the carry input of the _**ALU**_; a 3-bit **OSel** field which selects the _**ALU**_ output data (i.e. data source select); a 3-bit **WSel** field which selects the _**ALU**_ register (i.e. data destination select); a 5-bit **CCSel** field which selects the operation to perform on the flags or the conditional branch test; and an 8-bit **Msk** field used to implement the bit masks required by the Rockwell RMBx/SMBx and BBRx/BBSx instructions.




