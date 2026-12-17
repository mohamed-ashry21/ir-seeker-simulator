# Infrared Seeker Simulator

> Python simulator of reticle-based infrared seekers, with FFT analysis of AM and FM reticle modulation.

> 🚧 **Work in progress.** Code, data and results are being uploaded to this repository.

## Overview

Part of my Cairo University graduation project, *Design and Simulation of an Infrared Seeker-Guided Surface-to-Air Missile* (team of 5, 2026–2027). This repository covers the **seeker** subsystem: simulating how rotating reticles modulate a target's infrared signal, and processing the detector output to recover the target's position.

**My role:** The seeker subsystem: simulator development, signal processing and hardware validation.

## Highlights

- Simulation of four reticle types
- FFT spectral analysis of AM and FM reticle modulation
- Signal processing to extract target error from the modulated detector signal
- Photodiode test rig to acquire real modulated signals and validate the simulator

## Tools

Python · NumPy · SciPy · Matplotlib · Zemax OpticStudio

## Repository structure

```
ir-seeker-simulator/
├── src/          # Simulator source code (reticles, detector model, signal processing)
├── notebooks/    # Jupyter notebooks for analysis and plots
├── hardware/     # Photodiode rig: schematics, firmware, acquisition scripts
├── data/         # Recorded signals and simulation outputs (large files excluded)
├── results/      # Figures and plots
└── docs/         # Reports and notes
```

## Getting started

```bash
git clone https://github.com/mohamed-ashry21/ir-seeker-simulator.git
cd ir-seeker-simulator
pip install -r requirements.txt
```

_Usage instructions will be added with the code._

## Results

_Plots, figures and test results will be added here._

<!-- ![Result](results/example.png) -->

## Author

**Mohamed Ashraf Abdelgawad**, Aerospace Engineering, Cairo University
[GitHub](https://github.com/mohamed-ashry21) · [LinkedIn](https://www.linkedin.com/in/mohammed-ashraf-2868a1339)
