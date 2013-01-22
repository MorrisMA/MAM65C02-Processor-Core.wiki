[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Fixed-Microprogram-ROM)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Core-Architecture)

## Introduction

The M65C02 core microprogram consists of two microprograms: (1) the fixed microprogram, and (2) the variable microprogram. As indicated in the previous section, the fixed microprogram is half of the the instruction decoder for the M65C02. The other half of the instruction decoder is part of the variable microprogram which is the subject of this section.

The M65C02 core, including its microprogram, is designed to operate in a pipelined manner. This means that M65C02 core operates with overlap between the fetch and execute cycles of an instruction. Further, the microprogram ROMs are expected to be implemented using synchronous read-only block RAM resources such as those found in RAM-based FPGAs. _(The block RAMs of Xilinx FPGAs exhibit a one clock cycle delay between the address and the data at that address. In other words, the M65C02 core is designed to operated with a pipeline delay of 1 in its microprogram data path. Any reimplementation/porting of the M65C02 core must account for this expected behavior.)_

Because there exist natural pipelines in instruction execution, the external memory read data path, and the microprogram read data path, the M65C02 core must perform some functions with look-ahead in order to maintain an execution pipeline depth of 1. One way that the M65C02 core achieves this goal is by looking up the fixed microprogram word, the first word of the variable microprogram, and loading the Instruction Register (IR) simultaneously when the data on the input data bus is the instruction opcode. _(In the current implementation of the M65C02 core, the IR does not actually participate in any way with the operation of the core. It can safely be removed to save FFs. It is included in the current release of the M65C02 core for debug purposes.)_ Another way that is used to avoid additional delays is to compute addresses using data being read from memory before it is captured into any holding registers. _(The M65C02 core takes care to ensure that there are no combinatorial logic loops in any of these data paths.)_

With the preceding comments in mind, the variable microprogram ROM and the MPC together form the execution unit of the M65C02 core. Although the source code for the variable microprogram reads as if the control fields are active in the current cycle, there is a clock cycle delay before they are applied to the "random" logic elements of the M65C02 core. The implementation of the MPC ensures that the MPC does not begin execution of the variable microprogram until the data from the first variable microprogram ROM has been allowed to be looked up and become valid at the ROM's output data register. Simultaneously, the address of the next variable microprogram location is applied to the ROM. In this manner, the microprogram and the logic of the M65C02 core are synchronized, and from this point forward, the microprogram and the core logic maintain a pipeline depth of 1.

## Variable Microprogram ROM Format

As discussed in a prior section, the variable microprogram ROM is formatted in the manner dictated by the SMRTool. The first field is expected to represent the control field for the MPC, and the second field is expected to be the branch address field. The following table defines the format of the variable microprogram ROM:

#### Table 1: M65C02 Core Variable Microprogram ROM Format

```verilog
Inst       .def 4 -- Instruction
BA         .def 9 -- Branch Address
ZP         .def 1 -- Force mod 256 Address Calculation
MemTyp     .def 2 -- Memory Access Type Control Field
NA_Cntl    .def 4 -- Next Address Control Field
PC_Cntl    .def 2 -- Program Counter Control Field
IO_Cntl    .def 2 -- I/O Cycle Control Field
DIO_Cntl   .def 2 -- Data Input/Output Demux/Mux Control Field
Stk_Cntl   .def 2 -- ALU Stack Pointer Control Field
RegWE_Cntl .def 3 -- Register Write Enable (A, X, Y, S, P)
PSW_Cntl   .def 1 -- Asserted to Clear D and Set I in PSW
```
An examination of the source file will show that format of the variable microprogram has changed twice during the development of the M65C02 core. The final form was the result of the inclusion of a microcycle length controller into the MPC, and to bring the M65C02 core into closer compliance with the behavior of existing 6502/65C02 processors. The microcycle length controller allows the variable microprogram to specify the memory type of the next memory cycle, which allows external logic to control the length of the microcycle.

