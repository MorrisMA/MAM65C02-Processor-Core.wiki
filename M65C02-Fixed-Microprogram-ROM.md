[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)

## Introduction

The fixed microprogram ROM of the M65C02 core is essentially half of the instruction decoder for the M65C02 core. A second instruction decoder is included in the variable microprogram ROM of the M65C02 core. _(The instruction decoder in the variable microprogram ROM provides the first microprogram state of an instruction and then jumps to the second microprogram state of an instruction. If the instruction is a single cycle instruction, then that variable microprogram ROM state executes the instruction and fetches the next instruction. This structure allows the execution cycle of many instructions to be overlapped with the instruction fetch cycle of the next instruction, i.e. this structure essentially allows partial pipelining of the 6502/65C02.)_ The M65C02's fixed microprogram ROM provides the fixed control and status fields of each instruction. As a result, the fixed microprogram ROM provides a single 32-bit microprogram word (microword) which is selected once per instruction when the instruction is fetched. It is updated when the instruction fetch cycle completes, and is held in a register until the next instruction's opcode is fetched by the variable microprogram of the M65C02 core.

The fixed microprogram ROM of the M65C02 core has the following format which is defined from msb to lsb (shown top to bottom in the following table):

<a name="Fixed-Microprogram-ROM-Format"></a>
### Table 1: M65C02 Fixed Microprogram ROM Format
```verilog
Mode    .def 3 -- Instruction (Addressing) Mode
RMW     .def 1 -- Read-Modify-Write Instruction Type Field
ALU_OP  .def 4 -- ALU Operation
QSel    .def 2 -- ALU Q Operand Select
RSel    .def 1 -- ALU R Operand Select
AU_Mode .def 1 -- ALU Arithmetic Unit Mode (1 : Subtraction)
CSel    .def 1 -- ALU Arithmetic Unit Carry Input Select
WSel    .def 3 -- ALU Register Write Select
OSel    .def 3 -- ALU Register Output Select
CCSel   .def 5 -- ALU Condition Code Operation
Opcode  .def 8 -- Instruction Opcode
```

## Mode

The type of instruction cycle that the M65C02 core is performing is provided by the _**Mode**_ field. The M65C02 core indicates to external logic the type of cycle of the current instruction using this field. This field is intended to allow the M65C02 core's user to develop custom logic external to the M65C02 core that can modify the behavior of his 65C02 implementation based on the instruction mode that this field indicates.

### Table 2: M65C02 Core _Mode_ Field Encoding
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

The _**STP**_ mode indicates that the M65C02 core has fetched and is currently executing a stop instruction. The _**STP**_ mode indication could be used to start a watchdog timer which will reset the processor when it times out, or in a safety critical application, the _**STP**_ mode indication could be used to signal a critical error and to restart the system after recording the error.

#### _INV_

The _**INV**_ mode indicates that the M65C02 core has fetched and is currently executing an invalid instruction. For example, an _**INV**_ mode indication can be used to generate an Non-Maskable Interrupt (NMI) (or processor reset) so that the system can deal with the unexpected condition.

#### _BRK_

The _**BRK**_ mode indicates that the M65C02 core has fetched and is currently executing a BRK instruction.

#### _JMP_

The _**JMP**_ mode indicates that the M65C02 core is currently executing a jump operation of some kind. The _**JMP**_ mode is output whenever an instruction that affects program flow is being executed. This applies to all program flow control instructions such as Bcc, JMP, JSR, RTS, and RTI. But it also applies to the Rockwell BBRx/BBSx zp,rel instructions.

#### _STK_

The _**STK**_ mode indicates that the M65C02 core is executing a stack push, PHA/PHX/PHY/PHP, or a stack pull, PLA/PLX/PLY/PLP, instruction. Since they assert _**JMP**_ or _**BRK**_ instead, BRK/JSR/RTS/RTI instructions, which do perform stack operations, do not assert the _**STK**_ mode.

#### _INT_

The _**INT**_ mode indicates that the M65C02 core is executing an instruction that requires no external memory cycles. The _**INT**_ mode inidication is asserted by single byte instructions such as SEC (Set Carry Flag), INC A (Increment Accumulator), CLI (Clear Interrupt Mask), etc.

#### _MEM_

The _**MEM**_ mode indicates that the M65C02 core is executing an instruction that requires one or more external memory accesses. The _**MEM**_ mode is asserted by multi-byte instructions such as INC zp or CMP #imm which require direct or indirect access to an operand located in memory.

#### _WAI_

