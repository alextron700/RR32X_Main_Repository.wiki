The interrupt system has several channels that external devices that one can use to tell the CPU to give a device attention. 
#### 7.0 How to use interrupts
```
ANATOMY OF AN INTERRUPT CHANNEL
[IVR BANK]:[IVR BASE]
[ping][interrupted]
```
IVR BASE and BANK control where the CPU goes when ping is asserted. If an interrupt is accepted, the interrupted flag is set, stopping all interrupt channels from interrupting RR32 again until IRET. 
Interrupts cannot nest. If an interrupt happens, all state is stored off to one side, save for a few, then the IVR data is copied to the PC and program EAM
WHAT IS NOT SAVED:
- IVR registers
- Accelerator registers
- contents of memory
IVR BASE -> PC 
IVR BANK -> Program EAM
#### 7.1 How it works
Each channel has a fixed priority (Lowest ID wins) used to determine which one wins if multiple interrupts happen at once. And there are 64 such channels, so use them wisely. 
Each channel can be configured in software. At IRET, Execution returns right to where it started, as if nothing happened. At which point execution resumes as normal, and interrupts can be checked again, with all state restored.
the PC of the instruction that would have otherwise executed is what is saved. 
#### 7.2 Ping! 
Ping represents if the connected device is asserting an interrupt or not. Set it to assert an interrupt, clear it to deassert. if ping is held high through an interrupt, so long as a higher-priority interrupt doesn't come along, it will interrupt again through IRET.
#### 7.3 Interrupt Data Storage
the storage mechanism is whatever you want it to be so long as:
- it has enough capacity for all that state 
- it is not in main memory 
- Data stored survives to IRET, and is unmodified at such time. 
- Can be written to and read from at arbitrary points in time. 
- is part of the main CPU's silicon.
- cannot be accessed like a memory buffer

Note: on IRET: Be sure to clear the interrupt channel you just left, so that any stuck channels don't have us break into an infinite loop. 
Note: Should an implementation want to mask individual channels, maybe put the mask into memory.
For instance: 
M$[0] : Channels 0 - 31
M$[1] : Channels 32 - 63
Write to these two to control which channels are masked. 
Note: if you implement a SYSREQ instruction, simply have it raise an interrupt on a channel. Which one it is, is up to implementation.