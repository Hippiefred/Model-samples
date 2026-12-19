<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Araigma — Model:Samples Web MIDI Generator</title>
<style>
  :root {
    --desk: #2a2421;
    --cover: #9e1f24;
    --cover-dark: #7d161a;
    --cover-light: #b62b30;
    --paper: #f6f1e3;
    --paper-alt: #efe8d5;
    --paper-edge: #dfd6be;
    --ink: #2b2623;
    --ink-muted: #6e655c;
    --ink-faint: #b8af9e;
    --red-ink: #b02a2e;
    --blue-ink: #2a4d69;
    --elastic: #1c1a19;
    --dot: rgba(43, 38, 35, 0.16);
    --font-serif: Georgia, "Times New Roman", serif;
    --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    --font-mono: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, Courier, monospace;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  html, body {
    min-height: 100%;
    background:
      radial-gradient(circle at 20% 10%, #3a312d 0%, var(--desk) 55%, #1d1816 100%);
    color: var(--ink);
    font-family: var(--font-sans);
    -webkit-font-smoothing: antialiased;
    padding: 18px 12px 36px;
  }

  /* Red Moleskine Cover */
  .moleskine-wrapper {
    max-width: 1180px;
    margin: 0 auto;
    position: relative;
    background: linear-gradient(145deg, var(--cover-light) 0%, var(--cover) 35%, var(--cover-dark) 100%);
    border-radius: 14px 22px 22px 14px;
    padding: 14px 36px 14px 20px;
    box-shadow:
      0 24px 60px rgba(0, 0, 0, 0.55),
      0 6px 18px rgba(0, 0, 0, 0.4),
      inset 0 1px 1px rgba(255, 255, 255, 0.18),
      inset -2px 0 6px rgba(0, 0, 0, 0.28);
  }

  /* Stitched leather border */
  .moleskine-wrapper::before {
    content: "";
    position: absolute;
    inset: 6px 26px 6px 8px;
    border: 1px dashed rgba(255, 230, 220, 0.22);
    border-radius: 10px 16px 16px 10px;
    pointer-events: none;
  }

  /* Spine crease on the left */
  .moleskine-wrapper::after {
    content: "";
    position: absolute;
    top: 0;
    bottom: 0;
    left: 16px;
    width: 3px;
    background: linear-gradient(90deg, rgba(0,0,0,0.35), rgba(255,255,255,0.08), rgba(0,0,0,0.18));
    pointer-events: none;
  }

  /* Iconic vertical black elastic band */
  .elastic-band {
    position: absolute;
    top: -4px;
    bottom: -4px;
    right: 16px;
    width: 14px;
    background: linear-gradient(90deg, #12100f 0%, #2a2624 45%, #161413 100%);
    border-radius: 3px;
    box-shadow:
      -2px 0 6px rgba(0, 0, 0, 0.45),
      2px 0 4px rgba(0, 0, 0, 0.35),
      inset 0 0 2px rgba(255,255,255,0.08);
    z-index: 10;
  }

  /* Subtle ribbon bookmark */
  .ribbon-bookmark {
    position: absolute;
    top: 0;
    right: 68px;
    width: 14px;
    height: 36px;
    background: linear-gradient(180deg, #751216 0%, #a61e24 100%);
    box-shadow: 0 2px 5px rgba(0,0,0,0.3);
    clip-path: polygon(0 0, 100% 0, 100% 100%, 50% 80%, 0 100%);
    z-index: 5;
  }

  /* Ivory Dot-Grid Notebook Page */
  .page {
    background-color: var(--paper);
    background-image: radial-gradient(var(--dot) 1.05px, transparent 1.05px);
    background-size: 16px 16px;
    border-radius: 6px 14px 14px 6px;
    padding: 20px 22px 14px;
    box-shadow:
      inset 6px 0 14px rgba(80, 62, 40, 0.14),
      0 2px 8px rgba(0, 0, 0, 0.25),
      4px 0 0 var(--paper-edge),
      7px 0 0 #d5cbb1;
    position: relative;
    overflow: hidden;
  }

  /* Header / Title Stamp */
  .header {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-end;
    justify-content: space-between;
    gap: 14px;
    padding-bottom: 14px;
    border-bottom: 1.5px solid rgba(43, 38, 35, 0.2);
    margin-bottom: 16px;
  }

  .brand {
    display: flex;
    align-items: baseline;
    gap: 12px;
    flex-wrap: wrap;
  }

  .title-stamp {
    font-family: var(--font-serif);
    font-size: clamp(1.85rem, 3vw, 2.4rem);
    font-weight: 700;
    letter-spacing: 0.06em;
    color: var(--ink);
    padding: 2px 12px 2px 8px;
    border: 2px solid var(--ink);
    border-radius: 4px;
    background: rgba(255, 252, 244, 0.65);
    box-shadow: 2px 2px 0 rgba(43, 38, 35, 0.14);
    text-transform: uppercase;
  }

  .subtitle {
    font-family: var(--font-mono);
    font-size: 0.78rem;
    color: var(--ink-muted);
    letter-spacing: 0.04em;
  }

  .header-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
  }

  /* Tactile Notebook Buttons */
  button, select, input[type="number"] {
    font-family: var(--font-mono);
    font-size: 0.78rem;
    color: var(--ink);
    background: rgba(255, 252, 245, 0.9);
    border: 1px solid rgba(43, 38, 35, 0.35);
    border-radius: 6px;
    padding: 6px 10px;
    transition: transform 0.06s ease, background 0.12s ease, border-color 0.12s ease, box-shadow 0.12s ease;
  }

  button {
    cursor: pointer;
    font-weight: 600;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    box-shadow: 0 1px 0 rgba(43, 38, 35, 0.18);
  }

  button:hover {
    background: #fffdf7;
    border-color: var(--ink);
  }

  button:active {
    transform: translateY(1px);
    box-shadow: none;
  }

  button.primary {
    background: var(--red-ink);
    color: #fffaf0;
    border-color: #7d1a1e;
  }

  button.primary:hover {
    background: #c43236;
  }

  button.blue {
    background: var(--blue-ink);
    color: #fffaf0;
    border-color: #1d364a;
  }

  button.blue:hover {
    background: #335d7e;
  }

  button.active {
    background: var(--ink);
    color: var(--paper);
    border-color: var(--ink);
  }

  /* Control Strips */
  .controls-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 10px;
    margin-bottom: 14px;
  }

  .panel {
    background: rgba(255, 252, 244, 0.68);
    border: 1px solid rgba(43, 38, 35, 0.18);
    border-radius: 8px;
    padding: 10px 12px;
  }

  .panel-title {
    font-family: var(--font-mono);
    font-size: 0.66rem;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: var(--ink-muted);
    margin-bottom: 8px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
  }

  .field {
    display: flex;
    flex-direction: column;
    gap: 3px;
    flex: 1;
    min-width: 78px;
  }

  .field label {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    color: var(--ink-muted);
    text-transform: uppercase;
    letter-spacing: 0.06em;
  }

  .field select, .field input[type="range"], .field input[type="number"] {
    width: 100%;
  }

  input[type="range"] {
    accent-color: var(--red-ink);
    cursor: pointer;
    height: 18px;
  }

  /* Preset Bar */
  .preset-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 14px;
    align-items: center;
    justify-content: space-between;
    padding: 9px 12px;
    background: rgba(239, 232, 213, 0.72);
    border: 1px solid rgba(43, 38, 35, 0.16);
    border-radius: 8px;
  }

  .preset-group {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    align-items: center;
  }

  /* 64-Step Overview Strip */
  .overview-wrap {
    margin-bottom: 12px;
  }

  .overview-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
    flex-wrap: wrap;
    gap: 8px;
  }

  .bar-tabs {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
  }

  .bar-tab {
    padding: 4px 10px;
    font-size: 0.72rem;
    border-radius: 5px;
  }

  .overview-strip {
    display: grid;
    grid-template-columns: repeat(64, 1fr);
    gap: 2px;
    background: rgba(43, 38, 35, 0.08);
    padding: 4px;
    border-radius: 6px;
    border: 1px solid rgba(43, 38, 35, 0.14);
  }

  .ov-cell {
    height: 16px;
    border-radius: 2px;
    background: rgba(255, 252, 245, 0.65);
    cursor: pointer;
    position: relative;
    transition: background 0.08s ease;
  }

  .ov-cell.bar-start {
    box-shadow: -1px 0 0 rgba(43, 38, 35, 0.35);
  }

  .ov-cell.active {
    background: var(--blue-ink);
  }

  .ov-cell.in-view {
    outline: 1px solid rgba(176, 42, 46, 0.35);
    outline-offset: 0;
  }

  .ov-cell.playing {
    background: var(--red-ink) !important;
    transform: scaleY(1.25);
    z-index: 2;
  }

  /* 16-Step Active Bar Note Grid */
  .sequencer-section {
    margin-bottom: 14px;
    background: rgba(255, 252, 245, 0.72);
    border: 1px solid rgba(43, 38, 35, 0.2);
    border-radius: 8px;
    padding: 12px;
    overflow-x: auto;
  }

  .step-grid {
    display: grid;
    grid-template-columns: 118px repeat(16, minmax(38px, 1fr));
    gap: 4px;
    min-width: 780px;
    align-items: stretch;
  }

  .grid-label {
    font-family: var(--font-mono);
    font-size: 0.7rem;
    font-weight: 700;
    color: var(--ink-muted);
    display: flex;
    align-items: center;
    padding-right: 6px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .step-num {
    font-family: var(--font-mono);
    font-size: 0.68rem;
    text-align: center;
    color: var(--ink-muted);
    padding: 2px 0;
    border-radius: 4px;
  }

  .step-num.beat {
    color: var(--ink);
    font-weight: 700;
    background: rgba(43, 38, 35, 0.07);
  }

  .step-num.playing {
    background: var(--red-ink);
    color: #fff;
  }

  .step-btn {
    height: 36px;
    border-radius: 5px;
    border: 1px solid rgba(43, 38, 35, 0.28);
    background: rgba(246, 241, 227, 0.85);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--font-mono);
    font-size: 0.68rem;
    font-weight: 700;
    color: var(--ink-muted);
    cursor: pointer;
    padding: 0;
    position: relative;
  }

  .step-btn.beat-start {
    border-left: 2px solid rgba(43, 38, 35, 0.45);
  }

  .step-btn.on {
    background: var(--red-ink);
    color: #fffaf0;
    border-color: #78171a;
    box-shadow: inset 0 -2px 0 rgba(0, 0, 0, 0.2);
  }

  .step-btn.playing {
    outline: 2px solid var(--blue-ink);
    outline-offset: 1px;
  }

  .vel-bar-wrap {
    height: 28px;
    background: rgba(43, 38, 35, 0.06);
    border-radius: 4px;
    position: relative;
    cursor: ns-resize;
    overflow: hidden;
    border: 1px solid rgba(43, 38, 35, 0.14);
  }

  .vel-bar {
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    background: var(--blue-ink);
    opacity: 0.82;
    pointer-events: none;
  }

  .note-select {
    font-family: var(--font-mono);
    font-size: 0.66rem;
    padding: 3px 1px;
    text-align: center;
    height: 26px;
    width: 100%;
    background: rgba(255, 252, 245, 0.95);
    border: 1px solid rgba(43, 38, 35, 0.2);
    border-radius: 4px;
  }

  /* CC Automation Lanes */
  .cc-lanes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 10px;
    margin-bottom: 14px;
  }

  .cc-card {
    background: rgba(255, 252, 245, 0.72);
    border: 1px solid rgba(43, 38, 35, 0.18);
    border-radius: 8px;
    padding: 9px 10px 8px;
    transition: opacity 0.15s ease, border-color 0.15s ease;
  }

  .cc-card.disabled {
    opacity: 0.48;
    background: rgba(239, 232, 213, 0.45);
  }

  .cc-card-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    margin-bottom: 6px;
  }

  .cc-toggle {
    display: flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    font-family: var(--font-mono);
    font-size: 0.72rem;
    font-weight: 700;
  }

  .cc-toggle input {
    accent-color: var(--red-ink);
    cursor: pointer;
  }

  .cc-badge {
    font-family: var(--font-mono);
    font-size: 0.64rem;
    color: var(--blue-ink);
    background: rgba(42, 77, 105, 0.1);
    padding: 1px 5px;
    border-radius: 4px;
    font-weight: 700;
  }

  .cc-val-readout {
    font-family: var(--font-mono);
    font-size: 0.68rem;
    color: var(--red-ink);
    font-weight: 700;
    min-width: 28px;
    text-align: right;
  }

  .cc-canvas {
    width: 100%;
    height: 46px;
    display: block;
    background:
      linear-gradient(to bottom, rgba(43,38,35,0.06) 1px, transparent 1px) 0 50% / 100% 50%,
      rgba(246, 241, 227, 0.9);
    border: 1px solid rgba(43, 38, 35, 0.16);
    border-radius: 4px;
    cursor: crosshair;
    touch-action: none;
  }

  .cc-range-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    margin-top: 6px;
    font-family: var(--font-mono);
    font-size: 0.62rem;
    color: var(--ink-muted);
  }

  .cc-range-row input[type="number"] {
    width: 48px;
    padding: 2px 4px;
    font-size: 0.66rem;
    text-align: center;
  }

  /* Bottom Status Bar */
  .status-bar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding-top: 10px;
    border-top: 1px dashed rgba(43, 38, 35, 0.28);
    font-family: var(--font-mono);
    font-size: 0.72rem;
    color: var(--ink-muted);
  }

  .status-dot {
    display: inline-block;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #a59b8c;
    margin-right: 6px;
    vertical-align: middle;
  }

  .status-dot.ok {
    background: #2f7a4b;
  }

  .status-dot.warn {
    background: var(--red-ink);
  }

  /* Toast message */
  .toast {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%) translateY(20px);
    background: var(--ink);
    color: var(--paper);
    font-family: var(--font-mono);
    font-size: 0.78rem;
    padding: 9px 16px;
    border-radius: 8px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s ease, transform 0.2s ease;
    z-index: 100;
  }

  .toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }

  @media (max-width: 680px) {
    body { padding: 10px 6px 24px; }
    .moleskine-wrapper { padding: 10px 26px 10px 12px; }
    .elastic-band { right: 10px; width: 10px; }
    .page { padding: 14px 12px 12px; }
    .overview-strip { grid-template-columns: repeat(32, 1fr); }
  }
