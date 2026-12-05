# Retro technology — research landscape

The goal is to recover the engineering behind historical technologies, understand their constituent capabilities, and reproduce interesting behavior. Study the full realization, not just specifications or chronology.

| Area | Generative question | Entry point |
|---|---|---|
| Nintendo | How can a console create complex images and sound with little memory and a modest CPU? | [Nintendo](Nintendo/Research.md) |
| Storage | How can a drive recover exact digital data from imperfect optical or magnetic signals? | [Storage](Storage/Research.md) |
| Communication | How can a receiver recover color, sound, timing and symbols from a physical waveform without sharing the transmitter's clock? | [Communication](Communication/Research.md) |

## Common machinery

| Mechanism | Across the three areas |
|---|---|
| Transduction | Magnetic read heads, optical pickups, CRT and receiver electronics. |
| Timing and synchronization | Video sync and color burst, CD channel transitions, floppy flux intervals, console raster and DMA scheduling. |
| Efficient representations | Tiles/palettes, EFM and MFM channel codes, sector and cartridge address maps. |
| Feedback and robustness | Disk focus and track following, clock recovery, error correction, interference and timing margins. |
| Layered interfaces | A sector read hides physical recording; a graphics register hides a pixel pipeline; an emulator reproduces selected hardware contracts. |

## First experiments

1. Render and move a GBA sprite using actual tile, palette and OAM data in a homebrew program; inspect the hardware-facing state in mGBA.
2. Encode and decode a synthetic NTSC scanline; then reproduce the NES-specific composite artifacts using the PPU's waveform rules.
3. Recover a short CD channel-code sequence from a synthetic waveform, distinguishing coding from error correction.
4. Decode a known floppy format from recorded flux intervals using an existing decoder; preserve both the flux capture and resulting sector image.
5. Compare sequential and random read latency on a magnetic disk with read-only measurements and explicit cache controls.

All are proposed, not completed. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Begin with a surprising phenomenon or working mechanism and generalize from it. Preserve source, revision, assumptions, observations and reproducible artifacts. Source links are research entry points; no full hardware reproduction or source-code audit is claimed.
