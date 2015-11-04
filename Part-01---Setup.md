Go [[Home]]

# Part 01 - Setup
**How long is one frame on the Gameboy?** If you look in the link above and find the "[Game Boy Technical Data](http://problemkaputt.de/pandocs.htm#gameboytechnicaldata)" section, you will see that vertical sync is 59.73 Hz. This means, we need to render about 60 frames per second.

**How may cycles does the Gameboy CPU process in one frame?** If you look in the link above and find the "[LCD Status Register](http://problemkaputt.de/pandocs.htm#lcdstatusregister)" section, you will see that a complete screen refresh occurs every 70,244 clock cycles.  The CPU should continue processing OpCodes until it meet or exceeds 70,244 clock cycles and then return to allow the emulator to refresh the screen.