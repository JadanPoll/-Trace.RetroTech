# Floppy disks — flux, clocks and sector formats

A floppy read interface can report magnetic transition timings. Such intervals are not yet decoded bytes. A controller must recover timing, apply the encoding rules, locate synchronization and address/data marks, and check integrity. FM and MFM recording impose different constraints on clock and data transitions.

A logical disk image usually preserves decoded sector data, whereas a flux capture can preserve timing irregularities, unusual sector layouts and evidence of weak or unstable regions. Neither is necessarily a complete physical recording.

## Investigations

- Why can the same drive read disks formatted for computers with incompatible sector layouts?
- How can MFM recover timing without recording a separate clock pulse for every bit?
- Why are deliberate missing-clock patterns useful for recognizing sector boundaries?
- How does a slight change in rotational speed affect measured flux intervals?
- Why might a disk image fail to preserve behavior that a flux capture retains?

## First experiment

Obtain an appropriately licensed sample flux capture, or read a personally owned known-format disk without writing it. Use FluxEngine to decode a known track. Inspect the transition interval distribution, recovered timing and sector CRC outcomes. Compare multiple revolutions, then compare the decoded image to known contents. A successful filesystem mount does not establish fidelity of every track or timing feature.

Sources: [FluxEngine](https://github.com/davidgiven/fluxengine), [FluxEngine usage](https://github.com/davidgiven/fluxengine/blob/master/doc/using.md), [Greaseweazle](https://github.com/keirf/greaseweazle), [ECMA media standards](https://ecma-international.org/publications-and-standards/standards/), [MAME](https://github.com/mamedev/mame). No flux capture has been acquired or decoded in this initial investigation.
