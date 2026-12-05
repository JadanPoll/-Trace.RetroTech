# Nintendo — architecture research

The existing reference collection contains Rodrigo Copetti's practical architecture analyses for SNES, Virtual Boy, GBA, GameCube, DS, Wii, Wii U and 3DS. Their public originals are in the [Architecture of Consoles series](https://www.copetti.org/writings/consoles/). The personal PDF copies remain where they are; only their catalog was inspected. NES, Game Boy and N64 are additional comparative directions.

| Console | Worth investigating |
|---|---|
| NES / Famicom | [NESdev](https://www.nesdev.org/wiki/Nesdev_Wiki) — CPU/PPU split, cartridge mappers, raster effects and direct composite synthesis; [PPU notes](NES.PPU.md). |
| Game Boy | [Pan Docs](https://gbdev.io/pandocs/) — LCD FIFO, banking, bus and timing behavior. |
| SNES | [fullsnes](https://problemkaputt.de/fullsnes.htm) — Mode 7 affine graphics, HDMA, cartridge coprocessors. |
| Virtual Boy | Copetti series — stereoscopic scanning LED display and moving mirror. |
| Nintendo 64 | Copetti series — RSP graphics microcode, RDP rasterization and unified memory. |
| GBA | [GBATEK](https://mgba-emu.github.io/gbatek/) · [GBA notes](GBA.md) — ARM7TDMI, tile and bitmap modes, DMA, memory timing. |
| GameCube | [Dolphin](https://github.com/dolphin-emu/dolphin) — PowerPC, Flipper, embedded framebuffer and optical drive integration. |
| Nintendo DS | GBATEK — ARM9 and ARM7 coordination, configurable VRAM, dual displays. |
| Wii | Dolphin — GameCube compatibility, I/O processor, input devices. |
| 3DS / Wii U | Copetti series — heterogeneous processors, GPU, memory and compatibility. |

## Working systems and communities

| Resource | What it enables |
|---|---|
| [mGBA](https://github.com/mgba-emu/mgba) and [suite](https://github.com/mgba-emu/suite) | Debugging and GBA behavioral tests. |
| [Tonc](https://gbadev.net/tonc/) | Executable GBA homebrew programming examples. |
| [ares](https://github.com/ares-emulator/ares) | Comparison of system timing and hardware models. |
| [NESdev](https://www.nesdev.org/wiki/Nesdev_Wiki) | Reverse-engineered PPU/APU behavior, mapper implementations and test ROMs. |
| [gbdev](https://gbdev.io/) | Game Boy documentation, toolchains and community. |

## Investigation landscape

- How can a NES cartridge extend the memory visible to a CPU without increasing its address width?
- Why can a NES register write partway down a frame create independently scrolling regions?
- How can SNES Mode 7 create a rotating floor without a general-purpose 3D graphics pipeline?
- How does a Virtual Boy turn a column of LEDs and a moving mirror into a two-dimensional image for each eye?
- What can changing N64 RSP microcode change about the graphics pipeline?
- How does a GBA move many sprites without the CPU drawing each pixel?
- Why can identical GBA instructions run at different speeds from cartridge ROM and internal RAM?
- How do two Nintendo DS CPUs share peripherals and memory without corrupting one another's work?

Begin with GBA graphics and NES PPU behavior. Use original or appropriately licensed homebrew/test programs, not commercial ROMs or proprietary BIOS images. Compare model predictions, emulator observations and hardware measurements separately.
