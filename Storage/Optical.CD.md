# Compact disc — from microscopic marks to exact bytes

A pressed CD uses a spiral track of pits and lands. The optical pickup senses reflected light changes; the receiver interprets transitions and recovers timing. Pits are not simply binary ones and lands zeros. Distinguish pressed CD, dye-based CD-R and phase-change CD-RW.

## Read path

1. Focus and tracking loops keep the optical spot on the track; spindle control determines traversal speed.
2. The optical pickup and analog electronics recover a channel signal.
3. Timing recovery and detection turn transitions into channel bits.
4. Eight-to-fourteen modulation (EFM) maps data symbols into constrained channel patterns; merging bits connect symbols while controlling transition intervals and low-frequency content.
5. Cross-interleaved Reed–Solomon coding (CIRC) corrects errors and distributes bursts across codewords.
6. CD audio and CD-ROM diverge in how the recovered data is interpreted; CD-ROM adds sector-level structure and, for applicable modes, further error detection/correction.
7. A filesystem such as ISO 9660 is yet another layer, not the optical recording format.

## Questions worth investigating

| Question | First experiment |
|---|---|
| Why would a CD player lose timing if arbitrary unencoded data were recorded directly? | Compare transition gaps in raw data and EFM-coded symbols. |
| How can scratches damage a continuous portion of a track without destroying consecutive audio samples? | Simulate a burst through an explicitly modeled interleaver and compare correction to a non-interleaved code. |
| Why does a CD-ROM Mode 1 sector expose 2048 user bytes rather than all 2352 main-channel bytes? | Parse a known raw sector, locate header, data and integrity fields against ECMA-130. |
| Why does a CD rotate more slowly toward its outer edge under constant-linear-velocity operation? | Model track radius, linear speed and angular speed. |
| Why can a drive return bytes but not the original optical waveform? | Compare sector-level interfaces, raw sector capture and actual channel measurements. |

## References

- [ECMA-130](https://ecma-international.org/publications-and-standards/standards/ecma-130/) — read-only optical disk interchange, physical and coding specifications.
- [ECMA-119](https://ecma-international.org/publications-and-standards/standards/ecma-119/) — volume/file structure.
- [EFM original paper, 1982](https://aes.org/publications/elibrary-page/?id=3409) — coding rationale.
- [Kees Immink interview, IEEE Spectrum](https://spectrum.ieee.org/kees-immink-the-man-who-put-compact-discs-on-track) — engineering history.
- [Philips/Sony development history](https://www.dutchaudioclassics.nl/the-emergence-of-the-compact-disc/) — design choices.

Start with numerical encoding/decoding; full CIRC and exact frame layout require the applicable specification. No measured pickup data or implemented decoder yet.
