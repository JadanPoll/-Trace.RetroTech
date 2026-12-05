# Communication — historical signal systems

Communication concerns the representation and recovery of information across a channel. Store general signal standards here and device-specific implementations in their device area.

| Direction | Questions and material |
|---|---|
| Analog television | [NTSC](NTSC.md): sync, composite encoding, chroma phase and receiver artifacts. Compare PAL and SECAM later. |
| Radio and audio | Why do AM, FM and SSB recover information differently? How does a superheterodyne receiver isolate a station? |
| Wired digital communication | How do serial links recover bit boundaries, frame data and detect corruption? Investigate RS-232, modem protocols and early network interfaces. |
| Optical communication | [Original laser JPEG experiment](Optical.LaserJPEG.md): optical transduction, ambient noise, pulse timing and packet recovery. |

General mechanisms cross storage and communication: synchronization, channel coding, modulation, equalization and error control. Link media-specific details in [Storage](../Storage/Research.md). Start with numerical NTSC synthesis and decoding, then compare with the [NES PPU](../Nintendo/NES.PPU.md). For optical experiments, use an enclosed eye-safe LED/photodiode baseline. Do not operate an exposed laser setup.
