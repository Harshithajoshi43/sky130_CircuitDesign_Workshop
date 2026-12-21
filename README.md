# sky130_CircuitDesign_Workshop

This repository documents theoretical notes, SPICE netlists, and hands-on simulation results from the **5-Day VLSI Circuit Design and SPICE Simulation Workshop** using **Ngspice** and the open-source **SkyWater 130nm (`Sky130`) PDK**, based on the [`kunalg123/sky130CircuitDesignWorkshop`](https://github.com) lab repository.

---

## Table of Contents
* [Overview & Objectives](#overview--objectives)
* [Tools & PDK Setup](#tools--pdk-setup)
* [Repository Structure](#repository-structure)
* [Workshop Summary (Days 1–5)](#workshop-summary-days-15)
* [Key Simulation Results](#key-simulation-results)
* [How to Run the Simulations](#how-to-run-the-simulations)
* [References & Acknowledgments](#references--acknowledgments)

---

## Overview & Objectives
The goal of this workshop is to bridge **MOSFET device physics** and **practical circuit-level SPICE simulation** using an industrial 130nm foundry process (`Sky130`). Key topics covered include:
* Analytical derivation and SPICE verification of **NMOS \(I_d\)–\(V_{ds}\) and \(I_d\)–\(V_{gs}\) characteristics** (cutoff, resistive, pinch-off saturation, channel length modulation, and body effect).
* Short-channel **velocity saturation** behavior and the unified \(V_{\min}\) drain current model.
* Graphical and analytical derivation of the **CMOS Inverter Voltage Transfer Characteristic (VTC)**, **switching threshold (\(V_M\))**, and **PMOS/NMOS transistor sizing** for clock vs. data-path cells.
* Dynamic transient analysis (**rise delay \(t_{pLH}\)** and **fall delay \(t_{pHL}\)**).
* Static robustness evaluation using **Noise Margins (\(NM_H\) and \(NM_L\))**, **Smart SPICE `.control` loops** for power supply (\(V_{dd}\)) scaling, and **process/device variation** analysis.

---

## Tools & PDK Setup
* **Circuit Simulator:** [Ngspice](http://sourceforge.net) (open-source mixed-level/mixed-signal SPICE simulator)
* **Process Design Kit (PDK):** SkyWater Open Source 130nm PDK (`sky130_fd_pr` — `sky130_fd_pr__nfet_01v8` and `sky130_fd_pr__pfet_01v8` at `tt` corner)
* **Base Lab Repository:** [`kunalg123/sky130CircuitDesignWorkshop`](https://github.com)

---

## Repository Structure

```text
├── Day1/                  # NMOS Basics, Threshold Voltage, Body Effect & First Sky130 Id-Vds Lab
├── Day2/                  # Velocity Saturation Effect & Graphical CMOS VTC Construction
├── Day3/                  # CMOS Inverter SPICE Deck, Switching Threshold (Vm) & Transient Delay Labs
├── Day4/                  # Static Robustness: Noise Margins (NMH & NML) Theory & Sky130 Lab
├── Day5/                  # Power Supply Scaling, Device Variation & Smart SPICE Scripting Labs
└── README.md              # Main repository overview and summary
```
*(Update folder names above if your local directory naming differs.)*

---

## Workshop Summary (Days 1–5)

| Day | Module Focus | Key Concepts Covered | Hands-On SPICE Labs |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Basics of NMOS $I_d$ vs. $V_{ds}$** | Role of SPICE in STA/CTS, strong inversion, threshold voltage ($V_t$), body effect ($\gamma$), drift current derivation, resistive vs. pinch-off saturation, and channel length modulation ($\lambda$). | Long-channel Sky130 NMOS ($W=5\ \mu\text{m},\, L=2\ \mu\text{m}$) nested DC sweep ($I_d$ vs. $V_{ds}$). |
| **Day 2** | **Velocity Saturation & CMOS VTC** | Long-channel vs. short-channel behavior, critical electric field ($\varepsilon_c$), saturation velocity ($v_{\text{sat}}$), unified $V_{\min}$ model, and 4-step graphical construction of the CMOS VTC. | Short-channel Sky130 NMOS ($W=0.39\ \mu\text{m},\, L=0.15\ \mu\text{m}$) output ($I_d$–$V_{ds}$) and transfer ($I_d$–$V_{gs}$) sweeps. |
| **Day 3** | **Switching Threshold & Dynamic Delays** | Building CMOS inverter SPICE decks, analytical derivation of $V_M$ and $(W_p/L_p)/(W_n/L_n)$, symmetric clock buffer sizing ($t_{pLH} \approx t_{pHL}$) vs. data-path sizing. | Sky130 CMOS inverter VTC sweep and `PULSE` transient simulation to measure rise ($t_{pLH}$) and fall ($t_{pHL}$) delays. |
| **Day 4** | **Noise Margin Robustness ($NM_H$, $NM_L$)** | Unity-gain points ($\text{Slope} = -1$), $V_{IL}$, $V_{IH}$, $V_{OL}$, $V_{OH}$, undefined logic region, noise bump immunity, and digital vs. analog inverter operating regions. | Sky130 CMOS inverter ($W_p=1\ \mu\text{m},\, W_n=0.36\ \mu\text{m},\, L=0.15\ \mu\text{m}$) VTC cursor extraction for $NM_H$ and $NM_L$. |
| **Day 5** | **Supply Scaling & Device Variation** | Smart SPICE `.control` (`dowhile` + `alter`) automation, $V_{dd}$ scaling trade-offs (gain, $\frac{1}{2}CV_{dd}^2$ energy vs. delay), lithography/etching ($W, L$) and $t_{ox}$ variations across corners. | Automated 6-step $V_{dd}$ sweep ($1.8\text{ V} \to 0.8\text{ V}$) with gain measurement; skewed inverter ($W_p=7\ \mu\text{m},\, W_n=0.42\ \mu\text{m}$) $V_M$ lab. |

---

## Key Simulation Results

* **Day 1 — Long-Channel Sky130 NMOS ($W=5\ \mu\text{m},\, L=2\ \mu\text{m}$):** Demonstrated quadratic saturation spacing with peak drain current $I_d \approx 380\ \mu\text{A}$ at $V_{gs} = V_{ds} = 1.8\text{ V}$.
* **Day 2 — Short-Channel Sky130 NMOS ($W=0.39\ \mu\text{m},\, L=0.15\ \mu\text{m}$):** Confirmed linear $I_d$–$V_{gs}$ scaling and uniform $\approx 40\ \mu\text{A}$ curve spacing with peak $I_d \approx 198\ \mu\text{A}$ due to velocity saturation.
* **Day 3 — CMOS Inverter Transient Delays ($W_p=0.84\ \mu\text{m},\, W_n=0.36\ \mu\text{m},\, C_L=50\text{ fF}$):**
  * Fall Delay ($t_{pHL}$): **$284.81\text{ ps}$**
  * Rise Delay ($t_{pLH}$): **$332.65\text{ ps}$**
  * Average Propagation Delay ($t_p$): **$308.73\text{ ps}$**
* **Day 4 — CMOS Inverter Noise Margins ($W_p=1\ \mu\text{m},\, W_n=0.36\ \mu\text{m},\, V_{dd}=1.8\text{ V}$):**
  * Noise Margin High ($NM_H = V_{OH} - V_{IH}$): **$0.7215\text{ V}$**
  * Noise Margin Low ($NM_L = V_{IL} - V_{OL}$): **$0.6735\text{ V}$**
* **Day 5 — Supply Scaling & Switching Threshold ($V_M$):**
  * Measured nominal transition voltage gain $|A_v| = \mathbf{7.42}$ at $V_{dd} = 1.8\text{ V}$, increasing steadily as $V_{dd}$ scales down to $0.8\text{ V}$.
  * Measured switching threshold **$V_M \approx 0.877\text{ V}$ ($877\text{ mV}$)** for $W_p = 7\ \mu\text{m},\, W_n = 0.42\ \mu\text{m}$ at $V_{dd} = 1.8\text{ V}$.

---

## How to Run the Simulations

1. **Clone the repository and navigate to a lab directory:**
   ```bash
   git clone https://github.com
   cd sky130CircuitDesignWorkshop
   ```
2. **Run a `.spice` netlist using Ngspice:**
   ```bash
   ngspice <netlist_filename>.spice
   ```
3. **Common interactive Ngspice plotting commands:**
   ```spice
   * Plot NMOS drain current (Day 1 & Day 2)
   plot -vdd#branch

   * Plot CMOS inverter VTC curve (Day 3, Day 4 & Day 5)
   plot out vs in

   * Plot transient input & output waveforms (Day 3)
   plot out vs time in
   ```

---

## References & Acknowledgments
* Workshop curriculum, lab netlists, and Sky130 PDK models provided by **Kunal Ghosh** ([VLSI System Design (VSD)](https://vlsisystemdesign.com)) via [`kunalg123/sky130CircuitDesignWorkshop`](https://github.com).
