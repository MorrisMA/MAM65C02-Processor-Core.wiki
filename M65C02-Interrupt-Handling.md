[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-ALU-Functional-Units)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core)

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

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-ALU-Functional-Units)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core)
