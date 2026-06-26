STM32N6 (16nm FinFET) SRAM Interfacing Project

This repository documents the baseline setup and direct hardware verification of the internal SRAM on the STM32N657XDH3Q MCU.

1. How the Board is Interfaced
To establish direct communication with the raw 16nm silicon, the following hardware and software configuration was implemented:
Physical Connection: Connected a high-power USB-C cable to the CN10 (ST-LINK V3 Debug Port) of the board.
Hardware Bypassing (Security Overrides): Configured the physical board jumpers to force the chip into an open state, bypassing secure execution locks:
  - JP1 (BOOT0): Connected to `1` (VDD) to cycle out of internal boot loops.
  - JP2 (BOOT1): Set to handle a developmental reset state.
- Software Config: Configured STM32CubeIDE's GDB Debugger to use Connect under reset mode. This halts Cortex-M55 core on the very first line of physical code execution before any operating system layer can mask the memory.

2. Accessing the 16nm SRAM Content
The internal contiguous high-speed SRAM is mapped explicitly to physical address block `0x24000000`. 

Using the bare-metal code in this repository, a distinct memory pointer was created to write data straight to the raw hardware cells:
```c
volatile uint32_t *sram_ptr = (volatile uint32_t *)0x24000000;
*sram_ptr = 0xCAFEBABE; // Or any target data signature
```

Visual Verification
When compiling this project and launching the debug tunnel over the ST-LINK V3 link, the live, physical transistor layout responds instantly. 
Opening the Memory Monitor View at address `0x24000000` confirms the exact target hexadecimal value is successfully stored in the 16nm silicon.
