Overview

**Araigma** is a zero-dependency, browser-based sequencer built specifically to breathe life into the **Elektron Model:Samples**. Styled like a stitched crimson Moleskine notebook with warm ivory dot-grid paper and a black elastic band accent, it turns basic one-shot samples into evolving, hypnotic **64-step** (4-bar) sequences with real-time MIDI CC modulation.

No build steps, no servers, no installs — just open `araigma.html` and start patching.

---

## 🎛 Features

- **Full 64-Step Sequencer** — Program notes and per-step CC values across 4 bars of 16 steps for deep, evolving phrases.
- **12 Model:Samples CC Automation Lanes** — Draw, tweak, and randomize parameter-lock-style automation directly in the notebook grid.
- **Evolving Pattern Generators**
  - **Deep Rolling Bass** — Syncopated, hypnotic sub/bass grooves with subtle filter and decay movement.
  - **Hypnotic Melodic** — Interlocking melodic sequences with drifting modulation and texture.
- **Live Web MIDI Output** — Send notes and CC data directly to your Elektron Model:Samples (or any MIDI-capable synth/DAW) in real time.
- **Built-in Web Audio Preview** — Audition patterns immediately in the browser even without hardware plugged in.
- **Offline `.MID` Export** — Client-side Standard MIDI File (`.mid`) generator so you can drag patterns straight into Ableton Live, Logic, or your hardware sequencer.
- **Classic Moleskine Aesthetic** — Crimson cover, ivory dot-grid pages, tactile minimal controls, and distraction-free layout.

---

## 🚀 Getting Started

1. **Download** `araigma.html`.
2. **Open it** directly in a Web MIDI–compatible browser (**Google Chrome**, **Microsoft Edge**, or **Opera**).
3. *(Optional)* Connect your **Elektron Model:Samples** via USB and select it in the MIDI Output menu.
4. Press **Play** (or hit `Space`) to start the sequencer and audition with either the internal preview synth or your hardware.

> **Note:** Firefox and Safari do not fully support the Web MIDI API out of the box. You can still use the built-in preview synth and export `.mid` files in any modern browser.

---

## ⌨️ Controls & Shortcuts

| Action | Control |
| :--- | :--- |
| **Play / Stop** | `Space` or **Play** button |
| **Generate Pattern** | Switch between **Deep Rolling Bass** & **Hypnotic Melodic** |
| **Edit CC Lanes** | Click or drag directly across any of the 64 steps |
| **Export Sequence** | Click **Export .MID** to download a Standard MIDI File |

---

## 🔌 Model:Samples MIDI Setup

To get the most out of Araigma on hardware:

1. Connect the Model:Samples to your computer over **USB**.
2. On the Model:Samples, go to **CONFIG → MIDI → PORTS** and ensure **MIDI IN** is set to `USB` (or `MIDI+USB`).
3. Match your target track's **MIDI Channel** (`1–6` by default) to the output channel in Araigma.
4. Set **CONFIG → MIDI → SYNC** to receive **CLOCK** if you want tight external tempo sync, or match the BPM manually.

---

## 🛠 Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — 100% self-contained single file.
- **Web MIDI API** — Real-time hardware communication.
- **Web Audio API** — Built-in zero-latency preview synth.
- **Pure JS Binary Writer** — Client-side Standard MIDI File (`.mid`) export with no external libraries.

---

## 📄 License

Released under the [MIT License](LICENSE). Patch freely, make weird techno, and keep it hypnotic.
