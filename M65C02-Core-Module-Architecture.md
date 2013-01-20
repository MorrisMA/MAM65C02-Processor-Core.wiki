[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Variable-Microprogram-ROM)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Controller)

Figure 1 provides a top level block diagram of the M65C02 core logic module, [M65C02_Core.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_Core.v). A top to bottom view of the block diagram corresponds roughly to the internal organization of the M65C02 core module. There are three (3) major instantiated sub-modules: (1) _**MPC**_ - [M65C02_MPCv3.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_MPCv3.v), (2) _**Address Generator**_ - [M65C02_AddrGen.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_AddrGen.v), and (3) _**ALU**_ - [M65C02_ALU.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_ALU.v). Each of these modules will be discussed in greater detail below.

In addition to these three sub-modules, there are two inferred block RAMs in the module to hold the fixed microcode, [M65C02_Decoder_ROM.coe](https://github.com/Morri## sMA/MAM65C02-Processor-Core/blob/master/Src/Memory-Images/M65C02_Decoder_ROM.coe), and the variable microcode, [M65C02_uPgm_V3a.coe](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Memory-Images/M65C02_uPgm# _V3a.coe). These memory image files are used by the synthesizer to initialize the block RAMs. The current implementation does not support the concept of a writable control store, but that capability may be added in the future. The source files corresponding to the memory image files are found here: [M65C02_Decode_ROM.txt](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Microprogram-Sources/M65C02_Decoder_ROM.txt) and [M65C02_uPgm_V3a.txt](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/Microprogram-Sources/M65C02_uPgm_V3a.txt).

####Figure 1 - M65C02 Core Block Diagram.
![M65C02 Core Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_Core.JPG)

Inputs to the core are the signals shown outside the left boundary of the diagram: *Int*, **Vector**, *Wait*, **uLen**, and **DI**. Outputs of the core are the signals shown outside the right boundary of the diagram: *IRQ_Msk*, *IntSvc*, **MC**, **MemTyp**, *Rdy*, **Mode**, *RMW*, *Done*, *SC*, **IO_Op**, **AO**, and **DO**. Although shown as an input, **pIntHndlr** is a parameter that must be specified; **pIntHndlr** determines which microword in the microprogram is the start of the interrupt/trap handler sequence. If **pIntHndlr** is not set, then the interrupt/trap handler will default to 0, and any interrupt/trap taken by the core will reset/reinitialize the core. Not shown in the figure is the input parameter **pStkPtr_Rst** which is connected to the _**ALU**_ and specifies the reset value of the stack pointer register, **S**. In a similar manner, several other parameters not shown in the block diagram define the default memory initialization files for the fixed and variable microprogram memories.

### Special Note on Interrupts in the M65C02 Core

In the M65C02 core there are two single cycle, single byte 65C02 instructions that are not interruptable: SEI and CLI. These instructions set and clear the interrupt mask bit in the PSW. Instead of completing these instructions using the BRV3 _**MPC**_ instruction, these instructions are executed using a BRV1 _**MPC**_ instruction. Since BRV1 unconditionally completes an instruction and fetches the next opcode, SEI and CLI are not interruptable, and the state of _Int_ is ignored.

There are also a number of uninterruptable multi-cycle, multi-byte instructions in the M65C02 core: BRA, Bcc, JMP, JSR, RTS, and RTI. Of the uninterruptable M65C02 core instructions, only SEI and CLI need to be uninterruptable because the M65C02 core uses pipelined execution/fetch of 65C02 instructions. If SEI and CLI were interruptable, additional logic would be required to ensure that their pipelined execution completed and updated the interrupt mask bit I in the processor status word (P) before the _Int_ signal was processed. Instead of adding extra logic to ensure correct operation, the M65C02 core simply ignores _Int_ for these instructions.

All of the other uninterruptable instructions can easily be converted to interruptable instructions. However, since _Int_ is only sampled at the end of the current instruction and before the start of the next, it seems natural that these instructions would be uninterruptable. Thus, the first instruction after a change in program flow is always fetched and executed. 

There is a potential critical flaw in this design. A program which includes of a tight, self-referencing loop to wait for events will not be interruptable:

    Loop: bra Loop
This situation can be easily rectified by including any interruptable instruction in the loop:

    Loop: nop
          bra Loop

To avoid these interrupt processing issues with the basic instructions, the 65C02 Wait for Interrupt (WAI) instruction can be used:

     Loop: wai

A program for the M65C02 core which consists solely of program flow change instructions is also not interruptable. However, such a program is not very useful.

***
####Figure 3 - M65C02 Address Generator Block Diagram.
***
####Figure 4 - M65C02 Arithmetic and Logic Unit (ALU) Block Diagram
![M65C02 ALU Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_ALU.JPG)

### Microprogram Controller (MPC)

At the top of the diagram is the _**MPC**_. There are several external inputs connected into the _**MPC**_: _Int_, _Wait_, and **uLEN**. _Wait_ and **uLen** are associated with the built-in microcycle length controller. The microcycle length controller, whose state is defined by the **MC** output, allows single or multi-cycle microcycles (2 or 4 cycles) to be executed by the _**MPC**_. A single cycle microcycle corresponds to an asynchronous memory such as an FPGA LUT-based memory. There is an insufficient amount of this type memory in most Xilinx or Altera FPGAs for it to be used as the primary memory of an M65C02-based design. Furthermore, using the LUTs for memory means that there are fewer LUTs available for implementing the random logic of an FPGA design.

A two cycle microcycle corresponds to using a block RAM as the primary memory of an M65C02-based design. In most SRAM-based FPGAs there are a large number of block RAMs available. Block RAMs are characterized by a single clock cycle delay for reads, and no delays for writes. Furthermore, once the initial pipeline delay is accounted for, this type of memory will provide a new output on each clock cycle. Given the complexity of attempting to account for the pipeline delay in the microprogram, which is itself pipelined, the current implementation of the M65C02 core does not support streamed access to 2 cycle Block RAMs. Each 2 cycle microcycle will output one address, and perform one read. No attempt is currently made by the M65C02 core microprogram to issue two addresses, and perform two reads after the initial one cycle delay. If accesses of this type were supported, then only three cycles would be required to read a 16-bit value from Block RAM instead of four cycles as supported by the current microprogram.

The four cycle microcycle corresponds to any memory external to the FPGA. The **AO** is expected to be registered on the way off the FPGA, and **DI** is expected to be registered on the way into the FPGA. To provide the data to the FPGA, the access time of the external memory must be less than 3 clock cycles. For these microcycles, the microcycle length controller in the _**MPC**_ accepts the _Wait_ signal. If _Wait_ is asserted during the second or third cycle, the microcycle length controller will insert a wait state. (The other two microcycle lengths do not support this capability.)
