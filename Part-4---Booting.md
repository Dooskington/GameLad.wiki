Go [[Home]]

# Part 4 - Booting
The Gameboy has a ROM built in that is 256 bytes long. This ROM is contains the basic initialization and Gameboy cartridge checksum.  This is a good [article](http://gbdev.gg8.se/wiki/articles/Gameboy_Bootstrap_ROM) that covers what the boot ROM does.  It goes through line by line an breaks down what each byte does.

This ROM is loaded in to memory from 0x0000 to 0x00FF and execution starts at 0x0000.  Per the [Powerup Sequence](http://problemkaputt.de/pandocs.htm#powerupsequence), after the ROM has ran and reaches the end successfully, the internal ROM is disabled and execution of the cartridge starts at 0x0100.  From this point forward 0x0000-0x00FF will no longer point to the internal boot ROM, but instead must map to the cartridge memory as shown in the [Memory Map](http://problemkaputt.de/pandocs.htm#memorymap).

What this means is that the emulator memory needs to get smarter than just an array of bytes.  You'll need a way to route memory requests to different pieces. For example:
* 0x0000=>0x00FF [During Boot] goes to internal ROM, but is hidden and maps to the cartridge after boot.
* 0x0000=>0x3FFF goes to the cartridge.
* 0x4000=>0x7FFF goes to a switchable (which means it can point to different offsets on the cartrige) bank of memory on the cartridge.
* 0x8000=>0x9FFF maps to the video RAM (used to load sprites, etc).
* 0xA000=>0xBFFF maps to external RAM that may exist on the cartridge (switchable).
* 0xC000=>0xCFFF goes to working RAM provided by the CPU/system. This is used by the game for calulations, etc.
* 0xD000=>0xDFFF goes to a switchable bank of working RAM also provided by the CPU.
* 0xE000=>0xFDFF is an echo of 0xC000->0xDDFF, but is really not ever used.
* 0xFE00=>0xFE9F is the Sprite Attribute Table (OAM), more on this later.
* 0xFEA0=>0xFEFF is not usable an can fail catastrophically if desired.
* 0xFF00=>0xFF7F is used for I/O Ports (gamepad buttons, etc).
* 0xFF80=>0xFFFE is High RAM (HRAM) provided by the CPU. It is very small, but can be accessed at times when other memory cannot. Some games may move OpCodes into here to run during this dead time.
* 0xFFFF is the Interrupt Enable Register, more on this later.

With all of this covered, we need to create a memory map unit (MMU) that maps the address to different classes that represent the various devices. And we need to load the BIOS ram into a 256 byte array chunk of memory that is used in "boot mode" to start execution. Finally, we need to create a Cartridge class that loads the game ROM into memory and is addressable via the MMU to read data from the game ROM.

Once all of this is done, we can start working on the first OpCode of the boot ROM:

    LD SP,nn (0x31)

## OpCode LD SP,nn (0x31)
This is the first Opcode of the boot ROM.  Details of this OpCode are in the [CPU Spec](http://www.myquest.nl/z80undocumented/z80cpu_um.pdf) on page 120 of the PDF.  It may look weird because it is written as "LD dd, nn". This is because "dd" represents one of the available 16 bit registers. And the bits at 4 and 5 determine which register to to access.  In the case of SP, then the 4th and 5th bits are both one giving the binary value of 0011 0001 or 0x31 in hex. So this is written as LD SP,nn.  The description explains: "_The 2-byte integer nn is loaded to the dd register pair..._"  This means, the next two bytes in memory are read (**don't forget to advance the PC by 2 when doing this!**) and the SP (Stack Pointer) register is then set to this value.  In other words, load (LD) into the Stack Pointer (SP) the 2 byte value (nn).  If you look at the first 3 bytes of the BIOS.bin, you will see:

    0x31 0xFE 0xFF
    or
    LD SP, 0xFFFE

This effectively sets the stack pointer to the correct space near the end of the memory map.  You may have noticed that the bytes were read backwards. The least significant byte is read first, then the most significant byte.  Again, the documentation states: "_The first n operand after the OpCode is the low order byte._"  This is referred to as [Little Endian](https://en.wikipedia.org/wiki/Endianness).

There will be a lot of OpCodes that do identical actions, but to different registers. LD dd,nn is one of them.  This means, you can probably write one function that handles all of these cases.  And all you need to do is determine which register needs to be updated and then update the correct value.  The alternative, is to implement a separate function for each OpCode like LD SP,nn and LD BC, nn and LD DE, nn and LD HL, nn.  Either way will work fine, but think about this as you move forward as possible code optimization.

Finally, you need to remember to add the appropriate number of cycles.  This data can be found at [CPU Instruction Set](http://problemkaputt.de/pandocs.htm#cpuinstructionset).  In this case they refer to the instruction as "_LD r,n_" and it costs 8 cycles.

So, if you have loaded the boot ROM, and implemented this OpCode correctly. Then, after executing this one OpCode, the registers should be:

    (Remember, when you read the 2 bytes for the LD SP,nn argument, you need to advance PC past these arguments)
    PC = 0x0003
    SP = 0xFFFE

And now the next OpCode in the boot ROM is: XOR A (0xAF)

## XOR A (0xAF)
Details of this OpCode are in the [CPU Spec](http://www.myquest.nl/z80undocumented/z80cpu_um.pdf) on page 174 of the PDF.  It may look weird because it is written as "XOR s". This is because "s" represents one of the available 8 bit registers (B, C, D, E, H, L, and A).  [XOR](https://en.wikipedia.org/wiki/Bitwise_operation#XOR) is an exclusive OR. And all actions done with this OpCode work against the accumulator register and the results are stored in the accumulator. When you XOR anything with itself, it will result in a zero value. This is the easiest way to set the A register to zero!

Don't forget to increment the PC and add 4 cycles!

And now the next OpCode in the boot ROM is: LD HL,nn (0x21 0xFF 0x9F) or LD HL, 0x9FFF

## LD HL, nn (0x21)
This one is exactly like LD SP, nn except it loads the value into HL! Easy!

## LDD (HL), A (0x32)
The next OpCode is 0x32... but what is that? Well, this is where we must be careful. There are differences between the Gameboy CPU and the real Z80. This is one of them. You can refer to [CPU Comparison With Z80](http://problemkaputt.de/pandocs.htm#cpucomparisionwithz80).  And you can see that the 0x32 OpCode is "moved".

    0x32      LD   (nn),A     LDD  (HL),A

This means that 0x32 was LD (nn),A and is now LDD (HL),A.  The difference is subtle and there is also those confusing ()'s around the HL! What do those mean?! Help! Look at the Z80 PDF on page 149.  This even provides an example.  In English, load (LD) the byte in the accumulator (A) register into the address pointed to by the HL register, then the second D indicates it should decrement the HL register.  For example:

    A  = 0x00
    HL = 0x9FFF
    Run: LDD (HL), A
    HL = 0x9FFE
    m_memory[0x9FFF] = 0x00 (the value from A)

This is setting up to fill the memory from 0x9FFF to 0x8000 with 0x00. This just happens to be the VRAM (video RAM).  Don't forget that the PC will be incremented by 1 and the cycles go up by 8 cycles.