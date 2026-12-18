<div align="center">

# Wilkinson Power Divider at 2.45 GHz

**Design, simulation and analysis of an equal-split microstrip Wilkinson power divider on FR4, built in Keysight ADS**

ECE403 Microwave Engineering · Course Project 2 · Group 2

![Tool](https://img.shields.io/badge/Tool-Keysight%20ADS-1F3A5F)
![Frequency](https://img.shields.io/badge/f%E2%82%80-2.45%20GHz-A0522D)
![Substrate](https://img.shields.io/badge/Substrate-FR4%201.5%20mm-2E7D32)
![Status](https://img.shields.io/badge/Simulation-complete-success)

</div>

---

## Overview

A power divider splits one microwave signal into equal parts (and combines them when run in reverse). A plain T-junction can't be matched at all three ports, and its outputs leak into each other. The **Wilkinson divider** solves both problems with two quarter-wave arms and a single resistor: every port is matched, the two outputs are isolated, and no power is lost when the outputs are matched.

This repository contains the full ADS project, the design calculations, the simulation results, the project report and the presentation poster for a 3-port, 50 Ω, equal-split Wilkinson divider centred at **2.45 GHz** (the 2.4 GHz ISM band used by Wi-Fi and Bluetooth).

## Results at a glance

| Parameter | Ideal | ADS simulation @ 2.45 GHz | Target | Status |
|---|---|---|---|---|
| Power split S21 = S31 | −3.01 dB | **−3.413 dB** | −3 dB ± 0.5 dB | ✅ |
| Input match S11 | −∞ | **−36.69 dB** | ≤ −20 dB | ✅ |
| Output isolation S23 = S32 | −∞ | **−38.10 dB** | ≤ −20 dB | ✅ |
| Amplitude balance \|S21\| − \|S31\| | 0 dB | **0.000 dB** | ≤ 0.1 dB | ✅ |
| −20 dB bandwidth (S11 and S23) | n/a | **≈ 2.0 – 2.85 GHz (≈ 35 %)** | n/a | n/a |

<p align="center">
  <img src="images/sparam.png" width="620" alt="Simulated S-parameters from 1 to 5 GHz">
  <br><em>Simulated S-parameters, 1–5 GHz, marker m1 at 2.45 GHz</em>
</p>

## Specifications

| Item | Value |
|---|---|
| Port impedance Z₀ | 50 Ω (all three ports) |
| Power split | Equal (1:1), in phase |
| Centre frequency f₀ | 2.45 GHz |
| Substrate | FR4, εr = 4.4, tan δ = 0.02, h = 1.5 mm |
| Conductor | Copper, t = 35 µm, σ = 5.7 × 10⁷ S/m |
| Simulator | Keysight Advanced Design System (ADS) |

## How it works

**Port 1 driven (the split).** Ports 2 and 3 receive identical signals, so both ends of the resistor sit at the same voltage and no current flows through it. Each 70.71 Ω quarter-wave arm transforms its 50 Ω load up to 70.71² / 50 = 100 Ω, and two 100 Ω branches in parallel give exactly 50 Ω, so port 1 is matched and the power splits equally and in phase.

**Port 2 driven (the isolation).** A signal entering port 2 reaches port 3 by two routes: through both quarter-wave arms (90° + 90° = 180°) and straight across the resistor (0°). The two contributions are equal in amplitude and opposite in phase, so they cancel at port 3. Half the power goes to port 1, and the resistor absorbs the other half.

Ideal scattering matrix at f₀:

$$
[S] = \frac{-j}{\sqrt{2}}
\begin{bmatrix}
0 & 1 & 1\\
1 & 0 & 0\\
1 & 0 & 0
\end{bmatrix}
$$

## Design

### Design equations

$$
Z_T = \sqrt{2}\,Z_0 = 70.71\ \Omega \qquad
R = 2Z_0 = 100\ \Omega \qquad
\ell = \frac{\lambda_g}{4} = \frac{c}{4 f_0 \sqrt{\varepsilon_{\mathrm{eff}}}}
$$

The even-mode analysis fixes Z_T (each arm must transform 50 Ω into 100 Ω), and the odd-mode analysis fixes R (each half, R/2, must equal Z₀).

### Microstrip dimensions (ADS LineCalc, 2.45 GHz)

| Element | Z (Ω) | W (mm) | L (mm) | ε_eff | Loss (dB) |
|---|---|---|---|---|---|
| Input feed TL1 (MLIN) | 50.00 | 2.852 | 16.797 (90°) | 3.316 | 0.131 |
| Quarter-wave arms Curve1, Curve2 (MCURVE, 90°, r = 11.007 mm) | 70.71 | 1.486 | 17.290 (90°) | 3.130 | 0.131 |
| Output feeds TL2, TL3 (MLIN) | 50.00 | 2.852 | 16.797 (90°) | 3.316 | 0.131 |
| Isolation resistor R1 | 100 | n/a | n/a | n/a | n/a |

Hand check: 3×10⁸ / (4 × 2.45×10⁹ × √3.316) = 16.81 mm and 3×10⁸ / (4 × 2.45×10⁹ × √3.130) = 17.30 mm, both within 0.1 % of LineCalc.

<p align="center">
  <img src="images/linecalc50.png" width="300" alt="LineCalc synthesis of the 50 ohm line">
  &nbsp;&nbsp;
  <img src="images/linecalc70.png" width="300" alt="LineCalc synthesis of the 70.71 ohm line">
  <br><em>LineCalc: 50 Ω line (90°) and 70.71 Ω line (360°)</em>
</p>

## Simulation setup

- **Substrate (MSUB):** H = 1.5 mm, Er = 4.4, TanD = 0.02, T = 0.035 mm, Cond = 5.7e7
- **Components:** MLIN feeds TL1–TL3, MCURVE arms (90°, radius 11.007 mm), ideal 100 Ω resistor R1
- **Ports:** three 50 Ω Terms
- **Sweep:** S-parameters from 1.0 GHz to 5.0 GHz, 10 MHz step

<p align="center">
  <img src="images/schematic.png" width="760" alt="ADS schematic">
  <br><em>ADS schematic</em>
</p>

<p align="center">
  <img src="images/layout.png" width="520" alt="ADS layout">
  <br><em>ADS layout: curved quarter-wave arms with R1 between the arm ends</em>
</p>

## Analysis highlights

**Where the extra 0.40 dB goes.** An ideal divider gives −3.01 dB per output. The path from port 1 to port 2 crosses three line sections of about a quarter wavelength each, and LineCalc puts each at ≈ 0.13 dB on FR4:

| Contribution | Loss (dB) |
|---|---|
| Ideal equal split | 3.01 |
| Input feed TL1 | 0.13 |
| Quarter-wave arm | 0.13 |
| Output feed TL2 | 0.13 |
| **Predicted total** | **3.40** |
| **ADS simulation** | **3.41** |

**Null slightly below f₀.** The S11 null sits near 2.40 GHz, about 2 % low. The T-junction and the width steps make the arms behave as if slightly longer. Shortening the arms by ~2 % (≈ 0.35 mm) recentres it on 2.45 GHz.

**Theory check.** An independent even–odd mode model with lossy lines reproduces the ADS power split to within 0.01 dB (−3.41 dB vs −3.413 dB) and gives a similar −20 dB bandwidth (2.0–2.9 GHz). The model's nulls are deeper because it ignores junction effects.

**Before fabrication.** In the current layout the two ends of R1 are ≈ 22 mm apart (the diameter of the semicircle). That's fine for an ideal resistor in simulation, but a real SMD resistor needs the arm ends brought together. The arms should be reshaped (keeping their 17.29 mm electrical length) and re-simulated, ideally with Momentum, before exporting Gerbers.

## Repository structure

```
Wilkinson-Power-Divider/
├── README.md
├── .gitignore
├── Wilkison_power_Divider_wrk/     # ADS workspace (schematic, layout, datasets)
├── images/                         # Figures used in this README
│   ├── sparam.png
│   ├── schematic.png
│   ├── layout.png
│   ├── linecalc50.png
│   └── linecalc70.png
└── docs/
    ├── Project_Report.pdf          # Full technical report
    └── Poster.pdf                  # Presentation poster
```

## Opening the project in ADS

1. Clone or download this repository.
2. Launch Keysight ADS and choose **File › Open › Workspace**.
3. Select the `Wilkison_power_Divider_wrk` folder.
4. Open the `Willkison_PD` cell's schematic and press **Simulate** (F7) to regenerate the S-parameter results.

## Documents

- 📄 [Project report (PDF)](docs/Project_Report.pdf): introduction and literature review, design specification, methodology, simulation, analysis, fabrication plan, conclusion and appendix
- 🖼️ [Poster (PDF)](docs/Poster.pdf): the one-page summary presented in class

## Team

| Name |
|---|
| Omar Ahmed Othman |
| Raghda Soliman Mohamed |
| Mohamed Ahmed Abdelhay |

**Instructor:** Dr. Ahmed Hamdy · **Course:** ECE403 Microwave Engineering

## References

1. E. J. Wilkinson, "An N-way hybrid power divider," *IRE Transactions on Microwave Theory and Techniques*, vol. 8, no. 1, pp. 116–118, Jan. 1960.
2. D. M. Pozar, *Microwave Engineering*, 4th ed. Wiley, 2012, Section 7.3.
3. S. B. Cohn, "A class of broadband three-port TEM-mode hybrids," *IEEE Transactions on Microwave Theory and Techniques*, vol. 16, no. 2, pp. 110–116, Feb. 1968.
4. Keysight Technologies, *Advanced Design System (ADS)* and LineCalc.
