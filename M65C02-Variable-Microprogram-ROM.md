[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Fixed-Microprogram-ROM)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Core-Architecture)

## Introduction

The M65C02 core microprogram consists of two microprograms: (1) the fixed microprogram, and (2) the variable microprogram. As indicated in the previous section, the fixed microprogram is half of the the instruction decoder for the M65C02. The other half of the instruction decoder is part of the variable microprogram which is the subject of this section.

The M65C02 core, including its microprogram, is designed to operate in a pipelined manner. This means that M65C02 core operates with overlap between the fetch and execute cycles of an instruction. Further, the microprogram ROMs are expected to be implemented using synchronous read-only block RAM resources such as those found in RAM-based FPGAs. _(The block RAMs of Xilinx FPGAs exhibit a one clock cycle delay between the address and the data at that address. In other words, the M65C02 core is designed to operated with a pipeline delay of 1 in its microprogram data path. Any reimplementation/porting of the M65C02 core must account for this expected behavior.)_

Because there exist natural pipelines in instruction execution, the external memory read data path, and the microprogram read data path, the M65C02 core must perform some functions with look-ahead in order to maintain an execution pipeline depth of 1. One way that the M65C02 core achieves this goal is by looking up the fixed microprogram word, the first word of the variable microprogram, and loading the Instruction Register (IR) simultaneously when the data on the input data bus is the instruction opcode. _(In the current implementation of the M65C02 core, the IR does not actually participate in any way with the operation of the core. It can safely be removed to save FFs. It is included in the current release of the M65C02 core for debug purposes.)_ Another way that is used to avoid additional delays is to compute addresses using data being read from memory before it is captured into any holding registers. _(The M65C02 core takes care to ensure that there are no combinatorial logic loops in any of these data paths.)_

With the preceding comments in mind, the variable microprogram ROM and the MPC together form the execution unit of the M65C02 core. Although the source code for the variable microprogram reads as if the control fields are active in the current cycle, there is a clock cycle delay before they are applied to the "random" logic elements of the M65C02 core. The implementation of the MPC ensures that the MPC does not begin execution of the variable microprogram until the data from the first variable microprogram ROM has been allowed to be looked up and become valid at the ROM's output data register. Simultaneously, the address of the next variable microprogram location is applied to the ROM. In this manner, the microprogram and the logic of the M65C02 core are synchronized, and from this point forward, the microprogram and the core logic maintain a pipeline depth of 1.

### M65C02 Core Execution Unit State Diagram

This page provides an in depth description of the variable microprogram ROM of the M65C02 core. It's **Introduction** above sets the stage for detailed review of the format of the variable microprogram, and that is followed by a fairly detailed review of the variable microprogram source itself. The format review is intended to provide the background necessary to "read" the variable microprogram source. The detailed review of the variable microprogram source is intended to provide the background necessary to understand the design and implementation of the M65C02 Core's variable microprogram.

With these two objectives, the contents of the following two sub-sections were written and included in this page. However, I realized after reading and re-reading this page, that the overarching objective of informing the reader of how the M65C02 Core executes instructions is not clear even after all of the work put into describing in detail the design decisions and implementation details that are represented by the both of the M65C02 core's microprograms. Missing from the discussions is a state diagram of the M65C02 core.

