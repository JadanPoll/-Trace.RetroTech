# NES PPU — specialized rendering and composite output

The NTSC NES PPU generates a composite waveform directly, rather than starting from an ordinary RGB framebuffer. Its palette, phase patterns, pixel timing and emphasis bits determine the analog output. The receiver's decoding method affects the observed colors.

General television encoding belongs in [Communication/NTSC.md](../Communication/NTSC.md); this note concerns the PPU implementation.

| Investigation | Evidence to recover |
|---|---|
| How can a register write halfway down the screen change scrolling? | PPU fetch sequence, scroll registers and CPU/PPU clock relationship. |
| Why does a NES palette color vary across composite decoders? | PPU waveform and receiver filters, not just an RGB lookup table. |
| How can alternating pixel patterns produce a new visible color? | Relative pixel/subcarrier phase and luma/chroma interference. |
| How can the emphasis bits change colors without an RGB multiplier? | PPU-specific output-level modification. |
| Why does the PAL PPU need a different decoder model? | Compare color phase, timing and variant-specific behavior. |

First experiment: generate documented waveform segments from a controlled palette-index sequence; feed them into the general decoder from the NTSC investigation. Compare solid colors, edges and alternating patterns. Save samples and decoded outputs. Compare with an established emulator or measurement before making claims about physical TVs.

Sources: [NESdev NTSC video](https://www.nesdev.org/wiki/NTSC_video), [PPU reference](https://www.nesdev.org/wiki/PPU_programmer_reference), [PPU variants](https://www.nesdev.org/wiki/PPU_variants), [PPU rendering](https://www.nesdev.org/wiki/PPU_rendering), [PAL video](https://www.nesdev.org/wiki/PAL_video).