</style>
</head>
<body>

<div class="moleskine-wrapper">
  <div class="ribbon-bookmark" aria-hidden="true"></div>
  <div class="elastic-band" aria-hidden="true"></div>

  <main class="page">
    <!-- Notebook Header -->
    <header class="header">
      <div class="brand">
        <div class="title-stamp">Araigma</div>
        <div class="subtitle">Elektron Model:Samples &middot; 64-Step Web MIDI CC &amp; Note Generator</div>
      </div>
      <div class="header-actions">
        <button id="btnPlay" class="primary" title="Play / Pause (Space)">&#9654; Play</button>
        <button id="btnStop" title="Stop &amp; Reset">&#9632; Stop</button>
        <button id="btnSynth" class="blue active" title="Toggle Built-in Preview Synth">&#128266; Preview Synth: ON</button>
        <button id="btnDownload" title="Download Standard MIDI File (.mid)">&#11015; Export .MID</button>
      </div>
    </header>

    <!-- Transport, MIDI & Scale Controls -->
    <section class="controls-grid">
      <div class="panel">
        <div class="panel-title"><span>MIDI Output</span><span id="midiReadyTag">Not initialized</span></div>
        <div class="row">
          <div class="field" style="flex: 2;">
            <label for="midiOutput">Device</label>
            <select id="midiOutput">
              <option value="">No MIDI device / Click Connect</option>
            </select>
          </div>
          <div class="field" style="max-width: 96px;">
            <label for="midiChannel">Channel</label>
            <select id="midiChannel"></select>
          </div>
          <div class="field" style="flex: 0 0 auto; align-self: flex-end;">
            <button id="btnMidiConnect" type="button">Connect</button>
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-title"><span>Clock &amp; Groove</span><span id="clockReadout">128 BPM &middot; 54%</span></div>
        <div class="row">
          <div class="field">
            <label for="bpmSlider">BPM (<span id="bpmVal">128</span>)</label>
            <input id="bpmSlider" type="range" min="60" max="180" value="128">
          </div>
          <div class="field">
            <label for="swingSlider">Swing (<span id="swingVal">54</span>%)</label>
            <input id="swingSlider" type="range" min="50" max="75" value="54">
          </div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-title"><span>Scale &amp; Pitch</span><span id="scaleTag">F Minor</span></div>
        <div class="row">
          <div class="field">
            <label for="rootSelect">Root Note</label>
            <select id="rootSelect"></select>
          </div>
          <div class="field">
            <label for="octaveSelect">Base Oct</label>
            <select id="octaveSelect">
              <option value="1">1 (Sub)</option>
              <option value="2" selected>2 (Bass)</option>
              <option value="3">3 (Mid)</option>
              <option value="4">4 (Lead)</option>
            </select>
          </div>
          <div class="field" style="flex: 1.4;">
            <label for="scaleSelect">Scale</label>
            <select id="scaleSelect">
              <option value="minor" selected>Minor</option>
              <option value="phrygian">Phrygian</option>
              <option value="dorian">Dorian</option>
              <option value="pentatonic">Pentatonic</option>
              <option value="wholetone">Whole Tone</option>
            </select>
          </div>
        </div>
      </div>
    </section>

    <!-- Pattern & CC Generators -->
    <section class="preset-bar">
      <div class="preset-group">
        <button id="btnPresetBass" class="active">&#9679; Deep Rolling Bass</button>
        <button id="btnPresetMelodic">&#10023; Hypnotic Melodic</button>
      </div>
      <div class="preset-group">
        <button id="btnEvolve">&#8635; Evolve / Mutate</button>
        <button id="btnChaosCC">&#126; Chaos / Randomize CC</button>
        <button id="btnClear">Clear Notes</button>
      </div>
    </section>

    <!-- 64-Step Overview & Bar Selector -->
    <section class="overview-wrap">
      <div class="overview-header">
        <div class="bar-tabs" id="barTabs">
          <button class="bar-tab active" data-bar="0">Bar 1 (1–16)</button>
          <button class="bar-tab" data-bar="1">Bar 2 (17–32)</button>
          <button class="bar-tab" data-bar="2">Bar 3 (33–48)</button>
          <button class="bar-tab" data-bar="3">Bar 4 (49–64)</button>
        </div>
        <div style="font-family: var(--font-mono); font-size: 0.7rem; color: var(--ink-muted);">
          Click overview to jump bar &middot; Drag velocity bars &middot; Draw directly on 64-step CC curves
        </div>
      </div>
      <div class="overview-strip" id="overviewStrip"></div>
    </section>

    <!-- Active 16-Step Bar Sequencer -->
    <section class="sequencer-section">
      <div class="step-grid" id="stepGrid"></div>
    </section>

    <!-- 12 Model:Samples CC Automation Lanes -->
    <section class="cc-lanes" id="ccLanes"></section>

    <!-- Status Bar -->
    <footer class="status-bar">
      <div>
        <span class="status-dot" id="statusDot"></span>
        <span id="statusText">Ready &mdash; built-in preview synth enabled.</span>
      </div>
      <div id="stepStatus">Step 01/64 &middot; Bar 1</div>
      <div id="ccStatus">Active CC Lanes: 12/12</div>
    </footer>
  </main>
