# Kaan Akcan — PCB Design, Simulation & Engineering Automation

I help electronics teams find layout issues before a board revision, build models for circuit simulation and check component data against manufacturer datasheets.

[Discuss a project](mailto:kaan.electronic.run@gmail.com?subject=Engineering%20project) · [LinkedIn](https://www.linkedin.com/in/kaanakcan/) · [Browse technical projects](#hardware-and-ai-highlights)

## What I can deliver

### PCB layout review

**If you’re preparing a board revision:** send the stack-up, the interfaces of concern and the impedance targets. I can return a prioritized list of traces to inspect, with layer references, the criteria used and suggested changes to routing or spacing.

[See a SİPİ review](#sipi) · [See SIwave coverage on the TI J722S board](#siwave)

### Component models for simulation

**If a component has no suitable model:** share the part number, available curves or Touchstone data, and your frequency range. I can deliver a SPICE or Touchstone file, a response comparison and notes on where the model applies. A solver cross-check tests numerical agreement, not physical accuracy.

[See ChipLens](#chiplens) · [View the S2P workflow](#s2p-model-generator--datasheet-to-simulation-models)

### Datasheet extraction and verification

**If your team copies specifications from PDFs into spreadsheets:** start with a few representative documents and the fields you need. I can deliver a structured table with source excerpts and a review list for ambiguous or unsupported values. For recurring work, I can automate the extraction in Python.

[See the verification method](#datasheet-extractor) · [Inspect four TI examples](https://github.com/kaanelectronicrun-lgtm/vlm-datasheet-extractor/blob/HEAD/results/summary.md)

**Request a quote:** [Email me](mailto:kaan.electronic.run@gmail.com?subject=Project%20scope) with your engineering question, preferred output and deadline. A non-confidential description is enough to start.

## Medical electronics experience

**R&D Engineer · Öncü Dental, Istanbul · February 2022 – October 2025**

I designed the current control circuit for the four-layer Dentac Vega curing light PCB and helped design a six-layer endodontic BLDC motor drive with magnetic encoder feedback. I also contributed to wireless charging transmitter and receiver circuits.

My work included board bring-up, bench testing and production transfer. I used oscilloscopes, logic and spectrum analyzers, an electronic load and a signal generator. I participated in medical EMI/EMC testing and worked with IEC 60601-1 and IEC 60601-1-2 test procedures.

**Training:** PCB Engineering, Electronic System Design, High-Speed System Design and Power Electronics System Design at eDevre; EMC Design at ATAQ.

---

## Hardware and AI highlights

[AVEA](#avea) · [BLDC motor driver](#bldc-motor-driver) · [SİPİ](#sipi) · [Ansys SIwave](#siwave) · **[Applied AI](#applied-ai)** · [More projects](#table-of-contents)

### AVEA

In two runs of my syringe pump simulation, the motor took 304 steps and the piston moved about 96 µm both times. The difference showed up at the outlet: 42.79 µL with the line open, just 0.076 µL with the line restricted.

![AVEA Godot view and simulated outlet volumes after 304 motor steps: 42.79 microlitres with normal flow and 0.076 with restricted flow](assets/avea-flow.png)

I ran the firmware in Renode and modelled the drive circuit in LTspice. I then used the winding currents in OpenModelica to calculate piston movement, pressure and flow. The Godot replay above lets me pause the mechanism and compare those values at the same instant.

I also tested motor braking in Renode and ngspice. I ran each of 32 parameter sets twice, once with each load. All 64 runs stayed within the motion and current limits. This was a simulation study only, with no physical or clinical validation.

### BLDC motor driver

I’m developing a four-layer, three-phase brushless DC motor driver in KiCad. The STM32G431 controller has an SPI connector for encoder feedback and CAN and RS-485 interfaces for communication.

![3D render of the v33o board with three power stages along the upper edge, a Maxon EC 60 motor and illustrative encoder models](assets/bldc-v33o.jpg)

The three repeated sections along the top edge are the motor phases. For each phase, I paired a UCC27201A gate driver with two BSC026N08 MOSFETs and a 2 mΩ current shunt. The two inner copper layers are dedicated to ground and power.

**Status:** In development. The image shows the v33o PCB layout and illustrative encoder models, not a tested assembly.

#### Engineering highlights

- Passed **114 steady-state simulation checks** across six motor-control profiles at 1,500 rpm.
- Built a Python tool that caught a startup speed drop and overshoot missed by steady-state checks.
- Compared MOSFET switching in simulation at 50 kHz and developed reusable checks for comparing simulation results with manufacturer specifications.

#### Soft start in an averaged motor model

![Simulated source voltage, equivalent current and motor speed for a voltage step and a ramped source](assets/bldc-soft-start.png)

Ramping the source reduced the initial current peak but increased the time to reach the same final speed. The current shown is the averaged model’s equivalent current, not a measured motor phase current.

#### Phase A switching transient

![Simulated low-side MOSFET current, switch-node voltage and gate voltage at two load levels](assets/bldc-phase-a.png)

At the same switching edge, the lower load reduced the peak MOSFET current by about 41%. A short spike remained at both loads. This comparison isolates the effect of load on one phase, not a change to the board or firmware.

### SIPI

I use SİPİ to find traces worth a second look in Altium Designer. On a six-layer demo board, the report pointed me to a narrow section of a data line and a clock trace running alongside an SPI signal.

![SİPİ six-layer example: 67.9 ohms against a 45–55 ohm range, and 6.2 percent crosstalk against a 3 percent limit](assets/sipi-review.png)

The report flagged a 67.9 Ω section against a 45–55 Ω target and 6.2% crosstalk against a 3% limit. The trace names and layer point to where I would review width and spacing before a revision. I also tested the Altium adapter on a 115-component bill of materials.

In a separate study, I calculated the impedance of a bare microstrip by hand and compared it with openEMS. The two values differed by 0.46%. Adding solder mask to the simulation widened the gap to 3.45%.

[View the openEMS comparison](https://github.com/kaanelectronicrun-lgtm/pcb-fullwave-z0-golden)

### SIwave

I wrote a Python interface so I could start Ansys SIwave runs and collect the results from Claude Code or Codex. SIwave did the impedance calculations. I took the targets from the component documentation.

![TI J722S analysis coverage over 17 runs: all 530 selected single-ended traces and 122 differential pairs checked](assets/siwave-coverage.png)

I kept the results of all 17 runs on the TI J722S board so I could look up an individual trace later. The figures above count the traces and pairs I checked, including any outside their target range.

---

## Applied AI

[Datasheets](#datasheet-extractor) · [Circuit models](#chiplens) · [Engineering search](#nexus-and-synapse) · [PCB routing](#motorboard) · [Factory safety](#sentinel-ai--factory-safety-copilot) · [Steel inspection](#steel-surface-defect-classifier)

### Datasheet Extractor

When I look up a component, I want to see where a value came from. I asked Gemini to return a short quote with each value it read from a datasheet image. A Python script uses PyMuPDF to look for both in the original document.

![First-page checks on four TI datasheets. Numbers and identifiers matched the text; all four logo-only manufacturer names needed review.](assets/ai-datasheets.png)

On all four sample pages, Gemini read the manufacturer’s name from the logo. The name wasn’t in the PDF text, so the script marked it for review. I still check the context of a match: the same voltage can appear in several rows of a table.

[Source code](https://github.com/kaanelectronicrun-lgtm/vlm-datasheet-extractor) · [Four sample results](https://github.com/kaanelectronicrun-lgtm/vlm-datasheet-extractor/blob/HEAD/results/summary.md)

### ChipLens

ChipLens turns component data into SPICE and Touchstone files. I use NumPy to calculate the electrical response, then run the generated circuit through a separate solver for comparison. I added an MCP interface so I can run the same tools from an AI assistant.

The full application covers 18 component families. The public repository below contains the capacitor and inductor models.

[Open-source core](https://github.com/kaanelectronicrun-lgtm/chiplens-core) · [See the model generator in use](#s2p-model-generator--datasheet-to-simulation-models)

### Nexus and Synapse

I keep my engineering notes in Obsidian. Sometimes I remember the part number; other times I only remember the problem I was trying to solve. I built a local search tool that handles both and links me back to the original note.

![Three ways to retrieve engineering notes: exact matches, related concepts and linked records. The assistant cites a source or flags missing evidence.](assets/ai-search.png)

The main constraint was my 4 GB GPU. I kept running out of memory until I loaded one Ollama model at a time and shortened the context window.

### MotorBoard

I trained a PyTorch model to predict the next move when routing a PCB. For the second test, I let it choose successive moves on KiCad board data. Each choice changed the options available on the next step.

![MotorBoard study: 22,598 training actions from 281 boards; evaluation covered 4,115 cases across 294 board families.](assets/ai-routing.png)

The model got better at predicting individual moves. Across 4,115 test cases, that didn’t lead to better routes, so I decided not to release it.

---

## Table of Contents

- [Applied AI: datasheets, circuit models, engineering search and PCB routing](#applied-ai)
- [Featured Software & AI Projects](#featured-software--ai-projects)
  - [Sentinel AI](#sentinel-ai--factory-safety-copilot)
  - [Sophon Mobile](#sophon-mobile--android-engineering-app)
  - [S2P Model Generator](#s2p-model-generator--datasheet-to-simulation-models)
  - [Sophon Electronics](#sophon-electronics--cross-platform-engineering-suite)
  - [Sophon EMC](#sophon-emc--2d-fdtd-electromagnetic-wave-simulator)
  - [Steel Defect Classifier](#steel-surface-defect-classifier)
  - [WallVid2](#wallvid2--native-windows-video-wallpaper)
- [Hardware Projects](#hardware-projects)
  - [BLDC motor driver](#bldc-motor-driver)
  - [Wearable BLE Fitness Tracker](#wearable-ble-fitness-tracker--system-architecture)
  - [LDO & PDN Digital Twins](#ldo--pdn-digital-twins)
  - [Full-Wave Z₀ Golden](#full-wave-z-golden--openems-fdtd-vs-quasi-static-reconcile)
- [Detailed Project Case Studies](#detailed-project-case-studies)
- [Skills & Tools](#skills--tools)

---

## Featured Software & AI Projects

### Sentinel AI — Factory Safety Copilot

I built this prototype to review factory footage around a safety alert. YOLO and OpenCV track people across frames and flag possible issues such as entering a restricted area. Detection runs locally. Sending selected frames to GPT requires the reviewer’s approval.

![Illustrated Sentinel AI workflow: local video review, optional AI check with approval, then an annotated clip and report.](assets/ai-sentinel.png)

I compared **PyTorch and OpenVINO** on the same video tasks and evaluated whole incidents rather than individual frames. Reviewers can inspect annotated clips and export findings as PDF or JSON.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

### Sophon Mobile — Android Engineering App

> Mobile-first electrical-engineering application packaged for Android with Capacitor.

<p align="center">
  <img src="assets/sophon-mobile-home.png" width="250" alt="Sophon Mobile calculator catalog">
  <img src="assets/sophon-mobile-workspace.png" width="250" alt="Sophon Mobile IPC-2152 workspace">
  <img src="assets/sophon-mobile-simulation.png" width="250" alt="Sophon Mobile thermal and field simulation">
</p>

- Touch-first calculator catalog and IPC-2152 design workspace
- Thermal, electric-field and voltage simulations with interactive 3D engineering assets
- Capacitor Android project with generated launcher icons and splash assets
- Supabase Auth/PostgREST integration with RLS, KVKK consent and account-deletion flow
- Offline-aware local session cache and in-app feedback queue

![Capacitor](https://img.shields.io/badge/Capacitor_Android-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase_RLS-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

---

### S2P Model Generator — Datasheet to Simulation Models

> Converts component data and datasheet curves into Touchstone, SPICE and engineering-analysis outputs.

<p align="center">
  <img src="assets/s2p-model-generator.png" width="31%" alt="S2P model generator GUI">
  <img src="assets/s2p-datasheet.png" width="31%" alt="Datasheet to S2P workflow">
  <img src="assets/s2p-analysis.png" width="31%" alt="Component analysis workflow">
</p>

- Generates Touchstone `.s2p`, SPICE subcircuits, impedance tables and engineering reports
- Implements Gustavsen vector fitting, passive Foster-I RLC synthesis and adaptive model order
- Checks passivity, stability, causality and self-resonant-frequency consistency
- Extracts datasheet curves with confidence reporting and supports regulator/DC-DC analysis to JSON/CSV/Markdown/Excel
- Ships as a PyQt5 desktop application and standalone Windows installer

[Source and Windows release →](https://github.com/kaanelectronicrun-lgtm/s2p-model-generator)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Touchstone](https://img.shields.io/badge/Touchstone-S2P-183E60?style=flat-square)
![SPICE](https://img.shields.io/badge/SPICE-RLC-B71C1C?style=flat-square)

---

### Sophon Electronics — Cross-Platform Engineering Suite

> A PCB stackup editor and 56 engineering calculators delivered from one testable TypeScript codebase.

- Targets web/PWA, Windows desktop and Android
- Enforces `domain → app → view → infra` boundaries with dependency-cruiser and strict TypeScript
- Includes controlled-impedance, IPC, EMI and power-integrity calculations
- Uses Canvas2D/SVG visualization and Three.js field models
- Quality pipeline includes **406 unit tests**, formatting, lint, type checking and bundle limits

![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/406_tests-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

---

### Sophon EMC — 2D FDTD Electromagnetic Wave Simulator

> Real-time TE-mode FDTD solver and visualization application for the browser and Windows.

- 21 scenarios, 20 visualization modes, eight source types and multiple oscilloscope probes
- PNG/GIF export and real-time Canvas2D field rendering
- 53 unit tests plus production-build Playwright E2E, lint, type checking and architecture checks

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

### Steel Surface Defect Classifier

I trained a small TensorFlow model to sort steel surface images into four classes. Exporting it to ONNX let me package it in a Windows app that runs on the CPU without a separate Python installation.

![Steel inspection: 313 of 315 held-out images correctly classified. Two other surface defects were classified as cracks.](assets/ai-steel.png)

The two errors both involved other defects being labelled as cracks. I used the [confusion matrix](assets/kardemir-confusion-matrix.png) to identify that pattern. The project used real and synthetic images; the score describes the held-out test set, not factory performance.

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

---

### WallVid2 — Native Windows Video Wallpaper

> Approximately 300 KB native Windows application with no Electron or browser runtime.

- C++17, Win32, Media Foundation and COM
- Multi-monitor fullscreen detection and automatic pause on session lock
- Explorer restart resilience, single-instance protection and per-user installation

![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Win32](https://img.shields.io/badge/Win32_API-0078D4?style=flat-square&logo=windows&logoColor=white)

---

## Hardware Projects

### Wearable BLE Fitness Tracker — System Architecture

> Complete end-to-end hardware architecture for an ultra-compact wearable device.

<img src="assets/power-tree.svg" width="700" alt="Power tree diagram">

<img src="assets/power-budget.svg" width="700" alt="Power budget comparison">

**Form factor:** 30 × 25 × 8.2 mm  
**Core SoC:** Raytac MDBT50Q-1MV2 (nRF52840 — ARM Cortex-M4 @ 64 MHz, 1 MB Flash, 256 KB SRAM, BLE 5.0)

#### Power Architecture
- **Target:** sub-30 µA standby current
- **Regulator decision:** TPS62743 buck (Iq = 0.36 µA) selected over NCP164 LDO (Iq = 30 µA) after datasheet-level analysis of **15 identified leakage paths**
- I²C pull-up gating via GPIO switch eliminates 330 µA during sleep
- Operating modes: LIGHT_SLEEP 77 µA (motion ON) · DEEP_SLEEP 15 µA

#### RF & Antenna
- PCB monopole antenna — 29 mm trace, 1.0 mm width
- Impedance matching: R = 15 Ω, C1 = 1.5 pF, C2 = 2.2 pF (±0.1 pF)
- Target: S11 < −10 dB @ 2440 MHz

#### PCB Stack
- **4-layer mandatory** — 2-layer proven to fail EN 300 328 via EMI zone analysis
- Controlled impedance: 1.0 mm trace on 0.1 mm prepreg → 50 Ω
- Ground plane Layer 2 > 99% coverage, via stitching 2–3 mm pitch
- Three EMI isolation zones with ferrite bead domain boundaries

#### Firmware
- Interrupt-driven state machine (nRF5 SDK v17.1.0) — BMI270 INT1 wake, no polling
- BLE duty cycle: 30 s advertisement → 1 s (motion) → 100 ms (connected)

#### Deliverables
- 42-component dual-sourced production BOM
- RF pre-certification plan (EN 300 328 + CISPR 32)
- PCB placement map, EMI zone documentation, DFM/DFT package

![nRF52840](https://img.shields.io/badge/nRF52840-00A9CE?style=flat-square)
![BLE 5.0](https://img.shields.io/badge/BLE_5.0-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
![nRF5 SDK](https://img.shields.io/badge/nRF5_SDK_v17.1-00A9CE?style=flat-square)
![PCB](https://img.shields.io/badge/4--Layer_PCB-A80000?style=flat-square)
![EMC](https://img.shields.io/badge/EN_300_328-2E8B57?style=flat-square)

---

### LDO & PDN Digital Twins

> Browser-based interactive simulation tools for power and signal integrity decisions — built to validate architecture choices before fabrication.

#### NCP164 LDO Digital Twin

<img src="assets/demo-ldo.png" width="700" alt="NCP164 LDO Digital Twin — 3D interactive visualization with PSRR scope and thermal model">

- 3D interactive PCB model (WebGPU / Three.js) with real-time thermal and current visualization
- 3-band PSRR model: low-freq flat → mid-band rolloff → HF parasitic rise
- Segment-based IR-drop gradient along 40-segment VIN trace (green → red hotspot)
- Return current distribution: Lorentzian sampling, frequency-dependent spread (image current below trace at HF)
- Effective θJA calculation with GND plane copper area and thermal via array
- Dual-channel oscilloscope panel: VIN / VOUT ripple, PSRR readout, Iload and Ploss graphs

#### Leakage Current Analyzer

<img src="assets/leakage-analysis.png" width="700" alt="15 leakage path analysis with mitigation roadmap">

- 15 major leakage paths ranked and color-coded by severity
- Mitigation roadmap with quantified savings per step
- Identifies that BMI270 suspend (50 µA) makes sub-30 µA mathematically impossible with motion ON — leading to the dual-mode specification

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![WebGPU](https://img.shields.io/badge/WebGPU-FF4500?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Canvas2D](https://img.shields.io/badge/Canvas2D-E34F26?style=flat-square&logo=html5&logoColor=white)

---

### Full-Wave Z₀ Golden — openEMS FDTD vs. Quasi-Static Reconcile

> A golden-validator for PCB impedance analysis: a full-wave FDTD solver computes microstrip Z₀(f)
> including dispersion and soldermask loading, then reconciles it against the closed-form
> Hammerstad–Jensen value and flags where the fast model can no longer be trusted.

<img src="assets/z0-golden.png" width="700" alt="Full-wave Z0(f) golden vs quasi-static analytic reference">

- Full-wave openEMS **52.36 Ω** lands within **0.46 %** of an independent Hammerstad–Jensen hand
  calculation (52.60 Ω) — the golden is validated, not just "green"
- Soldermask case surfaces a **3.45 %** reconcile gap the bare analytic model cannot see (Z₀ pulled
  down ~1.8 Ω), plus visible dispersion (49.6 → 51.3 Ω across 0–20 GHz)
- Runs as an opt-in node in a reproducible-analysis DAG: deterministic inputs-hash, cached result,
  provenance; the FDTD dependency is isolated behind a subprocess bridge and out of the fast path
- Contract-first JSON setup/report, schema-validated; reconcile logic unit-tested against a stubbed
  solver so CI needs no EM solver

**→ [Case study & live results](https://github.com/kaanelectronicrun-lgtm/pcb-fullwave-z0-golden)**

![openEMS](https://img.shields.io/badge/openEMS-FDTD-1f6feb?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![JSON Schema](https://img.shields.io/badge/JSON--Schema-contracts-orange?style=flat-square)

---

## Detailed Project Case Studies

### 3. Sophon EMC — 2D FDTD Electromagnetic Wave Simulator

> A full 2D electromagnetic wave simulator built from physics engine to shipped desktop application.

<img src="assets/sophon-emc.png" width="700" alt="Sophon EMC — FDTD TE-mode wave simulation running at 60 FPS with control panel">

**Solver:** FDTD TE-mode (Hz scalar field → color, Ex/Ey vector arrows)  
**Renderer:** Canvas2D `ImageData` — Float32Array field buffer → pixel buffer → `putImageData`  
**Ships as:** PWA (browser) + Windows .exe (Electron NSIS installer)

#### Capabilities
- **21 pre-built scenarios:** plane waves, reflection/diffraction, antenna patterns, resonance modes, waveguide, interference
- **20 field visualization modes:** E/B fields, field lines, charge density, current density, energy, Poynting vector
- **8 source types** with drag-and-drop placement, 4 launch directions, conductor draw/erase tools
- **6-channel oscilloscope probe:** multi-channel Hz(t) signal graph, |E| voltage · |S| power · gain/loss (dB) readout
- **Export:** PNG snapshot + GIF recording
- 6 sliders (speed, resolution, frequency, brightness, arrow density, amplitude), dark/light theme

#### Architecture & Quality
- 4-layer: `domain → app → view → infra` enforced by dep-cruiser at every build
- Tests: Vitest (unit) + Playwright (e2e on production build)
- Self-hosted fonts (zero external CDN dependency)

![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

### 4. Sophon Electronics — Multi-Platform EE Platform

> Cross-platform engineering tooling suite with authentication and mobile support.

<img src="assets/sophon-electronics-dashboard.png" width="700" alt="Sophon Electronics — dashboard with electromagnetic field mathematics module">

- **Authentication:** Supabase (email + OAuth)
- **Mobile:** Capacitor-based Android port
- **Desktop:** Neutralinojs build
- Engineering calculation modules (EM field mathematics, Maxwell equations, material modeling)
- Single codebase → web PWA + Android + desktop

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

---

### 5. Kardemir Surface Inspector — Real-Time CV Tool

> Real-time steel surface anomaly detection tool — no Python required on target machine.

<img src="assets/kardemir-inspector-preview.png" width="700" alt="Kardemir Surface Inspector — 4-panel real-time OpenCV visualization">

Processes each frame in a live 4-panel view:

```
Original  →  Grayscale + GaussianBlur  →  Canny Edge  →  Overlay with detections
```

Two complementary detectors on the overlay:
- **Canny contours** (green · yellow · red by area) — elongated shapes flagged as `scratch?`
- **Blob detector** (median background subtraction) — dark patches flagged as `blob?`

#### Features
- Live trackbar calibration: Canny thresholds, Min Area, Blob Sensitivity — real-time, no restart
- Webcam · single image · batch folder mode (GUI-less, saves `*_inspected.png` per image)
- Frame latency readout (ms) in header bar
- Single `.exe` — double-click to open webcam, no Python installation on target

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PyInstaller](https://img.shields.io/badge/PyInstaller-single_.exe-lightgrey?style=flat-square)

---

### 6. Kardemir CNN Classifier — Industrial Defect Detection

> End-to-end CNN pipeline from training to deployed bilingual desktop GUI.

<img src="assets/kardemir-confusion-matrix.png" width="480" alt="Confusion matrix — 99.4% accuracy across 4 defect classes">

Sample inputs from the dataset:

<img src="assets/kardemir-crack-sample.jpg" width="200" alt="Crack sample"> <img src="assets/kardemir-cm.jpg" width="200" alt="Confusion matrix detail">

#### Model Performance

| Metric | Value |
|--------|-------|
| Test accuracy | **99.4%** |
| Macro F1 | **0.993** |
| Model size | 1.3 MB (~102K parameters) |
| CPU inference | ~0.3 s (warm-up included) |

| Class | Precision | Recall | F1 |
|-------|-----------|--------|----|
| crack | 0.957 | 1.000 | 0.978 |
| scratch | 1.000 | 1.000 | 1.000 |
| surface_defect | 1.000 | 0.989 | 0.994 |
| normal | 1.000 | 1.000 | 1.000 |

#### Architecture & Delivery
- 3 Conv blocks (BatchNorm + MaxPool) → GlobalAveragePooling → Dropout → Dense softmax
- Dataset: NEU-CLS, stratified 70/15/15, class_weight for imbalance correction
- Single `preprocess()` shared across train and inference — eliminates train-serve skew
- ONNX export → `KardemirCNNClassifier.exe` (Tkinter GUI, TR/EN bilingual, 0.60 confidence threshold)
- Zero Python required on target machine (PyInstaller single-file)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PyInstaller](https://img.shields.io/badge/PyInstaller-single_.exe-lightgrey?style=flat-square)

---

### 7. WallVid — Native Windows Video Wallpaper App

> A ~300 KB native C++ Win32 application that plays any video as a live desktop wallpaper — no browser, no Electron, no runtime dependencies.

<img src="assets/wallvid-demo.png" width="700" alt="WallVid — cyberpunk video playing as Windows desktop wallpaper with interactive icons in foreground">

The video sits as a `WS_CHILD` of Progman's **inner WorkerW** (Win11 26200), keeping `SHELLDLL_DefView` on top by natural Z-order — desktop icons remain fully interactive. No color-key hacks, no wallpaper image modification.

#### Features
- Plays `.mp4` / `.mkv` / `.mov` / `.avi` / `.webm` / `.wmv` directly as desktop background
- **Scene picker** — thumbnail grid of bundled CC0 ambient scenes + personal library (newest-first, up to 10) + "Load your own video..."
- **Auto-pause when covered** — pauses per-monitor when a fullscreen app takes over; pauses all on session lock (Win+L), so games keep full GPU headroom
- **yt-dlp integration** (opt-in, disabled by default) — URL import with live progress bar, download speed, auto-update hourly
- System tray: scene select, volume slider, restart, exit
- Volume overlay: bottom-right, 10-second auto-hide
- Single-instance protection, EULA dialog on first launch
- Survives `explorer.exe` restart via inner-WorkerW reparenting
- Splash + closing fade animations (layered windows + GDI)
- Steam distribution with Inno Setup installer (per-user, `%localappdata%`)

#### Architecture
- **Language:** C++17, MSVC `cl.exe` (Visual Studio 2022 Build Tools)
- **APIs:** Win32 · Media Foundation `IMFPMediaPlayer` · Common Controls 6 · COM
- **Build:** single `build.bat` → `WallVid2.exe` (~300 KB, statically linked, `/SUBSYSTEM:WINDOWS`)
- **Runtime state:** `%LOCALAPPDATA%\WallVid2\` — isolated from install dir so Steam "verify files" cannot wipe user data

![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Win32](https://img.shields.io/badge/Win32_API-0078D4?style=flat-square&logo=windows&logoColor=white)
![Media Foundation](https://img.shields.io/badge/Media_Foundation-0078D4?style=flat-square&logo=windows&logoColor=white)
![Steam](https://img.shields.io/badge/Steam-000000?style=flat-square&logo=steam&logoColor=white)
![Inno Setup](https://img.shields.io/badge/Inno_Setup-264D87?style=flat-square)

---

## Skills & Tools

### Hardware Design
![PCB Design](https://img.shields.io/badge/PCB_Design_(4--layer)-A80000?style=flat-square)
![Altium](https://img.shields.io/badge/Altium_Designer-A5915F?style=flat-square)
![BLE 5.0](https://img.shields.io/badge/BLE_5.0-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
![nRF52840](https://img.shields.io/badge/nRF52840-00A9CE?style=flat-square)
![RF Design](https://img.shields.io/badge/RF_%26_Antenna_Design-6A0DAD?style=flat-square)
![EMC](https://img.shields.io/badge/EMC_Compliance-2E8B57?style=flat-square)
![Power Electronics](https://img.shields.io/badge/Power_Electronics-E65100?style=flat-square)
![BLDC](https://img.shields.io/badge/BLDC_Motor_Control-B71C1C?style=flat-square)

### Interfaces
![SPI](https://img.shields.io/badge/SPI-607D8B?style=flat-square)
![I2C](https://img.shields.io/badge/I²C-607D8B?style=flat-square)
![CAN](https://img.shields.io/badge/CAN-607D8B?style=flat-square)
![RS485](https://img.shields.io/badge/RS485-607D8B?style=flat-square)

### Software & AI
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

### Standards & Compliance
![MIL-STD-461](https://img.shields.io/badge/MIL--STD--461-1A237E?style=flat-square)
![IEC 60601](https://img.shields.io/badge/IEC_60601-1A237E?style=flat-square)
![EN 300 328](https://img.shields.io/badge/EN_300_328-1A237E?style=flat-square)
![CISPR 32](https://img.shields.io/badge/CISPR_32-1A237E?style=flat-square)

---

## Education & Training

**Zonguldak Bülent Ecevit University** — B.Sc. Electrical & Electronics Engineering  
Relevant coursework: Image Processing · Advanced Programming · Power Electronics · Control Systems

**eDevre** — High-Speed System Design  
**eDevre** — Power Electronics System Design

---

*Contact: kaan.electronic.run@gmail.com*