Below is an example state diagram for a Finite State Machine (FSM). _(The diagram actually represents the state machine of the [Microprogrammed RTFIFO](https://github.com/MorrisMA/RTFIFO) project.)_
#### Figure 1. FSM Bubble Diagram.
![M65C02 Core Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/FSM-BubbleDiagram.JPG)

The state diagram shown in **Figure 1** above is an accurate representation of the microprogrammed state machine used to implement the Rx/Tx FIFO, [RTFIFO](https://github.com/MorrisMA/RTFIFO), used for a UART. As can been seen from the diagram, it is becoming rather tedious. The dashed RED transitions shown in the diagram represent conditional branches from one of the three microroutines for reading the FIFO, writing an non-empty FIFO, and writing an empty FIFO. The dotted BLUE transitions represent transitions from unused states, which is always a good practice.

The M65C02 core implements a large number of instructions. There are 212 (out of 256) opcodes that represent instructions and their addressing modes. The M65C02 core actually implements all 256 opcodes. The 44 unused opcodes in a 65C02 are implemented as single cycle NOPs by the current implementation of the variable and fixed microprograms of the M65C02 core. _(It is easy to emulate variable length unused opcodes
like the WDC W65C02S, but the M65C02 core does not do that now. To implement this type of behavior would only require changes to the variable microprogram; no changes should be required to the fixed microprogram ROM, and definitely no changes would be required to the RTL of the M65C02 core.)_

Unfortunately, the M65C02 core does not have a single state to represent an execute/fetch state. The ability of the microprogram to perform conditional branches to one or more states whenever an instruction completes is taken advantage of to fullest extent possible in the M65C02 core. What this means is that there are as many microroutine terminal states as necessary to eliminate dead cycles between instructions. This implementation decision, therefore, means that all single cycle instructions, individually, would show up on a bubble diagram like states F, H, and M in **Figure 1** above, and they would branch to any of the other 211 instructions.

Because of the "built-in" instruction decoder in the upper half of the variable microprogram ROM, a bubble diagram of the execution state machine for the M65C02 core would have to have 256 states as the first level. The next state of these 256 states would depend on the addressing mode of the instruction:

1. All single cycle, implied addressing instructions (except STP) would show 256 output transitions based on the instruction which follows. The STP instruction would simply transition to itself with only reset providing an escape.

2. All multi-cycle, implied addressing instructions (except RTS, RTI, and WAI) would branch to one of two states, _Nxt_ or _Int_, depending on whether they were interruptable or not; uninterruptable multi-cycle, implied addressing instructions branch to state (label) _Nxt_. The WAI instruction (whose microprogram implementation is described in greater detail below) transitions to a state sequence that resolves the external interrupt events.

3. RTS transitions to a dedicated state sequence which terminates in state _Nxt_. RTI transitions to a dedicated state sequence which restarts instruction execution once **P** and the return address are properly pulled from the stack.

4. Branches and instructions with immediate operands (except BRK) would also branch to state _Nxt_ while the relative offset or immediate operand is read from memory. The eight branch instructions are implemented as uninterruptable instructions. _(This means that self-referencing loops are not allowed when interrupts are used.)_

5. Dual operand instructions like _JSR abs_ and _JMP abs_, _JMP (abs)_, and _JMP (abs,X)_ are processed by dedicated instruction sequences. These three instructions are also implemented as uninterruptable instructions. _(This means that self-referencing loops are not allowed when interrupts are used. For the JSR instruction, a self-referencing loop would blow out the small 6502/65C02 stack, and is a major programming error; this also holds for JMP (abs) and JMP (abs,X).)_

6. All Read-only and Write-Only complex address mode instructions use specific, dedicated address mode state sequences which terminate through state _Nxt_ when an interrupt is not asserted, or through state _Int_ when an interrupt is asserted.

7. All Read-Modify-Write complex address mode instructions use specific, dedicated address mode state sequences which terminate through state _RMW_ when an interrupt is not asserted, or through state _RMW+1_ when an interrupt is asserted.

Drawing the state diagram which represents the M65C02 core's execution engine is not easy, and it's complexity will not convey the structure of the state machine it is intended to represent. The key to understanding the execution unit of the M65C02 core is provided by the discussion in this sub-section, and the detail provided below regarding the format and implementation of the variable microprogram.

Finally, the final key to understanding the M65C02 core execution unit is to understand the relationship of the six (of 16) microprogram instructions used in the variable microprogram of the M65C02 core. These six instructions are: (2) _FTCH_, (3) _BMW_, (4) _BRV0_, (5) _BRV1_, (6) _BRV2_, and (7) _BRV3_. _(The instruction set of the M65C02 MPC is provided below.)_ A short description of the MPC instruction set is provided below. However, since understanding the operation of the M65C02 core's variable microprogram is so important, this subsection provides the following more detailed description of the six microprogram control instructions/codes used in the implementation of the M65C02 core.

#### _FTCH_

A microprogram is generally addressed by some kind of microprogram program counter. The _FTCH_ instruction simply advances the MPC's program counter. Within a state sequence, the MPC's program is either loaded by a branch instruction, or it is incremented. _FTCH_ is used simply to increment the MPC's program counter.

#### _BMW_

The _BMW_, Branch Multi-Way, instruction is used (in the M65C02 core) to select between two or four microprogram words. It uses the upper bits of the variable microprogram branch address field and jams in one or two select bits into a dedicated input port of the M65C02 MPC. It is used primarily with interruptable, complex addressing mode instructions. It selects the next microprogram state from a table pointed to by the upper bits of the branch address field of the variable microprogram. In the context of the M65C02 variable microprogram, _BMW_ selects either a microword with a _BRV1_ MPC instruction if interrupts are not pending, or a microword with a _BRV2_ MPC instruction if interrupts are pending. _(The contents of the microprogram "jump" tables must be arranged such that the select bits multiplexed by BMW transfer control to the correct microword, or state. Furthermore, the number of multi-way branch bits supported by the M65C02 core was increased from 1 to 2 bits when the W65C02S WAI instruction was added to its instruction repertoire.)_

#### _BRV0...BRV3_

The M65C02 MPC has two output pins, Via[1:0], which provide an encoded value, 0..3, that indicates which of the four _BRVx_ instructions is being applied to the MPC's instruction input port. The M65C02 core uses the value on the two-bit VIA output to control a structure known as the Branch Address multiplexer. The multiplexer provides external logic to control the value that it placed on the branch address input of the M65C02 MPC.

The literature describing Fairchild F9408 MPC, on which the M65C02 MPC is based, describes the four _BRVx_ instructions as unconditional branches. This does not convey Fairchild's nor the M65C02 core's concept for their use. Rather, that statement is intended to convey that these instructions load the MPC's program counter unconditionally with whatever value is present on the branch address inputs of the MPC. _(This operation is in contrast to the eight unused conditional branch MPC instructions. Those instructions use logic internal to the MPC to either load the microprogram program counter from the branch address inputs or to simply increment to the next sequential microprogram location.)_

The M65C02 core uses the four unconditional branch MPC instructions with an external multiplexer so that they can perform unconditional branches (_BRV0_), or conditional branches based on the _INT_ signal (_BRV1/BRV3_), or capture the interrupt/trap vector address (_BRV2_). Refer to the source file: [M65C02 core](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_Core.v).

##### _BRV0_

The _BRV0_ MPC instruction performs an unconditional branch to the address supplied in the variable microprogram branch address field. It is strictly an unconditional jump instruction in the M65C02 core's variable microprogram.

##### _BRV1_

The _BRV1_ instruction also performs an unconditional branch. However, the _BRV1_ instruction ignores the branch address field of the microword, and jams the branch address field of the MPC with an address in the upper half of the variable microprogram ROM that is the instruction opcode with the nibbles reversed. Whenever a _BRV1_ instruction is found in the variable microprogram, an instruction fetch/execute cycle is being performed. _(The nibbles of the M65C02 opcode are reversed in order to make the creation of the microprogram easier. With the nibbles reversed, the instruction set becomes organized according to addressing mode. This approach simplifies the development and debugging of the microprogram. (This comment also applies to the fixed microprogram, and to the implementation of the **BRV3** MPC instruction.)_

##### _BRV2_

The _BRV2_ instruction also performs an unconditional branch. Its use differs from that of _BRV0_ in that it saves a vector into the {OP2, OP1} register pair. It is used to finish the current instruction and begin the M65C02 core's interrupt handling microroutine.

##### _BRV3_

The _BRV3_ instruction performs an conditional branch for the M65C02 core using an external multiplexer. The _BRV3_ instruction ignores the branch address field of the microword, and jams one of two addresses into the the branch address field of the MPC. If an interrupt is asserted, _BRV3_ jams in the microprogram address of the M65C02 core's interrupt handling microroutine. If an interrupt is not asserted, _BRV3_ jams the MPC branch address input with an address in the upper half of the variable microprogram ROM that is the instruction opcode with the nibbles reversed.  _(In other words, a BRV3 instruction functions like a BRV1 instruction when an interrupt is not asserted.)_ The _BRV3_ instruction is used primarily for interruptable single cycle, implied addressing mode instructions. Therefore, _BRV3_ is only found in the upper half of the variable microprogram ROM. _(If a single cycle, implied addressing instruction is not interruptable, a BRV1 instruction is used instead of the BRV3 instruction.)_

## Variable Microprogram ROM Format

As discussed in a prior section, the variable microprogram ROM is formatted in the manner dictated by the SMRTool. The first field is expected to represent the control field for the MPC, and the second field is expected to be the branch address field. The following table defines the format of the variable microprogram ROM:

<a name="Variable-Microprogram-ROM-Format"></a>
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

That means that the M65C02 variable microprogram makes use of the FTCH (Fetch or sequential execution of the next microprogram word), BMW (Branch Multi-Way), and BRV0-BRV3. The usage of these six MPC instructions will be described in greater detail in later sections. For the purpose of this section it is sufficient to say that BMW and BRV3 are used to terminate instructions that may be interrupted, BRV2 is used to capture the interrupt vector into a 16-bit holding register and to unconditionally branch within the variable microprogram ROM, and BRV1 is used to terminate instructions which can not be interrupted, BRV0 is used for an unconditional branch within the variable microprogram ROM, and FTCH is used (instead of simply using BRV0) to execute the next sequential microword.

### _BA_

The _**BA**_ field is used to store the microprogram address used by the BRV0...BRV3 and BMW instructions. The BRV3 MCP instruction conditionally modifies the microprogram address supplied in the _**BA**_ field to branch to the interrupt handling microroutine. BMW selects one of several options and jams those options into the microprogram address supplied by _**BA**_ field. The other instructions route the _**BA**_ into the MPC as-is. It is this input, the output of the _**BA**_ multiplexer, that the MPC uses to change its microprogram counter.

### _ZP_

The _**ZP**_ field controls the modulo 256 component of the M65C02 core's address generator. Addressing modes which perform indirection using Page 0 pointers must perform look-ups and/or indexing of the pointer such that both halves of the pointer are located in Page 0. Crossing into Page 1 using linear address calculations is prevented when this field is set to 1.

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

The _**PC_Cntl**_ field controls the M65C02 core's PC. The _**PC_Cntl**_ field is used in conjunction with the _**NA_Cntl**_ field to perform address computations in parallel. _(The M65C02 core trades extra address generation hardware for a reduction in the number of clock cycles required by many instructions. As a result of the separate address generator, an M65C02 core, operating at whatever speed the attached memory allows, will exhibit a 40% speed improvement over a cycle accurate 6502/65C02 core operating with the same memory/clock.)_ The following table show the codes used for the _**PC_Cntl**_ field:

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
The control codes provided by the _**IO_Cntl**_ field can be used to separate the program and data spaces. The _**IF**_ operation is used to fetch the opcode and any operands part of an instruction. The _**RD**_ and _**WR**_ operations are used exclusively to read or write data memory.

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
With only one address bus, _**NA**_, the _**DIO_Cntl**_ can be shared between input and output, but the input registers and the output registers are somewhat related in order to provide some mnemonic aids to the microprogram developer: PCH <= OP2, and PCL <= OP1.

### _Stk_Cntl_

The _**Stk_Cntl**_ field controls the operation of the stack pointer logic. As in other parts of the M65C02 core, additional logic is included as part of the stack point logic to reduce the number of clock cycles required to perform stack push and pull operations. The following table shows the control codes used by the _**Stk_Cntl**_ field:

#### Table 8: M65C02 Core _Stk_Cntl_ Field Encoding
```verilog
Psh .equ 2 -- S <= S - 1
Pop .equ 3 -- S <= S + 1
```
The  _**Stk_Cntl**_ field operations, _**Psh**_ and _**Pop**_, do not indicate the actual timing associated with the actions specified in **Table 8**. In a standard 6502, the stack pointer points to the next free location on the stack in Page 1. This means that when a value is pushed onto the stack, the stack pointer **S** is pointing to the memory location to which the value should be written; following the write, **S** is decremented.

The reverse condition applies when a value is pulled from the stack. In a stack pull operation, the stack pointer must first be incremented, and then that memory location is read into or written from the register to which the instruction refers. Since the value to which **S** points to at the completion of a stack pull has been read and stored in register, **S** after a stack pull points to the next free location on the stack.

The M65C02 core includes an additional adder to provide the pre-increment operation required for a stack pull. **S** is incremented or decremented on the clock cycle following the stack push or pull operation as indicated by the code in the _**Stk_Cntl**_ field. However, the current value of **S** is not presented to _**NA**_ when the _**NA_Cntl**_ _**Stk**_ operation code is used. Instead, the current value of **S** is used if a push operation is to be performed, and **S + 1** is used if a pull operation is to be performed. In this manner, the M65C02 core saves a clock cycle during stack push and pull operations. The extra output data path adder used during pull operations and the pipelined up/down counter used for **S** provides the necessary parallelism to eliminate the pre-increment cycle and the post-decrement cycle needed by standard 6502/65C02 cores.

### _RegWE_Cntl_

The _**RegWE_Cntl**_ field, coupled with the _**WSel**_ field of the fixed microprogram, controls the write enables to registers of the M65C02 core. The following table shows the codes the define the operations of the _**RegWE_Cntl**_ field:
#### Table 9: M65C02 Core _**RegWE_Cntl**_ Field Encodings
```verilog
WE_A .equ 1 -- Write Enable A
WE_X .equ 2 -- Write Enable X
WE_Y .equ 3 -- Write Enable Y
WE_R .equ 4 -- Write Enable Register - write register selected by WSel
WE_S .equ 5 -- Write Enable S
WE_P .equ 6 -- Write Enable P
WE_M .equ 7 -- Write Enable M(emory)
```
Note the comment associated with the _**WE_R**_ operation. There are many situations where the variable microprogram does not **"know"** what ALU operation or what register is to be written. In these cases, the variable microprogram is implementing an addressing mode of the 6502/65C02 that is associated with multiple instructions, and it is the fixed microprogram that **"knows"** what operations are to be performed and which registers are to be written.

Instruction groups like PLA, PLX, PLY, and PLP have this characteristic. Another similar instruction group is the instruction group LDA abs, LDX abs, and LDY abs. In these cases it is clear that the important feature of the instruction sequence implemented by the variable microprogram is the addressing mode and the reading of the operand from memory: from the stack in the first example, and memory using absolute addressing in the second example. In these cases, when the variable microprogram determines that it has fetched the operand from the stack or memory, and that it has been stored in operand register 1, **OP1**, then a _**WE_R**_ operation is performed and the register selected by the _**WSel**_ field (of the fixed microprogram) is enabled and the value in **OP1** is written into it. Separate fields are required because there are situations, like when interrupts are being processed or a BRK instruction is being executed, that the variable microcode is required to read and write more than one register within an instruction cycle. In this situations, the _**RegWE_Cntl**_ field overrides the _**WSel**_ field.

### _PSW_Cntl_

The _**PSW_Cntl**_ field is a single bit field that is currently only used during interrupt processing. It is asserted by the variable microprogram during the cycle immediately after **P** has been pushed to the stack with the current value. This signal causes the interrupt mask bit to be set and the decimal mode flag to be cleared when the interrupt service routine is entered.

## Variable Microprogram Detail

### Initialization

The following code fragment shows how the M65C02 begins operation.

````
--------------------------------------------------------------------------------
-- M65C02 Microprogram Start
--------------------------------------------------------------------------------
-- I BA, ZP, MemTyp, NA, PC, IO, DI, SP, Reg_WE, ISR
_Start: .org 0
    BRV2 _Rst,0,1                           -- Load {OP2, OP1} with Vector
_Rst:
    FTCH $,0,1, LDA,, RD, OP1               -- Read Indirect Dst Ptr Lo
    FTCH $,0,1, Nxt, Jmp, RD, OP2           -- Read Indirect Dst Ptr Hi
--
    BRV1 $,0,1,, Pls, IF, IR                -- Instruction Fetch
--------------------------------------------------------------------------------
-- 2-Way Jump Table: _Nxt and _Int
--------------------------------------------------------------------------------
_Nxt: .org 32
_Psh:
_Pop:
_Rel:
_Imm:
    BRV1 _Nxt,0,1,, Pls, IF, IR,, WE_R      -- Instruction Fetch/Execute
--------------------------------------------------------------------------------
-- Interrupt Entry - NMI, (unmasked) IRQ (falls through to second state of BRK)
--------------------------------------------------------------------------------
_Int:
    BRV2 _Brk,0,1, Stk,, WR, PCH, Psh, WE_R -- Push PCH, capture Vector
````
After the M65C02 core's **MPC** exits reset, it starts the variable microprogram at microprogram address 0, i.e. at label _Start_. As previously discussed, **MPC** instruction _BRV2_ captures the exception vector into the operand register pair **{OP2, OP1}** and branches to the microprogram word whose address is provided in the second field, i.e. the **BA** (Branch Address) field. In this case, the branch address field is pointing to the next variable microprogram ROM location, i.e. label _Rst_. _(Reset is asserted for two clock periods to the **MPC**, this allows the block RAM holding the first microword to read and register the first microword on its outputs. On release of reset, the internal address generator of the **MPC** presents the address of the second microword to the block RAM while the M65C02 core and **MPC** are "executing" the first microword. The extended reset to the **MPC** solves the issue of how to start the M65C02 core's pipeline.)_

Because of the extended reset, the contents of **{OP2, OP1}** are the high and low components of the reset vector. This means that when the _**NA**_ field's _**LDA**_ operation is present on the output of the block RAM, the address generator is applying the address of the low byte of the reset vector to the memory. The **MPC**'s _FTCH_ instruction simply advances to the next sequential location. Thus, the two _FTCH_ instructions sequentially read low byte and high byte of the M65C02 program start address from the reset vector locations. The low byte is placed into **OP1**, and the high byte is placed into **OP2**. However, address look-ahead is used to load the **PC** from the data input bus on the same cycle that the high byte of the program start address is loaded into **OP2**. _(This optimization allows the M65C02 core to save a clock cycle between the reading of the vector and the reading of the first instruction.)_ Notice the example of multiple parallel operations in the third instruction. In that microword, the _**NA**_ field _**Nxt**_ operation increments the address, which is in **MAR**, and _**PC_Cntl**_ field _**Jmp**_ operation prepares the **PC** to accept the address of the first instruction from **{DI, OP1}**.

The fourth microword of this sequence represents one of the most important concepts in the M65C02 core: instruction execution. It has been previously discussed that **MPC** instructions _BRV1_ and _BRV3_ "execute" the current instruction and "fetch" the next instruction. Thus, when the fourth microword is reached, it is an **MPC** _BRV1_ instruction which should result in an instruction being executed and the next instruction being fetched.

The empty _**NA**_ field means that the **PC** is being presented to the memory. This "fetches" the next instruction. The _**Pls**_ operation in the _**PC_Cntl**_ field increments the **PC** in preparation for an operand or an opcode fetch from the next sequential location. The _**IF**_ operation indicates that the memory being read is instruction memory, and the _**IR**_ operation indicates that input data will be written into the **IR**. However, in parallel with these operations, the input data bus value, **DI**, will have its nibbles swapped by the _BRV1_ instruction and a ninth bit appended so that it looks up the variable microword corresponding to the instruction opcode represent by **DI**, and simultaneously, **DI** is used to look up the corresponding fixed microprogram word.

All this activity leads to the fetch of the instruction at the start address. The question then is what happened to the execution of the instruction whose opcode should be in **IR** when the _BRV1_ **MPC** instruction is executed? The answer is that on reset, the instruction register and the fixed microprogram ROM are initialized with a _NOP_ instruction. Also, if the fourth and fifth microwords are compared, then it can be seen that both are _BRV1_ **MPC**, but the second _BRV1_ (fifth) microword has a non-zero value in the _**RegWE_Cntl**_ field, the _**WE_R**_ operation. Thus, although the ALU Enable control signal will be asserted by virtue of the _BRV1_ **MPC** instruction, the NOP instruction pre-loaded on reset will have no effect on the M65C02 ALU registers.

### Normal Instruction Processing

When the first _BRV1_ instruction is encountered after reset, normal instruction execution has begun. The code fragment represented by the last two microwords in the previous code snippet are the terminal microwords of most M65C02 core instructions. Most multi-byte (complex addressing mode) or multi-cycle single byte instructions execute either the _BRV1_ microword or the _BRV2_ microword. Which of these two instructions is executed to terminate an instruction is determined by the _BMW_ instruction and the state of the internal M65C02 core interrupt request signal, _Int_.

The _BMW_ **MPC** instruction jams the value of the internal interrupt/exception request signal, _Int_, into the least significant bit of the branch address entering the **MPC**. Thus, if _Int_ is asserted, then the _BRV2_ instruction will be the next microword executed, and the microprogram sequence initiated by that _BRV2_ represents the start of the interrupt/exception handler of the M65C02 core. If _Int is not asserted, then the _BRV1_ instruction is performed, which repeats the process described in the previous subsection with respect to instruction fetch and execute. The difference between the previously discussed _BRV1_ microprogram sequence and the one at label _Nxt_ is that operation _**WE_R**_ is asserted. Thus, an instruction completing its execution through _Nxt_ does update the ALU registers. _(Note: to use BMW effectively, the multi-way branch tables must be located on an even microprogram address boundary. This is why Nxt is assigned to microprogram address 32, which puts the BRV2 instruction, see label Int, at microprogram address 33.)_

The variable microcode snippet from above is used by all interruptable, non-RMW instructions. Uninterruptable instructions such as CLI, SEI, and all program flow control instructions, terminate with a dedicated _BRV1_ **MPC** operation, or an unconditional branch, _BRV0_, to label _Nxt_, which is a _BRV1_ instruction. In this way, these instructions perform the required fetch/execute cycle, but don't initiate the M65C02 core's interrupt/exception handler microroutine.

All RMW instructions are interruptable. However, their execution sequence requires a read from memory to get the operand, internal ALU modification of the value, and a write operation to return the modified value to memory. It is during the modification of the external value in the ALU that the WE_R must be asserted. This requires the ALU to be used before the next instruction opcode is read. To accomplish this feat and maintain the pipelined behavior of the M65C02 core, another table accessible by a _BMW_ instruction is required for M65C02 core's RMW instructions. The following microprogram code snippet shows that this table is only different from the _BMW_ jump table above because it doesn't assert _**WE_R**_ in either the _BRV1_ or the _BRV2_ microwords.

````
--------------------------------------------------------------------------------
-- 2-way Read-Modify-Write Instruction/Interrupt Jump Table
--------------------------------------------------------------------------------
_RMW: .org 96
    BRV1 _RMW,0,1,, Pls, IF, IR            -- Instruction Fetch/Execute
    BRV2 _Brk,0,1, Stk, , WR, PCH, Psh     -- Push PCH, capture Vector
````
As is clear if these two _BMW_ jump tables are compared, the only difference between them is the missing _**WE_R**_ operation in the RMW table.

#### Jump Instruction Implementation

The following four microprogram fragments show the three individual microwords from the high memory of the variable microprogram ROM, and the terminating sequences for all three JMP instructions.

````
_JMP_abs:                                        -- 0x4C - Jmp abs
    BRV0 _Jmp,0,1,, Pls, IF, OP1                 -- Read Dst Ptr Lo
````
````
_JMP_absi:                                       -- 0x6C - Jmp (abs)
    BRV0 _JmpI,0,1,, Pls, IF, OP1                -- Read Dst Ptr Lo
````
````
_JMP_absXi:                                      -- 0x7C - Jmp (abs,X)
    BRV0 _JmpXI,0,1,, Pls, IF, OP1               -- Read Dst Ptr Lo
````
````
--------------------------------------------------------------------------------
-- Jump Absolute - JMP Abs (Not interruptable)
--------------------------------------------------------------------------------
_Jmp:
    BRV0 _Nxt,0,1,, Jmp, IF, OP2
--------------------------------------------------------------------------------
-- Jump Indirect - JMP (Abs) (Not interruptable)
--------------------------------------------------------------------------------
_JmpI:
    FTCH $,0,1,, Pls, IF, OP2                    -- Load Indirect Dst Ptr Lo
    FTCH $,0,1, LDA,, RD, OP1                    -- Read Indirect Dst Ptr Hi
    BRV0 _Nxt,0,1, Nxt, Jmp, RD, OP2             -- Goto Next
--------------------------------------------------------------------------------
-- Jump Pre-Indexed Indirect - JMP (Abs, X) (Not interruptable)
--------------------------------------------------------------------------------
_JmpXI:
    FTCH $,0,1,, Pls, IF, OP2                    -- Load Indirect Dst Ptr Lo
    FTCH $,0,1, LDAX,, RD, OP1                   -- Read Indirect Dst Ptr Hi
    BRV0 _Nxt,0,1, Nxt, Jmp, RD, OP2             -- Goto Next
````
By now it should be becoming clearer how a complex M65C02 core instruction executes. The following microprogram fragment lays out the three microcycles that comprise the JMP abs instruction when laid out as a linear sequence. The three microwords are located at various microprogram memory addresses:
````
_Nxt:
    BRV1 _Nxt,0,1,, Pls, IF, IR,, WE_R           -- Instruction Fetch/Execute
````
````
_JMP_abs:                                        -- 0x4C - JMP abs
    BRV0 _Jmp,0,1,, Pls, IF, OP1                 -- Read Dst Ptr Lo
````
````
_Jmp:
    BRV0 _Nxt,0,1,, Jmp, IF, OP2                 -- Read Dst Ptr Hi
````
The first microword in this linear (composite) microprogram sequence completes the execution of the previous instruction, requests the opcode fetch, and increments **PC** to point to the first byte of the target address. When the opcode is returned from memory, the microprogram vectors to the _Jmp_abs_ location in the upper 256 words of memory. That microword unconditionally jumps, _BRV0_, to _Jmp_ in low memory, reads the low byte of the target address pointer, and increments **PC** to point to the high byte of the target address pointer. The third microword captures the high byte of the target address into **OP2**, but it also simultaneously loads the target address into **PC**. _(Note: the branch address shown in the two BRV1 microwords is unused. The label Nxt is just used to fill in a value for the unused microword field.)_

Using this same approach for the other two jump instructions shows that they execute in the same number of cycles, but that they require two additional cycles compared to the JMP abs instruction. Their last two cycles fetches the indirectly specified target address pointer.

#### Regular Instructions with Complex Addressing Modes

The 6502/65C02 complex addressing modes are implemented in three broad categories by the variable microprogram:

1. Read-Only Addressing Modes;

2. Write-Only Addressing Modes;

3. Read-Modify-Write Addressing Modes.

The read-only addressing modes refer to instructions that load the registers from memory, or fetch operands for ALU instructions. The write-only addressing modes refer to instructions the store registers to memory. The read-modify-write addressing modes refers to instructions the modify values held in memory. 

For these instructions, there are sequences of microwords, i.e. microroutines, for each addressing mode in these categories. For example, there are microroutines for:

1. Zero page direct - DPN

2. Zero page direct indexed by X - DPX

3. Zero page direct indexed by Y - DPY

4. Zero page indirect - DPI

5. Zero page indirect pre-indexed by X - DPXI

6. Zero page indirect post-indexed by Y - DPIY

Within these six addressing zero page addressing modes, the read-only, write-only, and read-modify-write categories are implemented using separate microroutines. This approach to the implementation of the various addressing modes simplifies the variable microprogram, simplifies testing, and improves maintainability of the overall microprogram for the M65C02.

The following three microroutines illustrate the use of this implementation approach:

````
_Nxt:
    BRV1    _Nxt,0,1,, Pls, IF, IR,, WE_R           -- Instruction Fetch/Execute
````
````
_ORA_dpXi:
    BRV0    _RO_DPXI,0,1,, Pls, IF, OP1             -- Read DP Ptr
````
````
--------------------------------------------------------------------------------
--  Memory Read-Only Pre-Indexed Data Page Indirect - xxx (DP, X)
--------------------------------------------------------------------------------
_RO_DPXI:
    FTCH    $,1,1, DPX,, RD, OP1                    -- Read DP Mem Ptr Lo (DP,X)
    FTCH    $,1,1, Nxt,, RD, OP2                    -- Read DP Mem Ptr Hi
    BMW     _Nxt,0,1, LDA,, RD, OP1                 -- Read Operand
````
_(Note the use of the **ZP** operation following the branch address field in the RO_DPXI microroutine.)_
````
_Nxt:
    BRV1    _Nxt,0,1,, Pls, IF, IR,, WE_R           -- Instruction Fetch/Execute
````
````
_STA_dpXi:
    BRV0    _WO_DPXI,0,1,, Pls, IF, OP1             -- Read DP Ptr
````
````
--------------------------------------------------------------------------------
--  Memory Write-Only Data Page Indirect - xxx (DP, X)
--------------------------------------------------------------------------------
_WO_DPXI:
    FTCH    $,1,1, DPX,, RD, OP1                    -- Read DP Mem Ptr Lo
    FTCH    $,1,1, Nxt,, RD, OP2                    -- Read DP Mem Ptr Hi
    BMW     _Nxt,0,1, LDA,, WR                      -- Write to (DP)
````
_(Note the use of the **ZP** operation following the branch address field in the WO_DPXI microroutine.)_
````
_RMW:
    BRV1    _RMW,0,1,, Pls, IF, IR                  -- Instruction Fetch/Execute
````
````
_TSB_dp:
    BRV0    _RMW_DP,0,1,, Pls, IF, OP1              -- Read DP
````
````
--------------------------------------------------------------------------------
--  Memory Read-Modify-Write Data Page Direct - xxx DP
--------------------------------------------------------------------------------
_RMW_DP:
    FTCH    $,1,1, DPN,, RD, OP1                    -- Read from DP
    BMW     _RMW,1,1, MAR,, WR,,,WE_R               -- Write to DP
````
_(Note the use of the **ZP** operation following the branch address field in the RMW_DP microroutine.)_ Also note that for the RMW_DP microroutine, the **RegWE_Cntl** field **WE_R** operation is asserted on the cycle before the instruction sequence returns to the RMW BRV1 excute/fetch microword. Another important concept incorporated into this microroutine is that the **MAR** is loaded from the address output bus unless otherwise instructed. In the last two microwords of the RMW_DP microroutine, the output address is calculated as the contents of **OP1** from the previous microword. The zero page address is not lost even though the memory operand is being loaded into the same register. Instead, the zero page address is saved in **MAR** at the start of the next cycle, and that value is used for the _BMW_ microword and the _BRV1_ microword at label _RMW_.

### Single Cycle, Implicit Address Instructions

The 6502/65C02 instruction set has a number of instructions that use an implicit register such as A, X, Y, or S. Some implicit addressing instructions require more than one cycle to complete. _(Stack push and pull instructions are examples of multi-cycle implicit addressing instructions. This section does not address those instructions.)_ This section focuses on how instructions like INC, DEX, and CLC, which are implicit addressing instructions, are single cycle instructions in the M65C02 core unlike standard 6502/65C02 processors.

Assume that a single cycle, implicit address instruction follows a multi-cycle instruction. In this circumstance, the single cycle, implicit address instruction is fetched either by the _BRV1_ at _Nxt_ or the _BRV1_ at _RMW_. This is well understood and straight forward. The next microword will be in the upper 256 words of the variable microprogram ROM. At this point, what's needed to complete the instruction and to fetch the next opcode is a _BRV1_ **MPC** operation. However, to reach labels _Nxt_ or _RMW_ requires another microword with an unconditional jump, i.e. _BRV0_.

Now assume that a multi-cycle instruction will follow a single cycle instruction. To do this without incurring a penalty requires the single cycle instruction to **"execute"** itself and simultaneously fetch the next opcode. To accomplish this, the single cycle instruction must be able to jump right straight to another instruction on the next cycle. 

For the single cycle, implicit address instruction to execute in a single cycle, the microword in the upper half of the variable microprogram should execute the instruction and simultaneously fetch the following instruction opcode. Since that is not possible with the _BRV1_ at _Nxt_ or _RMW_, the **_BRV3_** instruction provides the functionality of the _BMW_ **MPC** instruction. Thus, _BRV3_ completes the current instruction and fetches the next instruction in the same cycle.

The solution to this problem is easily demonstrated by the following microprogram code segment taken from the upper half of the microprogram ROM.
````
_DEY:
    BRV3    $,0,1,, Pls, IF, IR,, WE_Y              -- Decrement Y
_TYA:
    BRV3    $,0,1,, Pls, IF, IR,, WE_A              -- Transfer Y to A
_TAY:
    BRV3    $,0,1,, Pls, IF, IR,, WE_Y              -- Transfer A to Y
_CLV:
    BRV3    $,0,1,, Pls, IF, IR,, WE_P              -- Clear oVerflow Flag
````
In the preceding microprogram code snippet, the implementation of the DEY, TYA, TAY, and CLV instructions follows the discussion provided above. Also note that the _**RegWE_Cntl**_ field is using an operation other than the _**WE_R**_ operation used in all previous microroutine examples. In this case, the microprogram explicitly **"knows"** what the operation is, and what register is being written. Thus, instead of relying on the fixed microprogram value, the microprogram can directly modify the Y, A, and P registers.

Another important characteristic is that instruction execution/fetch occurs directly in the upper half of the variable microprogram ROM. For most instructions, the microwords in this space branch back to the lower half of the ROM. Two cycle instructions branch back to label _Nxt_ with a _BRV1_ instruction if they are not interruptable, or with a _BMW_ instruction if they are interruptable. Instructions requiring more than two cycles will branch to a microroutine in the lower half of the ROM that implements the remaining portions of the instruction addressing mode. A single cycle uninterruptable instruction uses a _BRV1_ instruction in this portion of the ROM; instructions CLI and SEI are examples of uninterruptable single cycle instructions.

### Multi-Cycle Implicit Address Instructions

Most single byte instructions of the M65C02 core execute in a single cycle. The category of instructions discussed in this subsection are single byte, implicit address instructions, but they require two clock cycles to execute. _(There are two notable single byte instructions which do not execute in one or two cycles: STP and WAI. The STP instruction halts the M65C02 core's execution engine, and the WAI instruction waits indefinitely for an interrupt or an assertion of the external interrupt request pin. Neither of these instructions will be discussed any further here.)_

In this category lie all eight of the M65C02 core's stack instructions. In the initial code snippet presented, it should have been noticed that there are a number of labels associated with microprogram address 32: _Nxt_, _Psh_, _Pop_, _Rel_, and _Imm_. This means that _Psh_, _Pop_, branch, and immediate operand instructions all terminate execution through _Nxt_.

Push instructions push an implicit register to the stack and post-decrement the stack pointer. Pull (Pop) instructions pre-increment the stack pointer and read the stack into an implicitly defined register. The following two code snippets illustrate the operation of these instructions:

**PHA**
````
_Nxt:   .org    32
_Psh:
    BRV1    _Nxt,0,1,, Pls, IF, IR,, WE_R           -- Instruction Fetch/Execute
````
````
_PHA:
    BRV0    _Psh,0,1, Stk,, WR,, Psh                -- Push A
````
**PLA**
````
_Nxt:   .org    32
_Pop:
    BRV1    _Nxt,0,1,, Pls, IF, IR,, WE_R           -- Instruction Fetch/Execute
````
````
_PLA:
    BRV0    _Pop,0,1, Stk,, RD, OP1, Pop            -- Pop A
````
One important characteristic of these instructions, as shown in these two code snippets above, is that these instructions are not interruptable because they are not terminated with a _BMW_ instruction. Instead they are terminated by a _BRV0_ instruction so the _INT_ signal is not allowed to select the second instruction of the jump table at microprogram address 32. Another is that they only require two clock cycles to execute as was claimed above.

### Subroutine Calls and Returns

In these categories of instructions are JSR abs, BRK #imm, RTS, and RTI instructions. Once the return address has been pushed onto the stack, the JSR abs instruction functions very much like the JMP abs instruction. _(This optimization has not been made in the present release of the variable microprogram. The organization of the variable microprogram is such that only 340 microwords (out of 512) are required to implement the M65C02 core's primary microprogram. The 84 microwords used in the lower half of the variable microprogram ROM represent only about a third of the available microprogram address space in that half of the ROM. Thus, the M65C02 core's variable microprogram makes no attempt to "pack" itself. The only optimizations currently implemented in the variable microprogram are the two BMW multi-way branch tables and the shared microroutine for interrupts and BRK.)_

As indicated in the parenthetical comment above, interrupt processing and BRK share a microroutine. There are three entry points into the shared interrupt handling microroutine: (1) the two _BRV2_ instructions in the two multi-way branch tables, _Nxt_ and _RMW_; (2) the _BRK_imm_ microword in the upper half of the ROM; and (3) and two locations in a multi-way branch table used to implement the WAI instruction. When an interrupt is enabled (or NMI is asserted), external logic signals the event to the M65C02 core using the _INT_ input. At allowable instruction boundaries, the _BMW_ or _BRV3_ **MPC** instructions branch to label _Int_ (in the _Nxt_ table) or label _Brk_ (from the _RMW_ table). When the BRK #imm instruction is processed, it jumps to label _Brk_. Coming into label _Brk_, the high byte of **PC**, **PCH**, has been written to the stack and the stack pointer **S** has been decremented. At label _Brk_, the low byte of **PC**, **PCL**, is pushed and **S** is decremented. _(Recall that the BRV2 instruction is used to capture the vector, and that the vector is provided by logic external to the M65C02 core.)_ All of the entry points to the interrupt handling microroutine will execute a _BRV2_ _**MPC**_ instruction. Note the use of the _**PSW_Cntl**_ field in the microword after label _Brk_. It is at this point in the interrupt handler that the M65C02 core sets the interrupt mask bit, _**I**_, and clears the decimal mode flag, _**D**_, before the interrupt service routine starts.

The RTS and RTI instructions are implemented such that they pull the return address from the stack. RTS jumps to the return address by using the _BRV1_ instruction at label _Nxt_. RTI also pulls the program status word **P** from the stack. **P** is pulled into **OP1**, and a _**WE_P**_ operation is used to update **P** from the value stored in **OP1**. The RTI microroutine uses its own _BRV1_ to fetch the instruction opcode.

The following code snippets show the interrupt handler, its entry points, and the JSR microroutine.
````
_RMW:       .org    96
    BRV1    _RMW,0,1,, Pls, IF, IR                  -- Instruction Fetch/Execute
    BRV2    _Brk,0,1, Stk, , WR, PCH, Psh           -- Push PCH, capture Vector
````
````
_WAI_CB:
    BRV0    _WAI,0,1                                -- Wait for Interrupt
````
````
_WAI:       .org    252                  -- Set up 4-way table for WAI instruction
    BMW     _WAI,0,1                     -- No external interrupts asserted
    BRV0    _Int,0,1                     -- Int asserted by NMI, do NMI interrupt
    BRV0    _Nxt,0,1                     -- xIRQ asserted with IRQ_Msk asserted, continue
    BRV0    _Int,0,1                     -- Int asserted by xIRQ, do IRQ interrupt
````
````
_BRK_imm:
    BRV2    _Brk,0,1, Stk,, WR, PCH, Psh, WE_P      -- Start Break Handler
````
````
_Nxt:   .org    32
_Psh:
_Pop:
_Rel:
_Imm:
    BRV1    _Nxt,0,1,, Pls, IF, IR,, WE_R           -- Instruction Fetch/Execute
--------------------------------------------------------------------------------
--  Interrupt Entry - NMI, (unmasked) IRQ (falls through to second state of BRK)
--------------------------------------------------------------------------------
_Int:
    BRV2    _Brk,0,1, Stk,, WR, PCH, Psh, WE_R      -- Push PCH, capture Vector
--------------------------------------------------------------------------------
--  BRK Entry - BRK #imm (_Int falls through to _Brk, see comment above)
--------------------------------------------------------------------------------
_Brk:
    FTCH    $,0,1, Stk,, WR, PCL, Psh               -- Push PCL
    FTCH    $,0,1, Stk, Jmp, WR, PSW, Psh,, ISR     -- Push P; Clr D, Set I
--
    FTCH    $,0,1, LDA,, RD, OP1                    -- Read Indirect Dst Ptr Lo
    FTCH    $,0,1, Nxt, Jmp, RD, OP2                -- Read Indirect Dst Ptr Hi
--
    BRV1    $,0,1,, Pls, IF, IR                     -- Instruction Fetch
````
**JSR**
````
--------------------------------------------------------------------------------
--  Jump To Subroutine - JSR Abs                    (Not interruptable)
--------------------------------------------------------------------------------
_JSR:
    FTCH    $,0,1,,, IF, OP2                        -- Load Indirect Dst Ptr Hi
    FTCH    $,0,1, Stk,, WR, PCH, Psh               -- Push PC Hi
    BRV0    _Nxt,0,1, Stk, Jmp, WR, PCL, Psh        -- Push PC Lo
````
The following two code snippets show the RTS and RTI implementations:

**RTS**
````
_RTS_imp:
    BRV0    _RTS,0,1, Stk,, RD, OP1, Pop            -- Read PCL from Stack
````
````
--------------------------------------------------------------------------------
--  Return From Subroutine - RTS                    (Not interruptable)
--------------------------------------------------------------------------------
_RTS:
    BRV0    _Nxt,0,1, Stk, Jmp, RD, OP2, Pop        -- Pop PCH
````
**RTI**
````
_RTI_imp:
    BRV0    _RTI,0,1, Stk,, RD, OP1, Pop            -- Read PSW from Stack
````
````
--------------------------------------------------------------------------------
--  Return from Interrupt - RTI                     (Not interruptable)
--------------------------------------------------------------------------------
_RTI:
    FTCH    $,0,1, Stk,, RD, OP1, Pop, WE_P         -- Pop PCL
    FTCH    $,0,1, Stk, Jmp, RD, OP2, Pop           -- Pop PCH
--
    BRV1    $,0,1,, Pls, IF, IR                     -- Next, no Reg_WE, P okay
````

### Summary of Detailed Review of Variable Microprogram

This section has attempted to provide a better understanding of the implementation of the variable microprogram for the M65C02 core. It is only a partial description of the microroutines of the variable microprogam. It should provide sufficient details on the construction and operation of the M65C02 core's variable microprogram that a detailed examination of the corresponding microprogram source files should not prove to be too intimidating.


[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Fixed-Microprogram-ROM)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Core-Architecture)