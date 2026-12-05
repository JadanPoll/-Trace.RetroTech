# Storage — physical recording and retrieval

| Family | Physical mechanism | Start here |
|---|---|---|
| Optical | Reflected light, recording marks, tracking and focus | [CD](Optical.CD.md); later DVD, LaserDisc, magneto-optical media. |
| Magnetic rigid disk | Magnetized media, read/write heads, actuator and servo | [HDD](Magnetic.HDD.md) |
| Magnetic flexible disk | Flux transitions, rotating track and sector formatting | [Floppy](Magnetic.Floppy.md) |
| Magnetic tape | Sequential recording, head geometry, transport and error correction | [IBM research](https://research.ibm.com/publications/201-gbinlesssupgreater2lesssupgreater-recording-areal-density-on-sputtered-magnetic-tape); later cassette, DAT, VHS and data tape. |
| Solid state and historical memory | ROM, EEPROM, flash, magnetic core and charge-based storage | Later comparative study; distinguish volatile and nonvolatile mechanisms. |

## Research resources

| Source | Value |
|---|---|
| [ECMA-130](https://ecma-international.org/publications-and-standards/standards/ecma-130/) | CD-ROM physical and channel format. |
| [ECMA-119](https://ecma-international.org/publications-and-standards/standards/ecma-119/) | CD-ROM volume and file organization, separate from recording. |
| [ECMA standards](https://ecma-international.org/publications-and-standards/standards/) | Original media interchange specifications for floppy, tape and optical formats. |
| [FluxEngine](https://github.com/davidgiven/fluxengine) | Reading flux intervals and decoding multiple floppy formats. |
| [Greaseweazle](https://github.com/keirf/greaseweazle) | Accessible raw floppy flux capture. |
| [Tektronix disk drive design](https://www.tek.com/en/documents/application-note/measurement-solutions-disk-drive-design) | Instrumentation across media, heads, read channel, servo and controller. |
| [MAME](https://github.com/mamedev/mame) | Historical controller and drive models; inspect individual device implementations. |

## Questions

How can the same physical disk contain incompatible sector formats? How does a receiver recover symbol timing from transitions when the spindle speed varies? What is lost when a raw flux capture is converted into a sector image? Why can a scratched CD still yield exact bytes? Why do heads follow tracks instead of simply moving to a fixed radius? Where does error correction end and physical read retries begin?

Start with a CD coding experiment and a floppy flux decoder, then move toward actual read-channel traces and non-destructive drive measurement. Do not open a powered laser pickup or an operating hard drive. No experiments completed yet.
