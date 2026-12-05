# Game Boy Advance — from code to pixels

Sources: [Copetti architecture](https://www.copetti.org/writings/consoles/game-boy-advance/), [GBATEK](https://mgba-emu.github.io/gbatek/), [Tonc](https://gbadev.net/tonc/), [mGBA](https://github.com/mgba-emu/mgba).

A roughly 16.78 MHz ARM7TDMI CPU orchestrates dedicated graphics, audio, timers and DMA. The 240 × 160 display does not require the CPU to draw every pixel in tile-based modes.

| Region | Base address | Function |
|---|---|---|
| IWRAM | 0x03000000 | 32 KiB internal work RAM, 32-bit bus. |
| EWRAM | 0x02000000 | 256 KiB external work RAM, 16-bit bus. |
| I/O | 0x04000000 | Memory-mapped hardware registers. |
| Palette | 0x05000000 | Background and object color data. |
| VRAM | 0x06000000 | 96 KiB; tile/map/bitmap allocation depends on video mode. |
| OAM | 0x07000000 | Sprite position, tile indices, attributes and affine parameters. |
| Game Pak | 0x08000000 | Cartridge ROM regions and wait-state settings. |

These are bases, not full maps. Consult GBATEK for mirrors, access widths and restrictions.

An 8 × 8 4-bpp tile occupies 32 bytes; a 240 × 160 16-bit bitmap occupies 76,800 bytes. Reusing tiles and storing attributes separately can reduce work and storage, but bitmap modes allow arbitrary per-pixel changes. The display engine handles composition. DMA eliminates per-element CPU copying instructions but consumes bus cycles.

| Investigation | Experiment |
|---|---|
| Why can a sprite move without changing its pixel data? | Change only OAM position and inspect VRAM/palette before and after. |
| How can the same tile appear in different colors? | Render one 4-bpp tile with different palette banks. |
| How can a background rotate without rewriting every pixel? | Change affine registers and compare against a software transform. |
| Why can a crowded scanline lose objects? | Increase same-line object workload and compare actual rendering against documented limits. |
| Why does code placement affect runtime? | Time identical code in IWRAM and cartridge ROM, controlling ARM/Thumb, wait states and compiler settings. |
| How does a game keep audio playing while drawing? | Trace timer-driven Direct Sound FIFO playback and DMA refill. |

No homebrew build or hardware test has yet been performed.
