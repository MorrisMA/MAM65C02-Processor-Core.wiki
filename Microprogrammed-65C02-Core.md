[Home](https://github.com/MorrisMA/MAM65C02-Processor-
Core/wiki/Microprogrammed-65C02-Core) 
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-
Instruction-Set-Compatibility)

The [M65C02 core](https://github.com/MorrisMA/MAM65C02-Processor-
Core/blob/master/Src/RTL/M65C02_Core.v) is a microprogrammed FPGA IP core of 
the 65C02 instruction set architecture. The M65C02 core is an LGPL-licensed 
open-source synthesizable IP core intended for new FPGA-based designs. The 
M65C02 core is not specifically targeting pin or timing compatibility with 
existing 65C02 systems based on 6502/65C02-compatible ICs such as the 
[WDC](http://www.westerndesigncenter.com/wdc) W65C02S microprocessor. The 
[W65C02S](http://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf) 
processor is readily available directly from WDC or from a variety of other 
sources.

The original 6502 and 65C02 microprocessors may also be considered to be 
microprogrammed, but they are implemented using a Programmable Logic Array 
(PLA) rather than synchronous block RAMs. Although the M65C02 core is not 
specifically targeted at Xilinx (or Altera) RAM-based FPGAs, the RTL is 
written to infer features normally found in Xilinx/Altera FPGAs. Specifically, 
the M65C02 core RTL infers synchronous block RAMs, and asynchronous ROMs. 
These features are supported by Xilinx/Altera RAM-based FPGAs. _(RAM- based 
FPGAs from other vendors, e.g. Lattice, Atmel, and Actel (now Microsemi), may 
also be able to support the synthesis and implementation of the M65C02 core, 
but there are no reports of the M65C02 being successfully synthesized and 
tested on the FPGAs sold by these vendors.)_

The M65C02 core easily synthesizes into a low-end [Xilinx Spartan-3AN 
FPGA](https://github.com/MorrisMA/MAM65C02-Processor-Core#synthesis). _(the 
Xilinx post Place and Route (PAR) static timing analysis tool reports a FF-FF 
speed in excess of 100 MHz.)_ The M65C02 core has also been incorporated into 
a downloadable demonstration of an FPGA-based re-implementation of an Acorn 
(BBC Micro) 6502 second processor operating at speeds up to 50 MHz in an 
[Altera Cyclone-IV 
FPGA](http://web.inter.nl.net/users/J.Kortink/home/hardware/terasic_de0nano/in
dex.htm) on a Terasic DE0 Nano development board. In these applications, the 
M65C02 core uses RAM and other resources provided wrapper functions.

The M65C02 core is [instruction set 
compatible](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-
Instruction-Set-Compatibility) with the original 65C02 microprocessor. 
However, the M65C02 core is not a cycle accurate re-implementation of the 
original 65C02. The M65C02 core incorporates additional HW that allows it to 
execute many instructions using fewer cycles. For example, the M65C02 core 
does not require an extra cycle to compute an address when crossing a page 
boundary; the internal address generator uses a dedicated 16-bit adder instead 
of two passes through a shared 8-bit adder. The additional address generation 
logic allows the M65C02 core to execute conditional or unconditional branch in 
two cycles without regard to whether the condition is true or false.

The M65C02 core is implemented using the Verilog-2001 Hardware Description 
Language (HDL) using a microprogram controller. The M65C02 core's microprogram 
controller (MPC) is a Verilog re-implementation of the vintage Fairchild 
Semiconductor F9408 Microprogram Sequencer (MPS) (see p. 3-71 of the [1976 
Fairchild Macrologic Databook](http://bitsavers.trailing-
edge.com/pdf/fairchild/_dataBooks/1976_Fairchild_Macrologic.pdf) at 
[bitsavers.org](http://www.bitsavers.org)). Only a one level microroutine 
hardware stack is provided in the current release, although a four level stack 
was included in previous releases of the core. The extra stack levels have 
been removed (commented out) because the microsubroutine functionality was not 
required to implement the M65C02 core's microprogram.

The M65C02 core is composed of [six (6) synthesizable 
HDL](https://github.com/MorrisMA/MAM65C02-Processor-Core/tree/master/Src/RTL) 
and [two (2) microprogram](https://github.com/MorrisMA/MAM65C02-Processor-
Core/tree/master/Src/Microprogram-Sources) design elements. The M65C02 core 
design elements can be found here: [MAM65C02-Processor-
Core](https://github.com/MorrisMA/MAM65C02-Processor-Core). The microprogram 
design elements are provided as ASCII binary memory initialization files for 
the synthesized block RAM components inferred in the M65C02 core HDL source. 
Also included in this project are the microprogram source files and a Windows-
based [utility program](https://github.com/MorrisMA/MAM65C02-Processor-
Core/tree/master/Utils) (executable only) to translate the microprogram 
sources into ASCII binary files. _(The Simple Microprogram ROM Tool (SMRTool) 
utility was developed specifically to support the generation of 
microprogrammed state machines using source files like those referred to 
above. The [README.md](https://github.com/MorrisMA/MAM65C02-Processor-
Core/tree/master/Utils) in the directory provides sufficient instructions for 
its use. It is possible to use your favorite macro assembler to perform the 
same operations that SMRTool performs, but SMRTool greatly simplifies the 
process. In addition to generating Xilinx-compatible memory initializations 
files for use with the ISE synthesizer, the SMRTool utility can emit VHDL and 
Verilog source files (edits may be required) that can be synthesized into 
ROMs, and it can also emit an output listing file.)_

[Home](https://github.com/MorrisMA/MAM65C02-Processor-
Core/wiki/Microprogrammed-65C02-Core) 
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-
Instruction-Set-Compatibility)
