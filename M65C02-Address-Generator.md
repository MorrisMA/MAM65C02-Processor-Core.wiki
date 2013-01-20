[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-compatible-FPGA-IP-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Branch-Address-Multiplexer)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Arithmetic-and-Logic-Unit)

### Branch Address Multiplexer (BA_Mux)

The _**BA Mux**_ multiplexer manipulates the microprogram addresses into the _**MPC**_. The M65C02 version 3 _**MPC**_, modelled after the Fairchild F9408 Microprogram Sequencer (MPS), uses the output of that multiplexer to control the microprogam sequencing. The _**MPC**_ provides a repertoire of 16 instructions. The current M65C02 core microprogram only uses 6 of the sixteen instructions: BRV0, BRV1, BRV2, BRV3, BMW, and FTCH. The BRVx instructions are generally expected to provide an unconditional microprogram branch capability. The value of the **Via[1:0]** output of the _**MPC**_, shown in Figure 1 as being connected to the _**BA Mux**_, indicates which BRVx instruction is being performed by the _**MPC**_. Thus, the _**MPC**_ BRVx instructions are generally used to unconditionally branch to any location in the microprogram. Any special address manipulations are performed by logic external to the _**MPC**_ when these instructions are being used. For example, in the M65C02 core, the _**BA_Mux**_ supplies a conditional branch target address to the _**MPC**_ when BRV3 is being executed based on the state of _Int_, i.e. **BA** is either **uP_BA** or the **pIntHndlr** vector.

In the M65C02 core, the BRV1 instruction is used to unconditionally complete the execution of the current instruction because all operands are available, and fetch the next opcode. BRV2 is used to complete the current instruction, capture the current PC value, and to jump to the microprogam trap/interrupt handler. The BRV3 instruction completes the execution of the current instruction, and conditionally fetches the next instruction. If _Int_ is asserted, then BRV3 completes the current instruction and performs a branch to the interrupt/trap handler state sequence, else BRV3 completes the current instruction and fetches the next opcode. FTCH simply goes to the next sequential microprogram state.

Finally, BMW is used to conditionally select between a BRV1 instruction or a BRV2 instruction. If _Int_ is asserted, then BMW selects the microword with the BRV2 instruction as the next state, else BMW selects the microword with the BRV1 instruction as the next state. In either case, the microword with the BMW instruction is completed before a jump to either the BRV1 or BRV2 microwords is performed. Therefore, BMW is used as the next to last microcycle of any multi-cycle 65C02 intstruction that may be interrupted. Similarly, BRV3 is used for any single cycle 65C02 instruction that may be interrupted.

The output signal _Done_ signifies the completion of the current 65C02 instruction, and the fetch of the next opcode. When BRV1, BRV2, or BRV3 are asserted, then _Done_ is asserted. The output signal _SC_ indicates that the current instruction is a Single Cycle instruction. Thus, when BRV3 is asserted, _SC_ is asserted.

### Fixed Microprogram ROM

### Variable Microprogram ROM

### Address Generator

### Arithmetic and Logic Unit

