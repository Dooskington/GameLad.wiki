Go [[Home]]

# Part 02 - The CPU
A CPU is the brain of the emulator.  It is responsible for tracking the state of memory, registers and executing code.  [CPU Register and Flags](http://problemkaputt.de/pandocs.htm#cpuregistersandflags) are fundamental. They are accessed often and change regularly.  The first part of CPU implementation is getting the registers and flags setup.

[CPU Specifications PDF](http://www.myquest.nl/z80undocumented/z80cpu_um.pdf) - This contains more details than we need to implement, but contains VERY detailed description of everything related to the CPU.  If you go to page 22 of the PDF you will see details on these registers.  All page numbers in PDF are the GOTO page, not the page printed on the sheet.

## Registers
There are 6 registers on the Gameboy CPU.  Each is 16 bits and most can be accessed by the HIGH and LOW bits.
* AF: Accumulator and Flags
* BC: General purpose
* DE: General purpose
* HL: General purpose
* SP: Stack pointer
* PC: Program counter

All 8 bit arithmetic output is stored in the accumulator (A). This is often used for small values because it takes less CPU cycles.

Flags store state of the last operation such as CARRY, ZERO, ADD, SUBTRACT.  These are detailed in the PDF on page 94.  For now, we'll start by setting the initial PC as per the info at [Powerup Sequence](http://problemkaputt.de/pandocs.htm#powerupsequence).  It says it will start by running the first instruction at 0x0000.  Eventually this will be a hidden chuck of BIOS memory that is 256 bytes long.  For now, just create a 64k (0xFFFF) byte array that will act as the memory.  Be sure to initialize this memory to all zeros.
