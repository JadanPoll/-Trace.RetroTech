# NTSC — analog composite color television

NTSC color television is an analog communication standard. The composite baseband signal conveys picture brightness, chroma and raster synchronization; broadcast RF modulation is a separate transmission layer. Audio is not encoded in the ordinary composite-video wire.

## How a receiver recovers a picture

- Horizontal and vertical sync identify raster timing. Blanking provides intervals outside active picture.
- Luminance carries brightness-related information compatible with monochrome reception.
- Chrominance modulates a color subcarrier near 3.58 MHz in conventional system M/NTSC. A receiver recovers a phase reference from color burst and demodulates color components.
- Luma and chroma occupy overlapping spectral regions; filtering and timing determine how well they are separated.
- Conventional broadcast NTSC uses approximately 59.94 interlaced fields per second (29.97 frames/s). Historical consoles can produce nonstandard progressive-like timings; do not assume a console matches broadcast interlace.

## Generative questions

| Question | Experiment |
|---|---|
| How can a black-and-white TV display a color broadcast without understanding its chroma? | Filter a synthetic color signal to recover brightness. |
| How can the phase of a subcarrier distinguish hues? | Change the phase of a chroma waveform relative to a fixed burst and demodulate. |
| Why can an alternating black-and-white pattern generate false color? | Compare luma/chroma separation with a simple low-pass and a line-based method. |
| Why does phase distortion change hue? | Introduce controlled phase error at the receiver, compare output colors. |
| How can a television know when a line starts without a shared digital clock? | Recover timing from sync edges under additive noise and timing jitter. |
| What does RF modulation add beyond composite video? | Compare the baseband model with a separately modeled RF channel and demodulator. |

## First model

Generate a single synthetic line with sync, blanking, burst and several active color segments. Inspect the sampled waveform; recover line boundaries, burst phase and luma/chroma components. Compare expected and decoded colors. Then implement the specific [NES PPU waveform](../Nintendo/NES.PPU.md) and study its artifacts. Separate the generic encoder, receiver and console-specific generator. Exact voltages, timing and matrices should come from an applicable standard; the first model is not yet an electrically compliant transmitter.

## References

- [ITU-R BT.470 conventional analogue television systems](https://www.itu.int/rec/R-REC-BT.470) — standards family and system differences.
- [SMPTE standards](https://www.smpte.org/standards) — locate applicable composite NTSC specification, including ST 170.
- [NESdev NTSC video](https://www.nesdev.org/wiki/NTSC_video) — concrete historical digital-to-composite implementation.
- [NESdev PAL video](https://www.nesdev.org/wiki/PAL_video) — comparison with different phase behavior.

No signal generation, capture or decoder validation completed yet.