The _**WAI**_ mode indicates that the M65C02 core is executing the WAit for Interrupt instruction. The user can implement external logic to terminate this instruction in the event that an NMI or a maskable Interrupt ReQuest (IRQ) is not asserted within a define amount of time. This capability may be required in safety critical systems where waiting indefinitely would not desirable. _(Note that the M65C02 core implements the full behavior of the WAI instruction, and a change of state of IRQ when interrupts are not enabled will cause the WAI instruction to terminate and execute the next sequential instruction. Thus, a **WAI** mode indication can be used to start a timer that will terminate the instruction under conditions defined by the M65C02 core's user.)_

## RMW

The _**RMW**_ field indicates that the M65C02 core is executing an instruction that will perform a read-modify-write operation on a memory location. _**RMW**_ is asserted when instructions such a INC zp or RMBx zp are executed. Instructions which assert _**RMW**_ also assert the _**MEM**_ mode.

## ALU_Op

The _**ALU_Op**_ field controls the basic arithmetic and logic functional units of the M65C02 core ALU. The field is used to select the ALU functional unit the will perform the required arithmetic or logic operation. The M65C02 core's ALU includes several distinct functional units:

1. Logic Unit      - performs logic functions: AND/ORA/EOR
2. Arithmetic Unit - performs arithmetic functions: ADC/SBC, INC/INX/INY, DEC/DEX/DEY, and CMP/CPX/CPY
3. Shift Unit      - performs shift functions: ASL/LSR/ROL/ROR
4. Bit Unit        - performs bit function BIT/TRB/TSB

The four functional units listed above are the basic elements of a 65C02 ALU. _(The four Rockwell bit instructions are also supported, but since that support was added to the basic M65C02 ALU, the Rockwell bit instructions are supported by a dedicated functional unit controlled by other fields in the fixed microprogram ROM of the M65C02 core.)_

With respect to the arithmetic unit, _**ALU_Op**_ only controls the selection of which of the two subunits to use, i.e. binary mode arithmetic unit or the decimal mode arithmetic unit. The actual control of the arithmetic subunits in terms of the operation to be performed, addition/increment and subtraction/decrement, is essentially controlled by two other single bit fields of the fixed microprogram ROM: _**AU_Op**_, and _**CSel**_. _(These two fields will be discussed in more detail below.)_ The encoding of the _**ALU_Op**_ field is shown in the following table:

### Table 3: M65C02 Core _ALU_Op_ Field Encoding
```verilog
XFR .equ 0  -- ALU <= {OSel: 0, A, X, Y, P, S, M}
AND .equ 1  -- ALU <= A & M;       N <= ALU[7];            Z <= ~|ALU;
ORA .equ 2  -- ALU <= A | M;       N <= ALU[7];            Z <= ~|ALU;
EOR .equ 3  -- ALU <= A ^ M;       N <= ALU[7];            Z <= ~|ALU;
ADC .equ 4  -- ALU <= Q +  M + C;  N <= ALU[7]; V <= OVF;  Z <= ~|ALU;     C <= COut;
SBC .equ 5  -- ALU <= Q + ~M + C;  N <= ALU[7]; V <= OVF;  Z <= ~|ALU;     C <= COut;
INC .equ 6  -- ALU <= Q +  1 + 0;  N <= ALU[7];            Z <= ~|ALU;
DEC .equ 7  -- ALU <= Q + ~1 + 1;  N <= ALU[7];            Z <= ~|ALU;
ASL .equ 8  -- ALU <= R << 1;      N <= ALU[6];            Z <= ~|ALU;     C <= R[7]
LSR .equ 9  -- ALU <= R >> 1;      N <= 0;                 Z <= ~|ALU;     C <= R[0]
ROL .equ 10 -- ALU <= {R[6:0], C}; N <= ALU[7];            Z <= ~|ALU;     C <= R[7]
ROR .equ 11 -- ALU <= {C, R[7:1]}; N <= ALU[7];            Z <= ~|ALU;     C <= R[0]
BIT .equ 12 -- ALU <= (A &  M);    N <= M[7];   V <= M[6]; Z <= ~|(A & M);
TRB .equ 13 -- ALU <=  M & ~A;                             Z <= ~|(A & M);
TSB .equ 14 -- ALU <=  M |  A;                             Z <= ~|(A & M);
CMP .equ 15 -- ALU <=  Q + ~M + 1; N <= ALU[7];            Z <= ~|ALU;     C <= COut
```
The _**ALU_Op**_ table also describes the operation performed by the more commonly used 6502/65C02 instructions. There are special cases, like the BIT #imm instruction which only modifies the Z flag instead of the N, V, and Z flags as indicated in the _**ALU_Op**_ table above. Another field, the _**CCSel**_ field describe later on this page actually controls which flag registers are updated by each instruction. Similarly, the actual implementation of the ALU incorporates two separate units for performing addition: the binary arithmetic unit (AU), and the BCD mode arithmetic unit (DU). The binary unit is used for most arithmetic except in the case of the ADC and SBC instructions. In the case of these two instructions, the D flag in the Processor status word (P) determines whether the binary arithmetic unit or the BCD arithmetic unit will be used.

## QSel

The _**QSel**_ field controls the left operand multiplexer of the M65C02 core's ALU. The following table provides the encoding of this control field:

### Table 4: M65C02 Core _QSel_ Field Encoding
```verilog
QS_A .equ 0 -- Select A (default)
QS_M .equ 1 -- Select M
QS_X .equ 2 -- Select X
QS_Y .equ 3 -- Select Y
```
The _**QS_M**_ selection refers to the registered memory input, and _**QS_A**_, _**QS_X**_, and **QS_Y**_ refer to M65C02 Accumulator, Pre-Index Register, and the Post-Index Register, respectively.

## RSel

The _**RSel**_ field controls the right operand multiplexer of the M65C02 core's ALU, and selects either the registered memory input or the constant 0x01. For most instructions, the registered memory input is the desired input, and for that reason, the registered memory input value is selected using a value of 0 for _**RSel**_. The constant 0x01 is used for increment and decrement operations.

## AU_Mode

The _**AU_Mode**_ field determines the operation performed by the subunits of the arithmetic unit: 0 - addition; 1 - subtraction. Essentially, _**AU_Mode**_ directly controls the Exclusive-OR gate on the right operand input of the arithmetic unit. If _**AU_Mode**_ is a logic 1, then the right operand is complemented, and the arithmetic subunit, binary adder or BCD adder, performs a 1's complement subtraction of the right operand from the left operand. All 6502/65C02 processors perform arithmetic subtraction as a 1's complement operation. It is for this reason that the carry flag in the processor status word **P** must be set before an SBC instruction is performed. Setting the carry flag before a subtraction instruction essentially converts the 1's complement subtraction into a 2's complement subtraction. _(This feature of the 6502/65C02 ALU is what enables multi-precision addition and subtraction without resorting to two different addition and subtraction instructions. Other competing 8-bit processors, like the Intel i8080/i8051, Zilog Z80, and Motorola MC6800, have an ADD (SUB) instruction that ignores the value of the carry flag and is used for single precision addition (subtraction), and an ADC (SBC/SBB) instruction includes the carry flag in the addition (subtraction) operation and thereby propagates the carry across byte boundaries for multi-precision arithmetic. The 6502/65C02 only has general purpose add/subtract instructions, but the 6502/65C02 provides its add/subtract instructions with more addressing modes. The restriction is that the 6502/65C02 requires that the carry flag be set/cleared before any add/subtract operations take place. Thus, the 6502/65C02 trades less addressing modes and multiple specialized add/subtract instructions for more addressing modes and general purpose add/subtract instructions.)_

## CSel

The _**CSel**_ field controls the carry input signal into the arithmetic subunits of the M65C02 core's ALU. _**CSel**_ is used for INC/INX/INY and DEC/DEX/DEY instructions. For these instructions, _**CSel**_ is asserted, ant this forces the carry input of the binary arithmetic unit to be equal to the _**AU_Mode**_ signal. When _**CSel**_ is a logic 1 and _**AU_Mode**_ is a logic 1, the binary arithmetic unit performs a decrement by one because _**R_Sel**_ will be selecting the 0x01 constant as the right operand and _**AU_Mode**_ is forcing a 1's complement, or driving a 0xFE (-2) into right operand port of the binary arithmetic subunit. _(In this case, the carry input is forced by **CSel** to the value of **AU_Mode**, 1, which converts the -2 (0xFE) right operand into a -1 right operand.)_ When _**CSel**_ is a logic 1 and _**AU_Mode**_ is a logic 0, the binary arithmetic subunit performs an increment by one because _**R_Sel**_ is selecting the 0x01 constant as the right operand and it is not complemented by _**AU_Mode**_. _(In this case, the carry input is forced by **CSel** to the value of **AU_Mode**, 0, which does not affect the constant 0x01 driven onto the right operand by **RSel**.)_

## WSel

The _**WSel**_ field, along with a variable microprogram field, controls which of the ALU registers is written during the execution cycle. The following table defines the encoding of the _**WSel**_ field:

### Table 5: M65C02 Core _WSel_ Field Encoding
```verilog
WS_A .equ 1 -- Write Accumulator (Binary)
WS_X .equ 2 -- Write X (Pre-Index Register)
WS_Y .equ 3 -- Write Y (Post-Index Register)
WS_S .equ 5 -- Write S (Stack Pointer)
WS_P .equ 6 -- Write P (Processor Status Word)
```
If the _**WSel**_ field is set to 0 or 7, then this is an indication that the write operation will be targeting memory. That is, the instruction is either a _**RMW**_ instruction, or it is a write-only instruction such as STA (zp) or STZ abs.

## OSel

The _**OSel**_ field controls the output multiplexer of the M65C02 core's ALU. It selects what internal ALU register, A, X, Y, or P, to drive onto the ALU's output bus. The following table defines the encoding of the _**OSel**_ field:

### Table 6: M65C02 Core _OSel_ Field Encoding
```verilog
OS_A .equ 1 -- Output Accumulator
OS_X .equ 2 -- Output X
OS_Y .equ 3 -- Output Y
OS_Z .equ 4 -- Output Zero (0)
OS_S .equ 5 -- Output S (Stack Pointer)
OS_P .equ 6 -- Output P (Processor Status Word)
OS_M .equ 7 -- Output M (Transfer)
```
Note that the encodings of **Table 6** and **Table 5** are compatible. Using a common encoding scheme for input and output control fields is a common theme/feature of the M65C02 core's microprogramming architecture.

## CCSel

The _**CCSel**_ has several control functions. First, it serves to select the condition code used for conditional (and unconditional) branches and for the Rockwell bit test and branch instructions (BBRx/BBSx). Second, it controls the writes of the bits in P which may set or cleared by specific instructions in the 6502/65C02 instruction set: SEC, CLC, SEI, CLI, SED, CLD, and CLV. Third, _**CCSel**_ controls the updating of the flags, **N**, **V**, **Z**, and **C**, during instruction execution. Fourth, _**CCSel**_ field controls when **P** is written when writes are not otherwise enabled using the _**WSel**_ field.

Finally, the _**CCSel**_ field controls the operation of the Rockwell functional unit. When the Rockwell instructions were added to the M65C02 core, the required functionality did not map into the existing M65C02 ALU functional units. Thus, a separate functional unit was added to the existing M65C02 core ALU, and its control was provided by previously unused codes of the _**CCSel**_ field. As can be seen in **Table 7**, even after adding the Rockwell instructions, there remain unused codes in the _**CCSel**_ field.

The following table defines the encoding of the _**CCSel**_ field:

### Table 7: M65C02 _CCSel_ Field Encoding
```verilog
SMBx .equ 4  -- Rockwell SMBx
RMBx .equ 5  -- Rockwell RMBx
BBSx .equ 6  -- Rockwell BBSx
BBRx .equ 7  -- Rockwell BBRx
--
CC   .equ 8  -- CC_Out = ~C;
CS   .equ 9  -- CC_Out =  C;
NE   .equ 10 -- CC_Out = ~Z;
EQ   .equ 11 -- CC_Out =  Z;
VC   .equ 12 -- CC_Out = ~V;
VS   .equ 13 -- CC_Out =  V;
PL   .equ 14 -- CC_OUT = ~N;
MI   .equ 15 -- CC_Out =  N;
CLC  .equ 16 -- C <= 0;
SEC  .equ 17 -- C <= 1;
CLI  .equ 18 -- I <= 0;
SEI  .equ 19 -- I <= 1;
CLD  .equ 20 -- D <= 0;
SED  .equ 21 -- D <= 1;
CLV  .equ 22 -- V <= 0;
BRK  .equ 23 -- B <= 1;
Z    .equ 24 --              Z <= ~|(A & M);
NZ   .equ 25 -- N <= ALU[7]; Z <= ~|ALU;
NZC  .equ 26 -- N <= ALU[7]; Z <= ~|ALU;                C <= COut
NVZ  .equ 27 -- N <= M[7];   Z <= ~|(A & M); V <= M[6];
NVZC .equ 28 -- N <= ALU[7]; Z <= ~|ALU;     V <= OVF;  C <= COut;
--     .equ 29 -- Reserved
--     .equ 30 -- Reserved
PSW  .equ 31 -- P <= M;
```
As can be seen by examining **Table 7** above, the _**CCSel**_ is organized into logical groups of eight values. In some of these groups, all of the possible values are used, and in other groups they are not. 

The use of the values 4 through 7 to encode the control of the Rockwell functional unit, which will be discussed in more detail in a later section, is a demonstration of the power of microprogramming as used to implement the M65C02 core. Without substantial changes to the source files, the _**ALU_Op**_ field could not be easily expanded to support the additional instructions represented by the Rockwell instructions. Overloading the _**CCSel**_ field was easy, and because it also controls the **CC_Out** signal that controls the branch instructions, it isn't too unrelated to the function being added.

## Opcode

The _**Opcode**_ field was unused until the Rockwell instructions were added to the instruction repertoire of the M65C02 core. Before the Rockwell instructions, the _**Opcode**_ field was used to encode the instruction opcode simply to round out the fixed microprogram ROM size to 32 bits. With the addition of the Rockwell instructions, the _**Opcode**_ field is used to encode the bit masks required by these instructions. Since the normal BIT/TRB/TSB instructions use the accumulator as the bit mask source, another bit mask source was required in order to support the Rockwell instructions. Since the _**Opcode**_ field was defined as 8 bits in width, this field to directly provide an unencoded bit mask to the Rockwell functional unit. The unencoded bit mask approach uses more bits, but it saves several logic levels since the required bit mask is directly encoded in the fixed microprogram ROM. _(Most bock RAMs in RAM-based FPGAs support a variety of width and depth configurations up to the maximum size of the RAM block, which are generally specified in terms of bits. For the target devices used during the development of the M65C02 core, the width and depth configuration of the RAMs is 512 x 36. Since 36 bits of width is a bit unusual except as 32 data bits plus 4 parity bits, the M65C02 targets a size of 512 x 32 for both microprogram memories, but the most significant address line of the fixed microprogram ROM and the "parity" bits are tied off by the synthesis tools.)_ 

## Fixed Microprogram ROM Detail

### Fixed Microprogram ROM Structure

The fixed microprogram is structured as an instruction decoder for blocks of 16 opcodes. There is an entry for all 256 opcodes. Ununsed opcodes are decoded as NOP instructions. All unused/unimplemented opcodes are treated as single cycle operations by the M65C02 core. _(It is possible to emulate variable cycle length NOPs, but those effects would have to be implemented by changes in the variable microprogram.)

### Example Fixed Microprogram ROM Segment

The following code block is taken from the source file of the fixed microprogram ROM. It represents the microwords of the fixed microprogram ROM for the first sixteen (16) M65C02 instruction opcodes.

````
    BRK 0,XFR,QS_A,0,0,0,WS_P,    ,BRK ,0x00 -- 00: BRK #imm
    MEM 0,ORA,QS_A,0,0,0,WS_A,    ,NZ  ,0x01 -- 01: ORA (dp,X)
    INV 0,XFR,QS_A,0,0,0,    ,    ,    ,0x02 -- 02: NOP
    INV 0,XFR,QS_A,0,0,0,    ,    ,    ,0x03 -- 03: NOP
    MEM 1,TSB,QS_A,0,0,0,WS_P,    ,Z   ,0x04 -- 04: TSB dp
    MEM 0,ORA,QS_A,0,0,0,WS_A,    ,NZ  ,0x05 -- 05: ORA dp
    MEM 1,ASL,QS_M,0,0,0,WS_P,    ,NZC ,0x06 -- 06: ASL dp
    MEM 1,XFR,QS_M,0,0,0,    ,    ,RMBx,0xFE -- 07: RMB0 dp
    STK 0,XFR,QS_A,0,0,0,    ,OS_P,    ,0x08 -- 08: PHP
    MEM 0,ORA,QS_A,0,0,0,WS_A,    ,NZ  ,0x09 -- 09: ORA #imm
    INT 0,ASL,QS_A,0,0,0,WS_A,    ,NZC ,0x0A -- 0A: ASL A
    INV 0,XFR,QS_A,0,0,0,    ,    ,    ,0x0B -- 0B: NOP
    MEM 1,TSB,QS_A,0,0,0,WS_P,    ,Z   ,0x0C -- 0C: TSB abs
    MEM 0,ORA,QS_A,0,0,0,WS_A,    ,NZ  ,0x0D -- 0D: ORA abs
    MEM 1,ASL,QS_M,0,0,0,WS_P,    ,NZC ,0x0E -- OE: ASL abs
    JMP 0,XFR,QS_M,0,0,0,    ,    ,BBRx,0x01 -- 0F: BBR0 dp,rel
````
It is not necessary to align the commas separating the various fields to project the alignment and structure of each microword in accordance with the definition provided at the top of this page. However, aligning the field separators makes the source for the fixed microprogram easier to read. Also note that a comment is placed at the end of each source line that shows what instruction and addressing mode the microword supports.

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)