The first few releases of the M65C02 core made the assumption that zero page address wrapping would not really be used. There is a performance penalty if a 16-bit computation is performed modulo 256, so the initial implementation of the M65C02 core assumed that crossing the page 0 boundary would be acceptable. That assumption proved incorrect, and was corrected shortly after the first release of the core. _(The correct implementation of that addressing mode behavior is the feature that enables the use of the M65C02 core in the Acorn (BBC Micro) 6502 Second Processor [demonstration](http://web.inter.nl.net/users/J.Kortink/home/hardware/terasic_de0nano/index.htm) referred to in the introduction.)_

### _Inst_

The _**Inst**_ field controls the MPC. A more complete description of the MPC is provided in a later section. Here only the MPC instruction codes are provided:

#### Table 2: M65C02 Core MPC _Inst_ Field Encoding
```verilog
RTS  .asm 0  -- Return from Subroutine
BSR  .asm 1  -- Branch to subroutine
FTCH .asm 2  -- Fetch next instruction
BMW  .asm 3  -- Branch multi-way
BRV0 .asm 4  -- Branch via 0
BRV1 .asm 5  -- Branch via 1
BRV2 .asm 6  -- Branch via 2
BRV3 .asm 7  -- Branch via 3
BTH0 .asm 8  -- Branch if T0 is high
BTH1 .asm 9  -- Branch if T1 is high
BTH2 .asm 10 -- Branch if T2 is high
BTH3 .asm 11 -- Branch if T3 is high
BTL0 .asm 12 -- Branch if T0 is low
BTL1 .asm 13 -- Branch if T1 is low
BTL2 .asm 14 -- Branch if T2 is low
BTL3 .asm 15 -- Branch if T3 is low
```
As alluded to earlier, the variable microprogram does not use all of the features of the M65C02 MPC. The RTS and BSR functions are not used although a single level micro-subroutine return address stack is retained for future use. Furthermore, none of the eight conditional branch instructions, BTH0...BTL3, are used. The M65C02 MPC includes some "test pins", T0...T3, that these eight instructions can test individually for a logic 1 (BTHx) or for a logic 0 (BTLx).

That means that the M65C02 variable microprogram makes use of the FTCH (Fetch or sequential execution of the next microprogram word), BMW (Branch Multi-Way), and BRV0-BRV3. The usage of these six MPC instructions will be described in greater detail in later sections. For the purpose of this section it is sufficient to say that BMW and BRV3 is used to terminate instructions that may be interrupted, BRV2 is used to capture the interrupt vector into a 16-bit holding register and to unconditionally branch within the variable microprogram ROM, and BRV1 is used to terminate instructions which can not be interrupted, BRV0 is used for an unconditional branch within the variable microprogram ROM, and FTCH is used (instead of simply using BRV0) to execute the next sequential microword.

### _BA_

The _**BA**_ field is used to store the microprogram address used by the BRV0...BRV3 and BMW instructions. The BRV3 MCP instruction conditionally modifies the microprogram address supplied in the _**BA**_ field to branch to the interrupt handling microroutine. BMW selects one of several options and jams those options into the microprogram address supplied by _**BA**_ field. The other instructions route the _**BA**_ into the MPC as-is. It is this input, the output of the _**BA**_ multiplexer, that the MPC uses to change its microprogram counter.

### _ZP_

The _**ZP**_ field controls the modulo 256 component of the M65C02 core's address generator. Addressing modes which perform indirection using Page 0 pointers must performed look-ups and/or indexing of the pointer such that both halves of the pointer are located in Page 0. Crossing into Page 1 using linear address calculations is prevented when this field is set to 1.

### _MemTyp_

The _**MemTyp**_ field defines the type of memory that the M65C02 core expects to be addressed. The encoding of this field matches the encoding used by the microcycle length controller in the MPC although the two are not required to be encoded in the same manner. The overall purpose of this variable microprogram field is to allow the variable microprogram to "inform" logic external to the core about the type of memory that the core is expecting to access. One use for this field is to inform external logic of the memory type so that it can redirect the memory access to internal single cycle LUT-based memory for Page 0 (fast data memory), internal single cycle LUT-based memory for Page 1 (stack), internal 2 cycle block RAM-based memory for Page 1 and some number amount of data and program memory, and external 4 (or more) cycle memory for the remaining data and program memory.

### _NA_Cntl_

The _**NA_Cntl**_ field defines the next address presented on the external address bus of the M65C02 core. The next address can come from either the Memory Address Register (MAR) or the PC. The following table shows the codes used for the _**NA_Cntl**_ field:

#### Table 3: M65C02 Core _NA_Cntl_ Field Encoding
```verilog
PC   .equ 0  -- NA <= PC (default)
Inc  .equ 1  -- NA <= PC  + 1
MAR  .equ 2  -- NA <= MAR + 0
Nxt  .equ 3  -- NA <= MAR + 1
Stk  .equ 4  -- NA <= SP  + 0
DPN  .equ 5  -- NA <= {  0, OP1} + 0
DPX  .equ 6  -- NA <= {  0, OP1} + {0, X}
DPY  .equ 7  -- NA <= {  0, OP1} + {0, Y}
LDA  .equ 8  -- NA <= {OP2, OP1} + 0
LDAX .equ 14 -- NA <= {OP2, OP1} + {0, X}
LDAY .equ 15 -- NA <= {OP2, OP1} + {0, Y}
```
The thing to note here is that there are no combinatorial logic loops. The combinatorial next address output, **NA**, is calculated from registered values: **PC**, **MAR**, **SP**, **OP1**, **OP2**, **X**, and **Y**. **NA** is written into **MAR** on every clock cycle. The _**Nxt**_ operation in the table is used to fetch the next component of a 16-bit value from memory. In other words, _**Nxt**_ fetches the high byte of pointers stored in memory.

### _PC_Cntl_

The _**PC_Cntl**_ field controls the M65C02 core's PC. The _**PC_Cntl**_ field is used in conjunction with the _**NA_Cntl**_ field to perform address computations in parallel. _(The M65C02 core trades extra address generation hardware for a reduction in the number of clock cycles required by many instructions. As a result of the separate address generator, an M65C02 core, operating at whatever speed the attached memory allows, will exhibit a 40% speed increase over a cycle accurate 6502/65C02 core operating with the same memory.)_ The following table show the codes used for the _**PC_Cntl**_ field:

#### Table 4: M65C02 Core _PC_Cntl_ Field Encoding
```verilog
Pls .equ 1 -- PC <= PC + 1
Jmp .equ 2 -- PC <= (JMP ? {DI, OP1} : (JSR ? {OP2, OP1} : ((RTS | RTI) ? {DI, OP1} + 1)))
Rel .equ 3 -- PC <= PC + (CC ? {{8{DI[7]}}, DI} : 1)
```
Note that an increment can be performed on the **PC** independent of the operations used to generate _**NA**_. Also note that for the _**Rel**_ operation, the **CC** (Condition Code) is used to select either a sign extended version of the relative offset parameter of branch instructions, or the constant 1. _(This is an example of the look-ahead mentioned above that is used to avoid pipeline delays. The relative offset data value from program memory is routed directly to the **PC**'s adder instead of being registered in the OP1 holding register. In this manner, the address of the next instruction is loaded into the **PC** and presented on the **NA** output address bus on the next clock cycle, which eliminates one clock cycle from the branch instructions and makes them fixed length instructions.)_ 

The computation of the value to load into **PC** for the _**Jmp**_ operation is produced, not as shown above as a nested if-then-else trigraphs, in combination with the next field _**Stk_Cntl**_. This approach eliminates the performance penalties associated with nested if-then-else constructs, and is another example of the power of microprogramming to balance performance with ease of implementation.

### _IO_Cntl_

The _**IO_Cntl**_ field defines the memory operation that is required. The following table shows the codes used for the _**IO_Cntl_ field:

#### Table 5: M65C02 Core _IO_Cntl_ Field Encoding
```verilog
WR .equ 1 -- Bus Operand Write
RD .equ 2 -- Bus Operand Read
IF .equ 3 -- Bus Instruction Fetch
```

### _DIO_Cntl_

The _**DIO_Cntl**_ field defines the input data and output data operations. The M65C02 core has separate input and output data paths. The _**DIO_Cntl**_ field controls the destination of the input data, and simultaneously selects the source of the output data. The following two tables separately define the codes used for the _**DIO_Cntl**_ field:

#### Table 6: M65C02 Core _DIO_Cntl_ (Input) Field Encoding
```verilog
OP2 .equ 1 -- OP2 <= DI (Enables Second Operand Register)
OP1 .equ 2 -- OP1 <= DI (Enables First Operand Register)
IR  .equ 3 -- IR  <= DI (Enables the IR and the Fixed Microprogram ROM)
```
#### Table 7: M65C02 Core _DIO_Cntl_ (Output) Field Encoding
```verilog
ALU .equ 0 -- DO <= ALU Output (default)
PCH .equ 1 -- DO <= PCH
PCL .equ 2 -- DO <= PCL
PSW .equ 3 -- DO <= PSW (P)
```

### _Stk_Cntl_

The _**Stk_Cntl**_ field controls the operation of the stack pointer logic. As in other parts of the M65C02 core, additional logic is included as part of the stack point logic to reduce the number of clock cycles required to perform stack push and pull operations. The following table shows the control codes used by the _**Stk_Cntl**_ field:

#### Table 8: M65C02 Core _Stk_Cntl_ Field Encoding
```verilog
Psh .equ 2 -- S <= S - 1
Pop .equ 3 -- S <= S + 1
```
