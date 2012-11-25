[Home]() [Next]()
##Introduction
The [M65C02](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_Core.v) is a microprogrammed FPGA IP core of the original 65C02. The M65C02 is an LGPL-licensed open-source synthesizable IP core intended for new FPGA-based designs. The M65C02 is not specifically targeting pin or timing compatibility with existing 65C02 systems based on 6502/65C02 ICs such as the [WDC](http://www.westerndesigncenter.com/wdc) W65C02S microprocessor, or Application Specific ICs (ASICs). The [W65C02S](http://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf) processor is readily available from a variety of sources.

The M65C02 is [instruction set compatible](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Instruction-Set-Compatibility) with the original 65C02 microprocessor. However, the M65C02 is not a cycle accurate re-implementation of the original 65C02; the M65C02 incorporates additional HW that allows it to execute many instructions using fewer cycles. It is implemented using the Verilog-2001 Hardware Description Language (HDL). The M65C02's microprogram controller (MPC) is provided by a compatible Verilog re-implementation of the Fairchild Semiconductor F9408 Microprogram Sequencer (MPS) (see p. 3-71 of the [1976 Fairchild Macrologic Databook](http://bitsavers.trailing-edge.com/pdf/fairchild/_dataBooks/1976_Fairchild_Macrologic.pdf) at [bitsavers.org](http://www.bitsavers.org)).

Essentially, the M65C02 is composed of several synthesizable HDL (6) and microprogram (2) design elements. The HW design elements of the M65C02 are implemented using Verilog. The microprogram design elements are initialization files for the synthesized block RAM components inferred in the M65C02 HDL. All of the M65C02 design elements can be found here: [MAM65C02-Processor-Core](https://github.com/MorrisMA/MAM65C02-Processor-Core).



