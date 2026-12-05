# Hard disk drive — mechanics, recording and the read channel

A magnetic disk converts a logical block request into positioning, timing and signal-processing operations. Distinguish historical inductive heads and longitudinal recording from later magnetoresistive heads, perpendicular recording and more advanced channel designs.

| Subsystem | Contract |
|---|---|
| Spindle and platters | Present a particular recording region under the head. |
| Head and actuator | Write patterns, sense media changes and position the head. |
| Embedded servo | Recover positional information and correct tracking error. |
| Read channel | Condition analog signals, recover timing, detect data and support error correction. |
| Controller | Translate logical block requests, schedule access, handle cache, retries and defects. |

## Questions

- How can a disk head remain centered on a narrow track despite mechanical vibration and eccentricity?
- Why can recording transitions so closely that their waveforms overlap still yield reliable digital data using sequence detection?
- Why does sequential throughput vary across zones of a conventional rotating disk?
- Why can two reads of the same size differ greatly in latency depending on address, rotational position and cache state?
- Why can remapped logical sectors hide the physical defect from software?
- How do shingled tracks create write amplification even when logical blocks can be randomly read?

## Initial experiments

Model seek plus rotational delay separately from transfer time; compare with read-only latency measurements on a known HDD (not SSD), controlling caching, queue depth and request size. A second experiment can generate overlapping pulse shapes for a small recorded sequence and compare threshold detection with sequence detection. Use the model to understand a read-channel principle, not claim faithful reconstruction of a commercial drive.

## References

[IBM HDD vs SSD](https://www.ibm.com/think/topics/hard-disk-drive-vs-solid-state-drive_msm_moved), [Tektronix disk-drive design](https://www.tek.com/en/documents/application-note/measurement-solutions-disk-drive-design), [EDN read channel measurements](https://www.edn.com/measure-a-disk-drives-read-channel-signals/), [example magnetic servo patent](https://patents.google.com/patent/US9837110B1/en).

The patent describes one implementation, not a universal drive architecture. No destructive disassembly, firmware modification or actual measurement performed.