</div>

<div class="toast" id="toast"></div>

<script>
(() => {
  'use strict';

  const TOTAL_STEPS = 64;
  const NOTE_NAMES = ['C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#', 'A', 'A#', 'B'];
  const SCALES = {
    minor: [0, 2, 3, 5, 7, 8, 10],
    phrygian: [0, 1, 3, 5, 7, 8, 10],
    dorian: [0, 2, 3, 5, 7, 9, 10],
    pentatonic: [0, 3, 5, 7, 10],
    wholetone: [0, 2, 4, 6, 8, 10]
  };

  // Accurate Elektron Model:Samples CC numbers
  const CC_DEFS = [
    { key: 'pitch',       name: 'Pitch',            cc: 65,  enabled: true, min: 52, max: 76,  def: 64 },
    { key: 'decay',       name: 'Decay',            cc: 80,  enabled: true, min: 18, max: 96,  def: 54 },
    { key: 'sampleStart', name: 'Sample Start',     cc: 19,  enabled: true, min: 0,  max: 68,  def: 0  },
    { key: 'sampleLen',   name: 'Sample Length',    cc: 20,  enabled: true, min: 28, max: 127, def: 96 },
    { key: 'cutoff',      name: 'Filter Cutoff',    cc: 74,  enabled: true, min: 16, max: 116, def: 64 },
    { key: 'resonance',   name: 'Filter Resonance', cc: 71,  enabled: true, min: 8,  max: 88,  def: 36 },
    { key: 'lfoSpeed',    name: 'LFO Speed',        cc: 102, enabled: true, min: 12, max: 110, def: 48 },
    { key: 'lfoDepth',    name: 'LFO Depth',        cc: 109, enabled: true, min: 0,  max: 92,  def: 28 },
    { key: 'delaySend',   name: 'Delay Send',       cc: 12,  enabled: true, min: 0,  max: 94,  def: 26 },
    { key: 'reverbSend',  name: 'Reverb Send',      cc: 13,  enabled: true, min: 0,  max: 84,  def: 18 },
    { key: 'overdrive',   name: 'Overdrive / Vol',  cc: 17,  enabled: true, min: 18, max: 96,  def: 42 },
    { key: 'chance',      name: 'Chance / Prob',    cc: 14,  enabled: true, min: 64, max: 127, def: 116 }
  ];

  // Application State
  const state = {
    isPlaying: false,
    currentStep: 0,
    viewBar: 0,
    bpm: 128,
    swing: 54,
    midiChannel: 0, // 0-indexed (Ch 1)
    rootNote: 5,    // F
    baseOctave: 2,
    scale: 'minor',
    preset: 'bass',
    synthEnabled: true,
    steps: Array.from({ length: TOTAL_STEPS }, () => ({ active: false, note: 41, velocity: 100 })),
    ccLanes: CC_DEFS.map(d => ({
      ...d,
      values: new Array(TOTAL_STEPS).fill(d.def)
    }))
  };

  // Web MIDI State
  let midiAccess = null;
  let selectedOutput = null;

  // Web Audio Preview Synth State
  let audioCtx = null;
  let masterGain = null;
  let delayNode = null;
  let delayFeedback = null;
  let delayWet = null;
  let timerId = null;

  // DOM Elements
  const $ = id => document.getElementById(id);
  const elMidiOutput = $('midiOutput');
  const elMidiChannel = $('midiChannel');
  const elMidiReadyTag = $('midiReadyTag');
  const elBpmSlider = $('bpmSlider');
  const elSwingSlider = $('swingSlider');
  const elBpmVal = $('bpmVal');
  const elSwingVal = $('swingVal');
  const elClockReadout = $('clockReadout');
  const elRootSelect = $('rootSelect');
  const elOctaveSelect = $('octaveSelect');
  const elScaleSelect = $('scaleSelect');
  const elScaleTag = $('scaleTag');
  const elOverviewStrip = $('overviewStrip');
  const elStepGrid = $('stepGrid');
  const elCcLanes = $('ccLanes');
  const elStatusDot = $('statusDot');
  const elStatusText = $('statusText');
  const elStepStatus = $('stepStatus');
  const elCcStatus = $('ccStatus');
  const elToast = $('toast');

  function showToast(msg) {
    elToast.textContent = msg;
    elToast.classList.add('show');
    clearTimeout(showToast._t);
    showToast._t = setTimeout(() => elToast.classList.remove('show'), 2200);
  }

  function clamp(v, min, max) {
    return Math.max(min, Math.min(max, v));
  }

  function midiToName(midi) {
    const n = NOTE_NAMES[midi % 12];
    const oct = Math.floor(midi / 12) - 1;
    return `${n}${oct}`;
  }

  function midiToFreq(midi) {
    return 440 * Math.pow(2, (midi - 69) / 12);
  }

  function getScaleNotes(octaves = 2) {
    const intervals = SCALES[state.scale] || SCALES.minor;
    const base = (state.baseOctave + 1) * 12 + state.rootNote;
    const notes = [];
    for (let o = 0; o < octaves; o++) {
      for (const iv of intervals) {
        const n = base + o * 12 + iv;
        if (n >= 12 && n <= 108) notes.push(n);
      }
    }
    return notes;
  }

  function getCCLane(key) {
    return state.ccLanes.find(l => l.key === key);
  }

  // ---- Smooth Evolving Curve Generator ----
  function generateSmoothCurve(min, max, mode = 'wave') {
    const arr = new Array(TOTAL_STEPS);
    const range = max - min;
    const freq1 = 1 + Math.floor(Math.random() * 3);
    const freq2 = 2 + Math.floor(Math.random() * 5);
    const phase1 = Math.random() * Math.PI * 2;
    const phase2 = Math.random() * Math.PI * 2;
    let walk = 0.5;

    for (let i = 0; i < TOTAL_STEPS; i++) {
      const t = i / TOTAL_STEPS;
      let norm = 0.5;
      if (mode === 'wave') {
        norm = 0.5 + 0.34 * Math.sin(t * Math.PI * 2 * freq1 + phase1)
                   + 0.16 * Math.cos(t * Math.PI * 2 * freq2 + phase2);
      } else if (mode === 'ramp') {
        norm = ((i % 16) / 15) * 0.65 + (0.35 * (0.5 + 0.5 * Math.sin(t * Math.PI * 2 + phase1)));
      } else if (mode === 'walk') {
        walk = clamp(walk + (Math.random() - 0.5) * 0.24, 0, 1);
        norm = walk;
      } else if (mode === 'step') {
        if (i % 4 === 0) walk = Math.random();
        norm = clamp(walk + (Math.random() - 0.5) * 0.08, 0, 1);
      }
      arr[i] = Math.round(clamp(min + norm * range, 0, 127));
    }
    return arr;
  }

  // ---- Preset Generators ----
  function generateDeepRollingBass() {
    state.preset = 'bass';
    $('btnPresetBass').classList.add('active');
    $('btnPresetMelodic').classList.remove('active');

    const scale = getScaleNotes(2);
    const root = scale[0];
    const fifth = scale[4] || (root + 7);
    const oct = scale[7] || (root + 12);

    // Classic rolling 16th-note techno/acid bass groove over 64 steps
    const pattern = [1,0,1,1, 1,0,1,1, 1,0,1,1, 1,1,0,1];
    for (let i = 0; i < TOTAL_STEPS; i++) {
      const bar = Math.floor(i / 16);
      const pos = i % 16;
      const active = pattern[pos] === 1 || (bar === 3 && pos === 14);
      let note = root;
      if (pos % 4 === 2 && Math.random() < 0.38) note = oct;
      else if (pos === 11 || pos === 15) note = scale[Math.floor(Math.random() * 4)];
      else if (bar % 2 === 1 && pos === 7) note = fifth;

      const accent = (pos === 0 || pos === 3 || pos === 6 || pos === 10 || pos === 14);
      const velocity = accent
        ? 106 + Math.floor(Math.random() * 19)
        : 64 + Math.floor(Math.random() * 28);

      state.steps[i] = { active, note, velocity };
    }

    // Evolving CC automation tailored for rolling bass
    state.ccLanes.forEach(lane => {
      if (lane.key === 'cutoff') {
        lane.min = 18; lane.max = 112;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'wave');
      } else if (lane.key === 'decay') {
        lane.min = 24; lane.max = 88;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'ramp');
      } else if (lane.key === 'pitch') {
        lane.min = 62; lane.max = 66;
        lane.values = new Array(TOTAL_STEPS).fill(64);
        for (let i = 0; i < TOTAL_STEPS; i += 8) {
          if (Math.random() < 0.35) lane.values[i] = 64 + (Math.random() < 0.5 ? 2 : -2);
        }
      } else if (lane.key === 'overdrive') {
        lane.min = 28; lane.max = 92;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'wave');
      } else if (lane.key === 'delaySend') {
        lane.min = 0; lane.max = 58;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'step');
      } else if (lane.key === 'reverbSend') {
        lane.min = 0; lane.max = 36;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'wave');
      } else if (lane.key === 'chance') {
        lane.min = 96; lane.max = 127;
        lane.values = new Array(TOTAL_STEPS).fill(124);
      } else {
        lane.values = generateSmoothCurve(lane.min, lane.max, 'wave');
      }
    });

    renderAll();
    showToast('Generated: Deep Rolling Bass (64 steps)');
  }

  function generateHypnoticMelodic() {
    state.preset = 'melodic';
    $('btnPresetMelodic').classList.add('active');
    $('btnPresetBass').classList.remove('active');

    const scale = getScaleNotes(2);
    // Polymetric 5/7/11 motif accents inside 64 steps
    for (let i = 0; i < TOTAL_STEPS; i++) {
      const m5 = i % 5 === 0;
      const m7 = i % 7 === 0;
      const m11 = i % 11 === 0;
      const active = m5 || m7 || m11 || (i % 8 === 3 && Math.random() < 0.6);
      const deg = (i * 3 + Math.floor(i / 5) * 2) % scale.length;
      const note = scale[deg];
      const velocity = m11 ? 116 : m7 ? 98 : 74 + Math.floor(Math.random() * 24);
      state.steps[i] = { active, note, velocity };
    }

    state.ccLanes.forEach(lane => {
      if (lane.key === 'sampleStart' || lane.key === 'sampleLen') {
        lane.values = generateSmoothCurve(lane.min, lane.max, 'walk');
      } else if (lane.key === 'delaySend') {
        lane.min = 18; lane.max = 104;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'wave');
      } else if (lane.key === 'reverbSend') {
        lane.min = 16; lane.max = 96;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'wave');
      } else if (lane.key === 'cutoff') {
        lane.min = 28; lane.max = 118;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'walk');
      } else if (lane.key === 'chance') {
        lane.min = 72; lane.max = 127;
        lane.values = generateSmoothCurve(lane.min, lane.max, 'step');
      } else {
        lane.values = generateSmoothCurve(lane.min, lane.max, Math.random() < 0.5 ? 'wave' : 'walk');
      }
    });

    renderAll();
    showToast('Generated: Hypnotic Melodic (64 steps)');
  }

  function evolvePattern() {
    const scale = getScaleNotes(2);
    for (let i = 0; i < TOTAL_STEPS; i++) {
      const s = state.steps[i];
      if (Math.random() < 0.14) {
        s.note = scale[Math.floor(Math.random() * scale.length)];
      }
      if (Math.random() < 0.28) {
        s.velocity = clamp(s.velocity + Math.round((Math.random() - 0.5) * 26), 24, 127);
      }
      if (Math.random() < 0.08) {
        s.active = !s.active;
      }
    }
    state.ccLanes.forEach(lane => {
      if (!lane.enabled) return;
      const span = Math.max(4, Math.round((lane.max - lane.min) * 0.16));
      for (let i = 0; i < TOTAL_STEPS; i++) {
        const delta = Math.round((Math.random() - 0.5) * span);
        lane.values[i] = clamp(lane.values[i] + delta, lane.min, lane.max);
      }
    });
    renderAll();
    showToast('Pattern & CC curves evolved');
  }

  function chaosCC() {
    const modes = ['wave', 'ramp', 'walk', 'step'];
    state.ccLanes.forEach(lane => {
      if (!lane.enabled) return;
      const mode = modes[Math.floor(Math.random() * modes.length)];
      lane.values = generateSmoothCurve(lane.min, lane.max, mode);
    });
    renderAll();
    showToast('Randomized evolving CC curves');
  }

  function clearNotes() {
    state.steps.forEach(s => { s.active = false; });
    renderAll();
    showToast('Cleared all 64 note triggers');
  }

  // ---- Web MIDI API ----
  async function connectMIDI() {
    if (!navigator.requestMIDIAccess) {
      elMidiReadyTag.textContent = 'Unsupported browser';
      elStatusDot.className = 'status-dot warn';
      elStatusText.textContent = 'Web MIDI API not supported in this browser (use Chrome/Edge).';
      showToast('Web MIDI not supported');
      return;
    }
    try {
      midiAccess = await navigator.requestMIDIAccess();
      populateMIDIOutputs();
      midiAccess.onstatechange = populateMIDIOutputs;
      elMidiReadyTag.textContent = 'Connected';
      elStatusDot.className = 'status-dot ok';
      elStatusText.textContent = 'Web MIDI ready. Select your Model:Samples output.';
      showToast('Web MIDI connected');
    } catch (err) {
      elMidiReadyTag.textContent = 'Denied';
      elStatusDot.className = 'status-dot warn';
      elStatusText.textContent = 'MIDI access denied. Preview synth still works.';
      showToast('MIDI access denied');
    }
  }

  function populateMIDIOutputs() {
    if (!midiAccess) return;
    const prev = elMidiOutput.value;
    elMidiOutput.innerHTML = '';
    const outputs = Array.from(midiAccess.outputs.values());
    if (outputs.length === 0) {
      const opt = document.createElement('option');
      opt.value = '';
      opt.textContent = 'No MIDI output devices found';
      elMidiOutput.appendChild(opt);
      selectedOutput = null;
      return;
    }
    outputs.forEach(out => {
      const opt = document.createElement('option');
      opt.value = out.id;
      opt.textContent = out.name || `MIDI Out (${out.id})`;
      elMidiOutput.appendChild(opt);
    });
    const match = outputs.find(o => o.id === prev) || outputs.find(o => /model|elektron|sample/i.test(o.name)) || outputs[0];
    elMidiOutput.value = match.id;
    selectedOutput = match;
  }

  function sendMIDICC(cc, value) {
    if (!selectedOutput) return;
    try {
      selectedOutput.send([0xB0 | state.midiChannel, cc & 0x7F, value & 0x7F]);
    } catch (_) {}
  }

  function sendMIDINote(note, velocity, durationMs) {
    if (!selectedOutput) return;
    try {
      selectedOutput.send([0x90 | state.midiChannel, note & 0x7F, velocity & 0x7F]);
      setTimeout(() => {
        try {
          selectedOutput.send([0x80 | state.midiChannel, note & 0x7F, 0]);
        } catch (_) {}
      }, Math.max(40, durationMs));
    } catch (_) {}
  }

  // ---- Built-in Web Audio API Preview Synth ----
  function initAudio() {
    if (audioCtx) {
      if (audioCtx.state === 'suspended') audioCtx.resume();
      return;
    }
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!AC) return;
    audioCtx = new AC();
    masterGain = audioCtx.createGain();
    masterGain.gain.value = 0.28;

    delayNode = audioCtx.createDelay(1.0);
    delayNode.delayTime.value = (60 / state.bpm) * 0.75;
    delayFeedback = audioCtx.createGain();
    delayFeedback.gain.value = 0.36;
    delayWet = audioCtx.createGain();
    delayWet.gain.value = 0.22;

    masterGain.connect(audioCtx.destination);
    masterGain.connect(delayNode);
    delayNode.connect(delayFeedback);
    delayFeedback.connect(delayNode);
    delayNode.connect(delayWet);
    delayWet.connect(audioCtx.destination);
  }

  function triggerPreviewNote(stepIdx, note, velocity) {
    if (!state.synthEnabled) return;
    initAudio();
    if (!audioCtx) return;

    const now = audioCtx.currentTime;
    const cutoffCC = getCCLane('cutoff')?.values[stepIdx] ?? 64;
    const resoCC = getCCLane('resonance')?.values[stepIdx] ?? 32;
    const decayCC = getCCLane('decay')?.values[stepIdx] ?? 54;
    const pitchCC = getCCLane('pitch')?.values[stepIdx] ?? 64;
    const delayCC = getCCLane('delaySend')?.values[stepIdx] ?? 20;

    const freq = midiToFreq(note) * Math.pow(2, (pitchCC - 64) / 24);
    const decaySec = 0.06 + (decayCC / 127) * 0.52;
    const cutoffHz = 90 + Math.pow(cutoffCC / 127, 2.2) * 5200;

    delayNode.delayTime.setTargetAtTime((60 / state.bpm) * 0.75, now, 0.02);
    delayWet.gain.setTargetAtTime((delayCC / 127) * 0.45, now, 0.02);

    const osc = audioCtx.createOscillator();
    osc.type = state.preset === 'bass' ? 'sawtooth' : 'triangle';
    osc.frequency.setValueAtTime(freq, now);

    const filter = audioCtx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(Math.min(12000, cutoffHz * 2.2), now);
    filter.frequency.exponentialRampToValueAtTime(Math.max(70, cutoffHz * 0.42), now + decaySec);
    filter.Q.value = 1 + (resoCC / 127) * 14;

    const env = audioCtx.createGain();
    const amp = (velocity / 127) * 0.8;
    env.gain.setValueAtTime(0.0001, now);
    env.gain.linearRampToValueAtTime(amp, now + 0.006);
    env.gain.exponentialRampToValueAtTime(0.0001, now + decaySec);

    osc.connect(filter);
    filter.connect(env);
    env.connect(masterGain);

    osc.start(now);
    osc.stop(now + decaySec + 0.04);
  }

  // ---- Sequencer Engine ----
  function getStepDurationMs(stepIdx) {
    const base = (60000 / state.bpm) / 4; // 16th note
    const swingOffset = ((state.swing - 50) / 50) * base;
    return stepIdx % 2 === 0 ? base + swingOffset : base - swingOffset;
  }

  function playStep(stepIdx) {
    state.currentStep = stepIdx;
    const step = state.steps[stepIdx];

    // Send every enabled CC on every step
    state.ccLanes.forEach(lane => {
      if (lane.enabled) {
        sendMIDICC(lane.cc, lane.values[stepIdx]);
      }
    });

    const durMs = getStepDurationMs(stepIdx);
    if (step.active) {
      sendMIDINote(step.note, step.velocity, durMs * 0.72);
      triggerPreviewNote(stepIdx, step.note, step.velocity);
    }

    updatePlayheadUI(stepIdx);
  }

  function scheduleNext() {
    if (!state.isPlaying) return;
    const dur = getStepDurationMs(state.currentStep);
    playStep(state.currentStep);
    state.currentStep = (state.currentStep + 1) % TOTAL_STEPS;
    timerId = setTimeout(scheduleNext, dur);
  }

  function togglePlay() {
    if (state.isPlaying) {
      state.isPlaying = false;
      clearTimeout(timerId);
      $('btnPlay').innerHTML = '&#9654; Play';
    } else {
      initAudio();
      state.isPlaying = true;
      $('btnPlay').innerHTML = '&#10074;&#10074; Pause';
      scheduleNext();
    }
  }

  function stopPlayback() {
    state.isPlaying = false;
    clearTimeout(timerId);
    state.currentStep = 0;
    $('btnPlay').innerHTML = '&#9654; Play';
    updatePlayheadUI(-1);
    elStepStatus.textContent = `Step 01/64 \u00B7 Bar 1`;
  }

  // ---- Pure Client-Side Standard MIDI File (SMF Type 0) Exporter ----
  function vlq(value) {
    let buffer = value & 0x7F;
    const bytes = [];
    while ((value >>= 7) > 0) {
      buffer <<= 8;
      buffer |= ((value & 0x7F) | 0x80);
    }
    while (true) {
      bytes.push(buffer & 0xFF);
      if (buffer & 0x80) buffer >>= 8;
      else break;
    }
    return bytes;
  }

  function exportMIDIFile() {
    const ppq = 480;
    const stepTicks = ppq / 4; // 120 ticks per 16th note
    const events = [];

    // Tempo meta event
    const usPerBeat = Math.round(60000000 / state.bpm);
    events.push({
      tick: 0,
      order: 0,
      bytes: [0xFF, 0x51, 0x03, (usPerBeat >> 16) & 0xFF, (usPerBeat >> 8) & 0xFF, usPerBeat & 0xFF]
    });

    const ch = state.midiChannel & 0x0F;
    for (let i = 0; i < TOTAL_STEPS; i++) {
      const tick = i * stepTicks;
      // Add all enabled CC automation events on every step
      state.ccLanes.forEach(lane => {
        if (!lane.enabled) return;
        events.push({
          tick,
          order: 1,
          bytes: [0xB0 | ch, lane.cc & 0x7F, lane.values[i] & 0x7F]
        });
      });

      const step = state.steps[i];
      if (step.active) {
        events.push({
          tick,
          order: 2,
          bytes: [0x90 | ch, step.note & 0x7F, step.velocity & 0x7F]
        });
        events.push({
          tick: tick + Math.round(stepTicks * 0.72),
          order: 0,
          bytes: [0x80 | ch, step.note & 0x7F, 0]
        });
      }
    }

    events.sort((a, b) => a.tick - b.tick || a.order - b.order);

    const track = [];
    let lastTick = 0;
    for (const ev of events) {
      const delta = ev.tick - lastTick;
      lastTick = ev.tick;
      track.push(...vlq(delta), ...ev.bytes);
    }
    // End of track
    track.push(0x00, 0xFF, 0x2F, 0x00);

    const header = [
      0x4D, 0x54, 0x68, 0x64, // MThd
      0x00, 0x00, 0x00, 0x06, // header len 6
      0x00, 0x00,             // format 0
      0x00, 0x01,             // 1 track
      (ppq >> 8) & 0xFF, ppq & 0xFF
    ];
    const len = track.length;
    const trackHeader = [
      0x4D, 0x54, 0x72, 0x6B, // MTrk
      (len >> 24) & 0xFF, (len >> 16) & 0xFF, (len >> 8) & 0xFF, len & 0xFF
    ];

    const data = new Uint8Array([...header, ...trackHeader, ...track]);
    const blob = new Blob([data], { type: 'audio/midi' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `araigma-64step-${state.preset}-${state.bpm}bpm.mid`;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
    showToast(`Downloaded ${a.download}`);
  }

  // ---- UI Rendering ----
  function renderOverview() {
    elOverviewStrip.innerHTML = '';
    const start = state.viewBar * 16;
    const end = start + 16;
    for (let i = 0; i < TOTAL_STEPS; i++) {
      const cell = document.createElement('div');
      cell.className = 'ov-cell';
      if (i % 16 === 0 && i > 0) cell.classList.add('bar-start');
      if (state.steps[i].active) cell.classList.add('active');
      if (i >= start && i < end) cell.classList.add('in-view');
      cell.title = `Step ${i + 1} (${midiToName(state.steps[i].note)})`;
      cell.addEventListener('click', () => {
        state.viewBar = Math.floor(i / 16);
        updateBarTabs();
        renderOverview();
        renderStepGrid();
      });
      elOverviewStrip.appendChild(cell);
    }
  }

  function updateBarTabs() {
    document.querySelectorAll('.bar-tab').forEach(btn => {
      btn.classList.toggle('active', Number(btn.dataset.bar) === state.viewBar);
    });
  }

  function renderStepGrid() {
    elStepGrid.innerHTML = '';
    const offset = state.viewBar * 16;
    const scaleNotes = getScaleNotes(2);

    // Header row: step numbers
    const lblNum = document.createElement('div');
    lblNum.className = 'grid-label';
    lblNum.textContent = `BAR ${state.viewBar + 1}`;
    elStepGrid.appendChild(lblNum);

    for (let c = 0; c < 16; c++) {
      const d = document.createElement('div');
      d.className = 'step-num' + (c % 4 === 0 ? ' beat' : '');
      d.dataset.step = offset + c;
      d.textContent = offset + c + 1;
      elStepGrid.appendChild(d);
    }

    // Trigger row
    const lblTrig = document.createElement('div');
    lblTrig.className = 'grid-label';
    lblTrig.textContent = 'Trigger';
    elStepGrid.appendChild(lblTrig);

    for (let c = 0; c < 16; c++) {
      const idx = offset + c;
      const step = state.steps[idx];
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'step-btn' + (c % 4 === 0 ? ' beat-start' : '') + (step.active ? ' on' : '');
      btn.dataset.step = idx;
      btn.textContent = step.active ? midiToName(step.note) : '';
      btn.addEventListener('click', () => {
        step.active = !step.active;
        renderOverview();
        renderStepGrid();
      });
      elStepGrid.appendChild(btn);
    }

    // Velocity row
    const lblVel = document.createElement('div');
    lblVel.className = 'grid-label';
    lblVel.textContent = 'Velocity';
    elStepGrid.appendChild(lblVel);

    for (let c = 0; c < 16; c++) {
      const idx = offset + c;
      const step = state.steps[idx];
      const wrap = document.createElement('div');
      wrap.className = 'vel-bar-wrap';
      wrap.title = `Vel: ${step.velocity} (click/drag)`;
      const bar = document.createElement('div');
      bar.className = 'vel-bar';
      bar.style.height = `${Math.round((step.velocity / 127) * 100)}%`;
      wrap.appendChild(bar);

      const updateVel = (ev) => {
        const rect = wrap.getBoundingClientRect();
        const y = clamp((rect.bottom - ev.clientY) / rect.height, 0.08, 1);
        step.velocity = Math.round(y * 127);
        bar.style.height = `${Math.round(y * 100)}%`;
        wrap.title = `Vel: ${step.velocity}`;
      };
      wrap.addEventListener('pointerdown', (e) => {
        updateVel(e);
        const onMove = (me) => updateVel(me);
        const onUp = () => {
          window.removeEventListener('pointermove', onMove);
          window.removeEventListener('pointerup', onUp);
        };
        window.addEventListener('pointermove', onMove);
        window.addEventListener('pointerup', onUp);
      });
      elStepGrid.appendChild(wrap);
    }

    // Note Pitch row
    const lblNote = document.createElement('div');
    lblNote.className = 'grid-label';
    lblNote.textContent = 'Note Pitch';
    elStepGrid.appendChild(lblNote);

    for (let c = 0; c < 16; c++) {
      const idx = offset + c;
      const step = state.steps[idx];
      const sel = document.createElement('select');
      sel.className = 'note-select';
      const opts = Array.from(new Set([...scaleNotes, step.note])).sort((a, b) => a - b);
      opts.forEach(n => {
        const o = document.createElement('option');
        o.value = n;
        o.textContent = midiToName(n);
        if (n === step.note) o.selected = true;
        sel.appendChild(o);
      });
      sel.addEventListener('change', () => {
        step.note = Number(sel.value);
        renderStepGrid();
      });
      elStepGrid.appendChild(sel);
    }
  }

  function drawCCCanvas(canvas, lane, activeStep = -1) {
    const dpr = window.devicePixelRatio || 1;
    const rect = canvas.getBoundingClientRect();
    const w = Math.max(180, Math.round(rect.width || 240));
    const h = 46;
    canvas.width = w * dpr;
    canvas.height = h * dpr;
    const ctx = canvas.getContext('2d');
    ctx.scale(dpr, dpr);
    ctx.clearRect(0, 0, w, h);

    // Bar dividers
    ctx.strokeStyle = 'rgba(43,38,35,0.16)';
    ctx.lineWidth = 1;
    for (let b = 1; b < 4; b++) {
      const bx = (w / 4) * b;
      ctx.beginPath();
      ctx.moveTo(bx, 0);
      ctx.lineTo(bx, h);
      ctx.stroke();
    }

    const stepW = w / TOTAL_STEPS;
    for (let i = 0; i < TOTAL_STEPS; i++) {
      const val = lane.values[i];
      const bh = (val / 127) * (h - 4);
      const x = i * stepW;
      ctx.fillStyle = i === activeStep ? '#b02a2e' : (lane.enabled ? '#2a4d69' : '#9c9284');
      ctx.globalAlpha = i === activeStep ? 0.95 : 0.72;
      ctx.fillRect(x + 0.5, h - bh, Math.max(1, stepW - 1), bh);
    }
    ctx.globalAlpha = 1;
  }

  function renderCCLanes() {
    elCcLanes.innerHTML = '';
    state.ccLanes.forEach(lane => {
      const card = document.createElement('div');
      card.className = 'cc-card' + (lane.enabled ? '' : ' disabled');

      const head = document.createElement('div');
      head.className = 'cc-card-head';

      const toggle = document.createElement('label');
      toggle.className = 'cc-toggle';
      const cb = document.createElement('input');
      cb.type = 'checkbox';
      cb.checked = lane.enabled;
      cb.addEventListener('change', () => {
        lane.enabled = cb.checked;
        card.classList.toggle('disabled', !lane.enabled);
        drawCCCanvas(canvas, lane, state.isPlaying ? state.currentStep : -1);
        updateCCStatus();
      });
      toggle.appendChild(cb);
      toggle.appendChild(document.createTextNode(lane.name));

      const right = document.createElement('div');
      right.style.display = 'flex';
      right.style.alignItems = 'center';
      right.style.gap = '6px';
      const badge = document.createElement('span');
      badge.className = 'cc-badge';
      badge.textContent = `CC ${lane.cc}`;
      const readout = document.createElement('span');
      readout.className = 'cc-val-readout';
      readout.id = `cc-val-${lane.key}`;
      readout.textContent = lane.values[0];
      right.appendChild(badge);
      right.appendChild(readout);

      head.appendChild(toggle);
      head.appendChild(right);

      const canvas = document.createElement('canvas');
      canvas.className = 'cc-canvas';
      canvas.dataset.key = lane.key;

      const paintAt = (ev) => {
        const rect = canvas.getBoundingClientRect();
        const xNorm = clamp((ev.clientX - rect.left) / rect.width, 0, 0.9999);
        const yNorm = clamp((rect.bottom - ev.clientY) / rect.height, 0, 1);
        const step = Math.floor(xNorm * TOTAL_STEPS);
        const val = Math.round(yNorm * 127);
        lane.values[step] = val;
        readout.textContent = val;
        drawCCCanvas(canvas, lane, step);
      };

      canvas.addEventListener('pointerdown', (e) => {
        paintAt(e);
        const onMove = (me) => paintAt(me);
        const onUp = () => {
          window.removeEventListener('pointermove', onMove);
          window.removeEventListener('pointerup', onUp);
        };
        window.addEventListener('pointermove', onMove);
        window.addEventListener('pointerup', onUp);
      });

      const rangeRow = document.createElement('div');
      rangeRow.className = 'cc-range-row';
      rangeRow.innerHTML = `<span>64-step range</span>`;
      const rangeInputs = document.createElement('span');
      rangeInputs.style.display = 'inline-flex';
      rangeInputs.style.alignItems = 'center';
      rangeInputs.style.gap = '4px';

      const minIn = document.createElement('input');
      minIn.type = 'number'; minIn.min = 0; minIn.max = 127; minIn.value = lane.min;
      minIn.title = 'Minimum CC value';
      minIn.addEventListener('change', () => { lane.min = clamp(Number(minIn.value) || 0, 0, 127); });

      const maxIn = document.createElement('input');
      maxIn.type = 'number'; maxIn.min = 0; maxIn.max = 127; maxIn.value = lane.max;
      maxIn.title = 'Maximum CC value';
      maxIn.addEventListener('change', () => { lane.max = clamp(Number(maxIn.value) || 127, 0, 127); });

      rangeInputs.appendChild(document.createTextNode('Min'));
      rangeInputs.appendChild(minIn);
      rangeInputs.appendChild(document.createTextNode('Max'));
      rangeInputs.appendChild(maxIn);
      rangeRow.appendChild(rangeInputs);

      card.appendChild(head);
      card.appendChild(canvas);
      card.appendChild(rangeRow);
      elCcLanes.appendChild(card);

      requestAnimationFrame(() => drawCCCanvas(canvas, lane));
    });
    updateCCStatus();
  }

  function updateCCStatus() {
    const enabledCount = state.ccLanes.filter(l => l.enabled).length;
    elCcStatus.textContent = `Active CC Lanes: ${enabledCount}/${state.ccLanes.length}`;
  }

  function updatePlayheadUI(stepIdx) {
    document.querySelectorAll('.ov-cell.playing').forEach(el => el.classList.remove('playing'));
    document.querySelectorAll('.step-num.playing').forEach(el => el.classList.remove('playing'));
    document.querySelectorAll('.step-btn.playing').forEach(el => el.classList.remove('playing'));

    if (stepIdx >= 0) {
      const ovCells = elOverviewStrip.children;
      if (ovCells[stepIdx]) ovCells[stepIdx].classList.add('playing');
      const numEl = elStepGrid.querySelector(`.step-num[data-step="${stepIdx}"]`);
      if (numEl) numEl.classList.add('playing');
      const btnEl = elStepGrid.querySelector(`.step-btn[data-step="${stepIdx}"]`);
      if (btnEl) btnEl.classList.add('playing');

      const bar = Math.floor(stepIdx / 16) + 1;
      elStepStatus.textContent = `Step ${String(stepIdx + 1).padStart(2, '0')}/64 \u00B7 Bar ${bar}`;

      state.ccLanes.forEach(lane => {
        const ro = document.getElementById(`cc-val-${lane.key}`);
        if (ro) ro.textContent = lane.values[stepIdx];
        const canvas = elCcLanes.querySelector(`canvas[data-key="${lane.key}"]`);
        if (canvas) drawCCCanvas(canvas, lane, stepIdx);
      });
    }
  }

  function renderAll() {
    renderOverview();
    renderStepGrid();
    renderCCLanes();
  }

  // ---- Init Controls ----
  function initControls() {
    // MIDI Channels 1-16
    for (let ch = 1; ch <= 16; ch++) {
      const o = document.createElement('option');
      o.value = ch - 1;
      o.textContent = ch <= 6 ? `Ch ${ch} (T${ch})` : `Ch ${ch}`;
      elMidiChannel.appendChild(o);
    }
    elMidiChannel.value = 0;

    // Root notes
    NOTE_NAMES.forEach((n, i) => {
      const o = document.createElement('option');
      o.value = i;
      o.textContent = n;
      if (i === state.rootNote) o.selected = true;
      elRootSelect.appendChild(o);
    });

    elMidiOutput.addEventListener('change', () => {
      if (midiAccess && elMidiOutput.value) {
        selectedOutput = midiAccess.outputs.get(elMidiOutput.value) || null;
      } else {
        selectedOutput = null;
      }
    });
    elMidiChannel.addEventListener('change', () => {
      state.midiChannel = Number(elMidiChannel.value);
    });
    $('btnMidiConnect').addEventListener('click', connectMIDI);

    elBpmSlider.addEventListener('input', () => {
      state.bpm = Number(elBpmSlider.value);
      elBpmVal.textContent = state.bpm;
      elClockReadout.textContent = `${state.bpm} BPM \u00B7 ${state.swing}%`;
    });
    elSwingSlider.addEventListener('input', () => {
      state.swing = Number(elSwingSlider.value);
      elSwingVal.textContent = state.swing;
      elClockReadout.textContent = `${state.bpm} BPM \u00B7 ${state.swing}%`;
    });

    const updateScaleTag = () => {
      const sName = elScaleSelect.options[elScaleSelect.selectedIndex].text;
      elScaleTag.textContent = `${NOTE_NAMES[state.rootNote]} ${sName}`;
    };
    elRootSelect.addEventListener('change', () => {
      state.rootNote = Number(elRootSelect.value);
      updateScaleTag();
      renderStepGrid();
    });
    elOctaveSelect.addEventListener('change', () => {
      state.baseOctave = Number(elOctaveSelect.value);
      renderStepGrid();
    });
    elScaleSelect.addEventListener('change', () => {
      state.scale = elScaleSelect.value;
      updateScaleTag();
      renderStepGrid();
    });

    $('btnPlay').addEventListener('click', togglePlay);
    $('btnStop').addEventListener('click', stopPlayback);
    $('btnSynth').addEventListener('click', () => {
      state.synthEnabled = !state.synthEnabled;
      $('btnSynth').classList.toggle('active', state.synthEnabled);
      $('btnSynth').innerHTML = `&#128266; Preview Synth: ${state.synthEnabled ? 'ON' : 'OFF'}`;
    });
    $('btnDownload').addEventListener('click', exportMIDIFile);

    $('btnPresetBass').addEventListener('click', generateDeepRollingBass);
    $('btnPresetMelodic').addEventListener('click', generateHypnoticMelodic);
    $('btnEvolve').addEventListener('click', evolvePattern);
    $('btnChaosCC').addEventListener('click', chaosCC);
    $('btnClear').addEventListener('click', clearNotes);

    document.querySelectorAll('.bar-tab').forEach(btn => {
      btn.addEventListener('click', () => {
        state.viewBar = Number(btn.dataset.bar);
        updateBarTabs();
        renderOverview();
        renderStepGrid();
      });
    });

    window.addEventListener('keydown', (e) => {
      if (e.code === 'Space' && e.target.tagName !== 'INPUT' && e.target.tagName !== 'SELECT') {
        e.preventDefault();
        togglePlay();
      }
    });

    window.addEventListener('resize', () => {
      state.ccLanes.forEach(lane => {
        const canvas = elCcLanes.querySelector(`canvas[data-key="${lane.key}"]`);
        if (canvas) drawCCCanvas(canvas, lane, state.isPlaying ? state.currentStep : -1);
      });
    });
  }

  // Boot
  initControls();
  generateDeepRollingBass();
})();
</script>
</body>
</html>
