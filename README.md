# Detecting Informed Trading Before Unscheduled Geopolitical Announcements
### Evidence from Cross-Asset Futures Volume

**Yeocheol Yun** — Purdue University  
**Working paper:** [SSRN #6652903](https://papers.ssrn.com/abstract=6652903)  
**April 2026**

---

## Overview

This repository contains the full reproducible code for the working paper. The paper develops and applies a cross-asset informed-flow detection framework to CME ES (S&P 500 E-mini) and CL (WTI crude oil) futures surrounding six unscheduled geopolitical announcements during the Iran conflict of March–April 2026.

The framework identifies 1-minute bars where simultaneous volume anomalies in both instruments are directionally consistent with the content of the subsequent announcement. Applied to six cataloged events, it detects cross-asset spikes that are statistically unlikely under a random-timing null preceding two de-escalation announcements (Fisher combined p = 0.0035, robust across 320 parameter combinations).

The analysis demonstrates that publicly available 1-minute exchange data can detect cross-asset informed flow before unscheduled geopolitical announcements without access to position-level or order-flow data.

---

## Repository Structure

```
informed-flow-detection/
├── informed_flow_v9.ipynb       # Full analysis notebook — reproduces all paper results
├── README.md                    # This file
└── requirements.txt             # Python dependencies
```

---

## Reproducing the Results

**Requirements:** Python 3.10+, free [Databento](https://databento.com) API key

```bash
pip install -r requirements.txt
```

Then open `informed_flow_v9.ipynb`, replace the API key placeholder in cell 3, and run all cells. Total runtime is approximately 5–10 minutes.

**Note:** Output cells are pre-populated. The notebook can be read and verified without re-running.

---

## Methodology Summary

| Component | Description |
|---|---|
| Data | Databento GLBX.MDP3 — CME 1-minute OHLCV bars |
| Instruments | ES.c.0 (S&P 500 E-mini), CL.c.0 (WTI crude oil front-month) |
| Volume anomaly | Rolling 60-bar Z-score, shift(1) to prevent lookahead bias |
| Detection filter | Cross-asset co-occurrence within 15-minute window + directional consistency |
| Null hypothesis | Volume spikes occur randomly within pre-announcement windows, independent of announcement content |
| Primary test | Within-window Fisher combined test (p = 0.0035) |
| Robustness | 320 parameter combinations — 100% confirmation rate, 0% false positive rate |

---

## Key Results

| Event | Spike time ET | ES Z / return | CL Z / return | Lead | Result |
|---|---|---|---|---|---|
| E004 (Mar 23 pause) | 06:49 AM | 8.37 / +0.4 bps | 11.93 / −31.5 bps | 16 min | Confirmed |
| E007 (Apr 7 ceasefire) | 03:45 PM | 8.54 / +31.7 bps | 14.01 / −244.7 bps | 167 min | Confirmed |
| E006 (Mar 26 escalation) | 11:46 AM | 6.69 / +9.9 bps | 5.96 / −55.0 bps | 89 min | Unconfirmed (wrong direction) |
| E005 (Mar 26 extension) | 03:59 PM | 37.06 / −0.8 bps | 2.08 / +8.5 bps | 12 min | Unconfirmed (two-sided) |

---

## Citation

```
Yun, Y., 2026. Detecting informed trading before unscheduled geopolitical announcements:
Evidence from cross-asset futures volume. Working paper, Purdue University.
Available at SSRN: https://papers.ssrn.com/abstract=6652903
```

---

## Data Access

Data are sourced from [Databento](https://databento.com) (GLBX.MDP3 dataset, ohlcv-1m schema). A free API key is sufficient to reproduce all data pulls. The notebook documents exact timestamps and instrument specifications for full reproducibility.

---

## License

Code is released under the MIT License. If you use this framework or build on it, a citation to the working paper is appreciated.
