[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)

The M65C02 core supports all of the instructions of the WDC [W65C02S](http://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf). Because the W65C02S supports all of the original 65C02's instructions, the M65C02 core is also compatible with the original WDC 65C02 processor.

Both Rockwell and Western Design Center (WDC) extended the original W65C02's instruction set with additional instructions. Rockwell added four bit instructions (RMBx/SMBx zp; and BBRx/BBSx zp,rel) to WDC's original 65C02. More recently, WDC added two instructions (Wait for Interrupt - **WAI** and Stop - **STP**) taken from its W65816/W65802 processors (plus the four Rockwell instructions). The result is the WDC W65C02S, which is also available as a synthesizable core.

WDC released the original W65C02, designed by [William D. Mensch, Jr.](http://www.westerndesigncenter.com/wdc/WDC_Founder.cfm) (a member of the design team led by [Chuck Peddle](http://en.wikipedia.org/wiki/Chuck_Peddle) that designed the NMOS 6502 for MOS Technology), to fix a number of design flaws in the MOS Technology MOS6502. In the process of correcting those design flaws, WDC added several addressing modes, and several new instructions. The new addressing modes made the instruction set more regular, and the instructions added plugged several holes in the original processor's instruction set.

Neil Parker provides a color-coded [decode](http://axis.llx.com/~nparker/a2/opcodes.html) of the opcode space of the 6502 (and related processors). The information provided on Neil's site also provides a historical perspective on the evolution of the 6502 instruction set. There are many derivatives of the 6502, many of which are derived under license from WDC. There are many other references on the instruction set of the 6502 family of microprocessors, but Neil Parker's site and the forum at [6502.org](http:forum.6502.org) provide some of most reliable sources of information.

According to [Garth Wilson](http://wilsonminesco.com/) of [6502.org](http://forum.6502.org), WDC has been shipping its 65C02s with an instruction repertoire that includes the six additional instructions added in the W65C02S since before [2000](http://forum.6502.org/viewtopic.php?f=2&t=761&p=4782&hilit=2000#p4782). Thus, the currently accepted instruction set of the 65C02 is that of the W65C02S. _(Note that 6502.org user [**kc5tja**](http://forum.6502.org/viewtopic.php?f=2&t=761) has called attention to the fact that the WDC W65C816 microprocessor, even when operating in the W65C02-compatibility mode, does not include the four Rockwell bit manipulation instructions. This lends credence to the statement that WDC's original W65C02 did not include the WAI, STP, and the four Rockwell instructions (RMBx/SMBx zp; and BBRx/BBSx zp,rel) in its instruction repertoire when it was originally released.)_

| MSN/LSN | 0x | 1x | 2x | 3x | 4x | 5x | 6x | 7x |

| x0 | BKR imm | BPL rel | JSR abs | BMI rel | RTI | BVC rel | RTS | BVS rel |

[Home](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core) 
[Previous](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/Microprogrammed-65C02-Core)
[Next](https://github.com/MorrisMA/MAM65C02-Processor-Core/wiki/M65C02-Microprogram-Architecture)