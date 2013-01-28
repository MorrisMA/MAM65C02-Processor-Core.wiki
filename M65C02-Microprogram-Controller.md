[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Core-Architecture)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Branch-Address-Multiplexer)

The M65C02 Microprogram Controller ([M65C02_MPCv3.v](https://github.com/MorrisMA/MAM65C02-Processor-Core/blob/master/Src/RTL/M65C02_MPCv3.v)) provides microprogram sequence control for the M65C02 core. It is loosely based on the Fairchild F9408 Microprogram Sequencer. The re-implementation of that controller used in the M65C02 core utilizes only the pipelined synchronous mode of the F9408, and it does not incorporate the test signal latches. The test inputs, not used in the M65C02 core implementation, are retained, but if synchronization is required, the M65C02 MPC expects that function to be provided by external logic. The implementation of the multi-way branching, driven by the _BMW_ instruction, is retained in the M65C02 MPC. _(The **MW**[2:0] input port provides the data to jam/substitute for the lower three bits of the supplied branch address, **BA**[(pAddrWidth-1):0].)_ Finally, the M65C02 MPC provides only a single level stack instead of the four level stack of the F9408. _(The four level stack was simply commented out, so that if required in the future it can be easily restored.)_

The primary difference between the F9408 and the M65C02 MPC is the inclusion of a microcycle length controller in the MPC module. The microcycle controller allows external logic to lengthen the number of clock cycles that a single microprogram cycle requires to complete. This feature was added to ease the integration of the M65C02 core with a variety of memory types. With the microcycle length control inputs, external logic can easily lengthen any microcycle on the basis of an external ready signal or simply to match the memory cycle length of the memory attached to the core.

#### Figure 1. M65C02 Microprogram Controller Block Diagram.
![M65C02 Core Block Diagram](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_MPC.JPG)

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Core-Architecture)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Branch-Address-Multiplexer)