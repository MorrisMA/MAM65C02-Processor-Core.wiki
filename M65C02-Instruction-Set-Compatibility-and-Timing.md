[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)

##M65C02 Instruction Set Compatibility

The M65C02 core supports all of the instructions of the WDC [W65C02S](http://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf). Because the W65C02S supports all of the original 65C02's instructions, the M65C02 core is also compatible with the original WDC 65C02 processor.

Both Rockwell and Western Design Center (WDC) extended the original W65C02's instruction set with additional instructions. Rockwell added four bit instructions (RMBx/SMBx zp; and BBRx/BBSx zp,rel) to WDC's original 65C02. More recently, WDC added two instructions (Wait for Interrupt - **WAI** and Stop - **STP**) taken from its W65816/W65802 processors (plus the four Rockwell instructions). The result is the WDC W65C02S, which is also available as a synthesizable core.

WDC released the original W65C02, designed by [William D. Mensch, Jr.](http://www.westerndesigncenter.com/wdc/WDC_Founder.cfm) (a member of the design team led by [Chuck Peddle](http://en.wikipedia.org/wiki/Chuck_Peddle) that designed the NMOS 6502 for MOS Technology), to fix a number of design flaws in the MOS Technology MOS6502. In the process of correcting those design flaws, WDC added several addressing modes, and several new instructions. The new addressing modes made the instruction set more regular, and the instructions added plugged several holes in the original processor's instruction set.

Neil Parker provides a color-coded [decode](http://axis.llx.com/~nparker/a2/opcodes.html) of the opcode space of the 6502 (and related processors). The information provided on Neil's site also provides a historical perspective on the evolution of the 6502 instruction set. There are many derivatives of the 6502, many of which are derived under license from WDC. There are many other references on the instruction set of the 6502 family of microprocessors, but Neil Parker's site and the forum at [6502.org](http:forum.6502.org) provide some of the most reliable sources of information.

According to [Garth Wilson](http://wilsonminesco.com/) of [6502.org](http://forum.6502.org), WDC has been shipping its 65C02s with an instruction repertoire that includes the six additional instructions added in the W65C02S since before [2000](http://forum.6502.org/viewtopic.php?f=2&t=761&p=4782&hilit=2000#p4782). Thus, the currently accepted instruction set of the 65C02 is that of the W65C02S. _(Note that 6502.org user [**kc5tja**](http://forum.6502.org/viewtopic.php?f=2&t=761) has called attention to the fact that the WDC W65C816 microprocessor, even when operating in the W65C02-compatibility mode, does not include the four Rockwell bit manipulation instructions. This lends credence to the statement that WDC's original W65C02 did not include the WAI, STP, and the four Rockwell instructions (RMBx/SMBx zp; and BBRx/BBSx zp,rel) in its instruction repertoire when it was originally released.)_

##M65C02 Instruction Timing

The following figures provide the instruction timing of the M65C02 soft-processor. The basic timing is set by the core's microprogram (discussed in a following section) and the built-in microcycle length controller. The number of processor cycles that comprise a microcycle has been tied to the external memory interface of the M65C02 soft-processor. The instruction timing values provided in the following figures are based on a memory cycle time, and not the operating frequency of the core.

In the following subsections, the instruction timing of the M65C02 core is provided. The instruction timing of the M65C02 is compared to the instruction timing of a standard W65C02. Instruction timing for a standard 65C02 is assumed to be defined by the instruction timing values found in: "Programming the 65816, Including the 6502, 65C02 and 65802", David Eyes and Ron Lichty (1992), The Western Design Center, Inc., 2007, Mesa, Az, www.westerndesigncenter.com. Additional instruction timing values were taken from the A65 Assembler listing. The A65 Assembler is available for free. Frank Kingswood is the author/developer of the A65 Assembler.

In the following figures, the instructions and addressing modes specific to the original 6502 are shown in a black font. Instructions and/or addressing modes added in the original WDC 65C02 are shown in a red font. Instructions and/or addressing modes added by Rockwell in the R65C02 or WDC in the W65C02S are shown in a blue font. Furthermore, the timing for 65C02 processors are shown enclosed in brackets, i.e. "[" and "]", to signal that if a conditional branch is taken, then an extra cycle is required. In addition, values enclosed in parentheses, i.e. "(" and ")", indicate that an extra cycle is required because a page boundary was crossed. Note: all instruction timing for the M65C02 core is fixed in length. Conditional or unconditional branch instructions all execute in 2 cycles. Further, Read-Modify-Write instructions on the M65C02 do not require a dummy cycle between operand read and write back. The M65C02 core also does not require additional cycles to pre-increment the stack pointer before popping values from the stack into one of the four registers: A, X, Y, P.

###Implicit and Accumulator Addressing Mode Instruction Timing

The following figure defines the instruction timing for all implicit and accumulator addressing mode instructions.

###Figure 1 - Implicit and Accumulator Addressing Mode Instruction Timing

![Implicit and Accumulator Addressing Mode Instruction Timing](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_Implicit_Accumulator_Cycles.JPG)

###Flow Control and Immediate Addressing Mode Instruction Timing

The following figure defines the instruction timing for all program flow control instructions and immediate operand addressing mode instructions. Note: the M65C02 core executes the BRK instruction in a manner consistent with standard 6502 processors. Thus, the byte following the BRK instruction is treated as an immediate operand by the M65C02 core. Most 6502 assemblers do not require that an operand be specified when they encounter a BRK opcode. Thus, most assemblers generate a single byte output when a BRK opcode is specified.

A standard 65C02 requires an extra cycle when a branch is taken, while the M65C02 executes all branches in two cycles. Additional address computation logic is used to fix the number of memory cycles required for a branch. The M65C02 core also needs fewer memory cycles to perform subroutine calls, returns from subroutines and interrupt service routines, and indirect or indexed indirect jumps.

####Figure 2 - Flow Control and Immediate Addressing Mode Instruction Timing

![Flow Control and Immediate Addressing Mode Instruction Timing](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_FlowControl_Immediate_Cycles.JPG)

###ZP, ZP,X and ZP,Y Addressing Mode Instruction Timing

The following figure defines the instruction timing for zero page direct and zero page indexed direct addressing modes. The M65C02 requires one cycle less than a standard 65C02 for the zp,X and zp,Y addressing modes.

####Figure 3 - ZP, ZP,X and ZP,Y Addressing Mode Instruction Timing

![ZP, ZP,X and ZP,Y Addressing Mode Instruction Timing](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_zp_zpX_Cycles.JPG)

###(ZP), (ZP, X), and (ZP),Y Addressing Mode Instruction Timing

The following figure defines the instruction timing for zero page direct and zero page indexed direct addressing modes. The M65C02 requires one cycle less than a standard 65C02 for the (zp,X) and (zp),Y addressing modes.

####Figure 4 - (ZP), (ZP, X), and (ZP),Y Addressing Mode Instruction Timing

![(ZP), (ZP, X), and (ZP),Y Addressing Mode Instruction Timing](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_zpI_zpXI_zpIY_Cycles.JPG)

###Abs, Abs,X and Abs,Y Addressing Mode Instruction Timing

The following figure defines the instruction timing for the absolute and indexed absolute addressing modes. The M65C02 and the 65C02 instruction timing are essentially the same for these three addressing modes. Only when the indexed absolute modes cross a page boundary does the 65C02 require an additional memory cycle. The overall effect of this additional cycle is generally minor.

####Figure 5 - Abs, Abs,X and Abs,Y Addressing Mode Instruction Timing

![Abs, Abs,X and Abs,Y Addressing Mode Instruction Timing](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_abs_absX_absY_Cycles.JPG)

###RMW ZP, ZP,X, Abs and Abs,X Addressing Mode Instruction Timing

The following figure defines the instruction timing for Read-Modify-Write (RMW) zero page direct, indexed zero page direct, absolute, and indexed absolute addressing modes. Compared to the 65C02, the M65C02 is generally one memory cycle faster for these four addressing modes. In some cases, when the indexed absolute mode crosses a page boundary, the M65C02 is two memory cycles shorter than the 65C02.

####Figure 6 - RMW ZP, ZP,X, Abs and Abs,X Addressing Mode Instruction Timing

![RMW ZP, ZP,X, Abs and Abs,X Addressing Mode Instruction Timing](https://github.com/MorrisMA/MAM65C02-Processor-Core/raw/master/Docs/Images/M65C02_RMW_zp_zpX_abs_absX_Cycles.JPG)

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)