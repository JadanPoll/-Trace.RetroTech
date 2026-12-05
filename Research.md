# Free-space optical image communication — research landscape

Initial survey, 2026-12-04. Existing README: transmit a JPEG via laser pulsing and investigate optical communication. Use eye-safe low-power enclosed or terminated setups; begin with an LED and photodiode, not an open laser beam.

## 1. Research, working implementations and knowledge ecosystems

| Source | What to investigate |
|---|---|
| [IEEE 802.15.7](https://standards.ieee.org/) | Optical wireless communication standards; locate the applicable revision. |
| [OpenVLC](https://www.openvlc.org/) | Open visible-light communication research platform. |
| [GNU Radio](https://www.gnuradio.org/) | Modulation, synchronization and decoding experiments. |
| [libcorrect](https://github.com/quiet/libcorrect) | Forward error correction implementation. |
| [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo) | JPEG encoding and decoding behavior. |
| [FDA laser safety](https://www.fda.gov/radiation-emitting-products/home-business-and-entertainment-products/laser-products-and-instruments) | Safety requirements and classification. |

These are research entry points, not claims that every implementation has been inspected or reproduced. Pin versions and read primary sources before relying on specific results.

## 2. Investigation possibility landscape

| Territory | Generative question |
|---|---|
| Receiver | How can a photodiode distinguish a transmitted bit from changing ambient illumination? |
| Clock recovery | How can a receiver recover byte boundaries when its oscillator drifts relative to the transmitter? |
| Image resilience | Why can one corrupt bit in a JPEG damage a much larger region than one pixel? |
| Coding | When is adding parity or retransmission more efficient than lowering the pulse rate? |
| Optics | How does small alignment drift affect received signal and packet loss in a safely enclosed link? |
| Throughput | What limits the useful image bitrate: optical bandwidth, receiver circuitry, sampling or error correction? |

## 3. First discriminating experiment

Send a short packet through an enclosed LED-to-photodiode link, then a small JPEG in framed chunks with CRC. Record bit/packet error rates versus ambient light and symbol rate; compare received bytes with the original. Only consider a compliant laser source after a documented safety assessment.

## 4. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
