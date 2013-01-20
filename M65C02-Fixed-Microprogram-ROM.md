[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)

# Introduction

The fixed microprogram of the M65C02 core is essentially half of the instruction decoder for the M65C02 core. A second instruction decoder is included in the variable microprogram of the M65C02 core. The M65C02's fixed microprogram provides the fixed control and status fields of each instruction. As a result, the fixed microprogram provides a single 32-bit microprogram word (microword) which is selected once per instruction when the instruction is fetched. It is updated when the instruction fetch cycle completes, and is held in a register until the next instruction's opcode is fetched by the variable microprogram of the M65C02 core.

## M65C02 Core Mode field (3 bits)

The type of instruction cycle that the M65C02 core is performing is provided by the _**Mode**_ field. The M65C02 core indicates to external logic the type of cycle of the current instruction using this field. This field is intended to allow the M65C02 core's user to develop custom logic external to the M65C02 core that can modify the behavior of his 65C02 implementation based on the instruction mode that this field indicates.

### Table 1: M65C02 Core Mode
```verilog
STP .asm 0 -- Stop Processor Instruction
INV .asm 1 -- Invalid Instruction
BRK .asm 2 -- BRK Instruction/Trap/Interrupt
JMP .asm 3 -- Bcc/JMP/JSR/RTS/RTI Instruction
STK .asm 4 -- Stack Operation Instruction (PLx/PHx)
INT .asm 5 -- Internal Operation Instruction
MEM .asm 6 -- Memory Operation Instruction
WAI .asm 7 -- Waiting for Interrupt Instruction (NMI/IRQ)
```
#### _STP_
The fixed provides status information regarding the current instruction (4 bits), and control signals (20 bits) that are applied to the M65C02 [ALU](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_ALU.v) when the variable microprogram has fetched all of the required operands from memory. The fixed microprogram consists of a 3-bit **Mode** field that defines the instruction mode of the current instruction; a 1-bit _RMW_ field that signals a Read-Modify-Write operation on memory; a 4-bit **Op** field the determines the _**ALU**_ function; a 3-bit **QSel** field which selects the left _**ALU**_ operand; a 1-bit _RSel_ field which selects the right _**ALU**_ operand; a 1-bit _CSel_ field whch selects the carry input of the _**ALU**_; a 3-bit **OSel** field which selects the _**ALU**_ output data (i.e. data source select); a 3-bit **WSel** field which selects the _**ALU**_ register (i.e. data destination select); a 5-bit **CCSel** field which selects the operation to perform on the flags or the conditional branch test; and an 8-bit **Msk** field used to implement the bit masks required by the Rockwell RMBx/SMBx and BBRx/BBSx instructions.




