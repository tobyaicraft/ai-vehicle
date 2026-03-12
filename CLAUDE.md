# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Embedded firmware for **Infineon AURIX TC275** (SAK-TC275TP-64F200W DB) on the **TC275 Lite Kit V1.1**. TriCore multi-core MCU with 3 CPUs (2x TC1.6P + 1x TC1.6E) running at 200MHz. Written in C using the Infineon iLLD (Low-Level Driver) library.

## Build System

- **IDE:** AURIX Development Studio (Eclipse-based, CDT managed build)
- **Compiler:** TASKING TriCore C/C++ Compiler (`cctc`)
- **Configurations:** `TriCore Debug (TASKING)` and `TriCore Release (TASKING)`
- **Build output:** `TriCore Debug (TASKING)/ai-vehicle.elf` and `.hex`
- **Linker script:** `Lcf_Tasking_Tricore_Tc.lsl`

Building is done through the Eclipse IDE (Project > Build). The Makefiles in `TriCore Debug (TASKING)/` are auto-generated — do not edit them manually.

## Architecture

### Multi-Core Entry Points

Each CPU core has its own main file:
- `Cpu0_Main.c` — Core 0 (primary), disables watchdogs, enables interrupts, synchronizes cores
- `Cpu1_Main.c` — Core 1
- `Cpu2_Main.c` — Core 2

All cores synchronize startup via a shared `cpuSyncEvent` variable before entering their main loops.

### Key Configuration

- `Configurations/Ifx_Cfg.h` — Project-wide config (crystal freq 20MHz, PLL target 200MHz)
- Compiler define: `__CPU__=tc27xd`

### Memory Layout (from linker script)

- DSPR per core: 112KB (CPU0), 120KB (CPU1/CPU2) — local fast RAM
- Stack: 2KB user + 1KB interrupt per core; Heap: 4KB per core
- CSA: 8KB per core
- Default host CPU for global variables: CPU1
- PFlash: 4MB, DFlash: 384KB, LMU SRAM: 32KB

### Libraries

- `Libraries/iLLD/TC27D/` — Infineon Low-Level Drivers (35+ peripheral modules: Asclin, Multican, Port, Vadc, Gtm, Stm, Qspi, I2c, Eth, Flash, Dma, etc.)
- `Libraries/Infra/` — Platform abstraction, compiler-specific headers, SFR register definitions (`_Reg/`)
- `Libraries/Service/` — Standard interfaces, system services (BSP, math, time utilities)

### iLLD Naming Conventions

- `Ifx[Module].h` — Driver API (e.g., `IfxPort.h`, `IfxCpu.h`)
- `Ifx[Module]_reg.h` — Register definitions
- `Ifx[Module]_bf.h` — Bit field definitions
- Each module typically has `Std/` (standard driver) and optionally `SpecialFunc/` subdirectories

## Hardware Pins

| Function | Pin | Notes |
|----------|-----|-------|
| LED1 | P00.5 | Green, low-active |
| LED2 | P00.6 | Green, low-active |
| Button1 | P00.7 | Low-active |
| Potentiometer | AN0 | 10kOhm |
| CAN TX/RX | P00.0/P00.1 | |
| Serial (ASCLIN0) | P14.0/P14.1 | |

## Debugging

Uses IFX_DAS (Infineon Debug Access System) over USB. Debug entry point is `core0_main`. Launch config: `ai-vehicle TriCore Debug (TASKING).launch`.

## Important Constraints

- TASKING compiler has specific pragmas/attributes — not GCC-compatible
- Memory-constrained: be mindful of stack and DSPR allocation per core
- iLLD library files should not be modified — add application code in the project root or new application directories
- `Libraries/pinmapper.pincfg` is for the TASKING Pin Mapper tool
