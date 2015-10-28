Go [[Home]]

# Part 7 - Booting (Part 2)
Now that the memory is being mapped to specific devices, we can continue with the OpCode process. The next one we need to implement is actually pretty complicated.

### CALL (0xCD 0x95 0x00)

     call nn        CD nn nn    24 ---- call to nn, SP=SP-2, (SP)=PC, PC=nn

This instruction does exactly what it says. We should **make a method to push a ushort to the SP**.  This will decrement the SP by 2, and push the PC to the address the SP points to, then set the PC to the address you read.  Later, we'll implement RET, which will do this action in reverse effectively "returning" from the function call.  Don't forget PC should have been incremented to the next OpCode before you save it.

After this call runs, then the current PC value should be store in the HRAM and the SP should be 0xFFFC. The PC should be 0x0095.