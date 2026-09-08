# Supported Radios

Lyra speaks both **HPSDR Protocol 1** and **HPSDR Protocol 2** natively. Today
that means the **Hermes Lite 2 family** (Protocol 1) and the **BrickSDR2**
(Protocol 2); the architecture is built to grow to other HPSDR hardware as
testers come on board.

> **Legend:** ✅ supported today · 🚧 in progress · 🗺️ planned

## Currently supported ✅

| Radio | Protocol | Notes |
|---|---|---|
| **Hermes Lite 2 (HL2)** | P1 | ✅ Full RX + TX. Audio to/from the PC (see [First Voice Setup](First-Voice-Setup)). |
| **Hermes Lite 2+ (HL2+, AK4951 codec)** | P1 | ✅ Full RX + TX. Adds the on-board **mic + headphone jacks** — plug a headset straight into the radio, no PC audio setup needed. |
| **BrickSDR2** | P2 | ✅ Full RX + TX (SSB on-air confirmed). Drives the radio over **HPSDR Protocol 2** — pick it when adding the rig; use a **PC mic (VAC)** or **TCI** as the audio source if the rig has no mic jack (see [First Voice Setup](First-Voice-Setup)). |

All connect over a **wired Ethernet** link and are found automatically by
Lyra's discovery (or **Add by IP** for a fixed address / different subnet).

### Which one do I have?

Look at the radio: if it has a **MIC jack and a headphone jack on the box**,
it's an **HL2+ (AK4951)**. If it only has network + power + antenna, it's a
**standard HL2**. Both work great — the "+" just lets you keep all the audio on
the radio instead of the PC.

## Planned 🗺️

| Radio / family | Protocol | Status |
|---|---|---|
| **ANAN family** (G2, G2-1K, 7000DLE, 8000, …) | HPSDR **Protocol 2** | 🗺️ Planned — the P2 wire layer is live (BrickSDR2 runs on it); per-model ANAN support is roadmap work and needs a **tester with the hardware**. |
| Other **HPSDR Protocol-1** boards | Protocol 1 | 🗺️ Planned — the transmit wire layer already has non-HL2 branches; bringing them live needs a **tester with the hardware**. |

If you'd like to help test Lyra on a non-HL2 HPSDR radio, please
**[open an issue](https://github.com/N8SDR1/Lyra-SDR-cpp/issues)** — tester
hardware is exactly what unblocks this.

---

**See also:** [PC Requirements](PC-Requirements) · [Feature Status](Feature-Status) · [Roadmap](Roadmap)
