---

## Day 3: CMOS Switching Threshold and Dynamic Simulations

### Part 1: Voltage Transfer Characteristics (VTC) — SPICE Simulations

---

### 🔹 Lecture 1: SPICE Deck Creation for a CMOS Inverter

#### 1. Four Essential Steps to Build a SPICE Deck from a Schematic
1. **Component Connectivity:** Identify how every terminal of each device connects to form circuit branches.
2. **Component Values:** Note all device dimensions ($W/L$), passive component values (load capacitance), and supply/input voltage values.
3. **Identify Nodes:** Locate every electrical junction where two or more component terminals meet.
4. **Name Nodes:** Assign unique labels to each node (`in`, `out`, `vdd`, and reference ground `0` for `Vss`).

#### 2. CMOS Inverter Schematic & Node Mapping
* **Nodes Identified:**
  * **`in`:** Input node connecting the positive terminal of `Vin` to the Gates of `M1` and `M2`.
  * **`out`:** Output node connecting the Drains of `M1` and `M2` to the top plate of load capacitor `cload`.
  * **`vdd`:** Power rail node connecting the positive terminal of `Vdd` ($2.5\text{ V}$) to the Source and Bulk of PMOS `M1`.
  * **`0` (`Vss`):** Global ground node connecting the negative terminals of `Vin`, `Vdd`, `cload`, and the Source and Bulk of NMOS `M2`.

<img width="782" height="757" alt="image" src="https://github.com/user-attachments/assets/c2da3c80-568f-4ed8-8e5e-8f4607218df1" />

#### 3. Transistor Instantiation (`M1` & `M2`)
```spice
*** MODEL Descriptions ***
*** NETLIST Description ***
M1 out in vdd vdd pmos W=0.375u L=0.25u
M2 out in 0 0 nmos W=0.375u L=0.25u
```

| Instance | Type | Drain | Gate | Source | Bulk / Body | Model | Dimensions |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`M1`** | PMOS | `out` | `in` | `vdd` | `vdd` (tied to $V_{dd}$ to prevent forward-biasing body diode) | `pmos` | $W = 0.375\ \mu\text{m},\, L = 0.25\ \mu\text{m}$ |
| **`M2`** | NMOS | `out` | `in` | `0` | `0` (tied to $V_{ss}$ / GND) | `nmos` | $W = 0.375\ \mu\text{m},\, L = 0.25\ \mu\text{m}$ |

---


### 🔹 Lecture 2: SPICE Simulation Setup for CMOS VTC

#### 1. Complete CMOS Inverter SPICE Deck
```spice
*** MODEL Descriptions ***
*** NETLIST Description ***
M1 out in vdd vdd pmos W=0.375u L=0.25u
M2 out in 0 0 nmos W=0.375u L=0.25u

cload out 0 10f

Vdd vdd 0 2.5
Vin in 0 2.5
*** SIMULATION Commands ***
.op
.dc Vin 0 2.5 0.05
*** .include tsmc_025um_model.mod ***
.LIB "tsmc_025um_model.mod" CMOS_MODELS
.end
```

#### 2. Passive Elements, Sources & Simulation Directives Explained
* **Load Capacitor (`cload out 0 10f`):**
  * Instantiates a capacitor (`C` prefix) connected between node **`out`** and ground (**`0`**) with capacitance **$10\text{ fF}$** (`10f`).
* **DC Voltage Sources (`Vdd` & `Vin`):**
  * `Vdd vdd 0 2.5`: Supplies a constant **$2.5\text{ V}$** rail between `vdd` and ground (`0`).
  * `Vin in 0 2.5`: Sets the default DC bias of `in` to $2.5\text{ V}$ (which is overridden during the `.dc` sweep).
* **Analysis Commands (`.op` & `.dc`):**
  * **`.op`:** Computes the DC operating point of the circuit.
  * **`.dc Vin 0 2.5 0.05`:** Sweeps the input voltage **`Vin`** from **$0\text{ V}$ to $2.5\text{ V}$** in increments of **$0.05\text{ V}$** while measuring node voltages (such as `V(out)`) to trace the complete Voltage Transfer Characteristic (VTC) curve.
* **Technology Library Inclusion (`.LIB`):**
  * `.LIB "tsmc_025um_model.mod" CMOS_MODELS`: Loads the `CMOS_MODELS` section from the $0.25\ \mu\text{m}$ model file defining the electrical parameters for `pmos` and `nmos`.
* **`.end`:** Terminates the SPICE deck.

---

### Labs: Sky130 CMOS Inverter VTC & Transient Propagation Delay

#### 1. Lab 1: CMOS Inverter Voltage Transfer Characteristics (DC Sweep)

##### SPICE Netlist
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
.endc

.end
```

##### Execution & Plotting
```bash
ngspice day3_inv_vtc_Wp084_Wn036.spice
```
Inside the Ngspice prompt:
```spice
plot out vs in
```

##### Waveform Observations (`dc1` VTC Curve)
* **Device Sizing:** The PMOS width ($W_p = 0.84\ \mu\text{m}$) is sized at $\approx 2.33\times$ the NMOS width ($W_n = 0.36\ \mu\text{m}$) at minimum channel length ($L = 0.15\ \mu\text{m}$) to compensate for lower hole mobility ($\mu_p < \mu_n$) and center the switching threshold near $V_{dd}/2$.
* **Switching Threshold ($V_M$):** Zooming in on the steep transition region shows the inverter switches cleanly around **$V_{\text{in}} \approx 0.875\text{ V}$** (very close to $V_{dd}/2 = 0.9\text{ V}$), where $V_{\text{out}} = V_{\text{in}}$.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/73b2ce68-38aa-45e6-8968-905451240a49" />

---

#### 2. Lab 2: CMOS Inverter Dynamic Transient Simulation & Delay Calculation

##### SPICE Netlist
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)

*simulation commands
.tran 1n 10n

.control
run
.endc

.end
```

##### PULSE Stimulus Breakdown (`PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)`)

| Parameter | Value | Meaning |
| :--- | :---: | :--- |
| **`V1` (Initial Value)** | `0V` | Starting low logic level |
| **`V2` (Pulsed Value)** | `1.8V` | High logic level ($V_{dd}$) |
| **`TD` (Delay Time)** | `0` | Initial delay before first edge |
| **`TR` (Rise Time)** | `0.1ns` | $0\text{ V} \to 1.8\text{ V}$ input transition time ($100\text{ ps}$) |
| **`TF` (Fall Time)** | `0.1ns` | $1.8\text{ V} \to 0\text{ V}$ input transition time ($100\text{ ps}$) |
| **`PW` (Pulse Width)** | `2ns` | High duration of the pulse |
| **`PER` (Period)** | `4ns` | Total period of the square wave |

##### Execution & Plotting
```bash
ngspice day3_inv_vtc_Wp084_Wn036.spice
```
Inside the Ngspice prompt:
```spice
plot out vs time in
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/51b21290-5943-44bf-bd39-26a634db537f" />

##### Propagation Delay Calculations (Measured at $50\%\ V_{dd} = 0.9\text{ V}$)
Using Ngspice right-click cursor readouts on the `in` (blue) and `out` (red) waveforms:

* **1. Fall Propagation Delay ($t_{pHL}$ — Output High-to-Low Transition):**
  * **Input rising $50\%$ crossing ($t_{\text{in,rise}}$):** $4.05\text{ ns}$ (`x0 = 4.05e-09, y0 = 0.9`)
  * **Output falling $50\%$ crossing ($t_{\text{out,fall}}$):** $4.33481\text{ ns}$ (`x0 = 4.33481e-09, y0 = 0.9`)
  $$t_{pHL} = t_{\text{out,fall}} - t_{\text{in,rise}} = 4.33481\text{ ns} - 4.05\text{ ns} = 0.28481\text{ ns} = \mathbf{284.81\text{ ps}}$$

* **2. Rise Propagation Delay ($t_{pLH}$ — Output Low-to-High Transition):**
  * **Input falling $50\%$ crossing ($t_{\text{in,fall}}$):** $2.15034\text{ ns}$ (`x0 = 2.15034e-09, y0 = 0.90027`)
  * **Output rising $50\%$ crossing ($t_{\text{out,rise}}$):** $2.48299\text{ ns}$ (`x0 = 2.48299e-09, y0 = 0.90027`)
  $$t_{pLH} = t_{\text{out,rise}} - t_{\text{in,fall}} = 2.48299\text{ ns} - 2.15034\text{ ns} = 0.33265\text{ ns} = \mathbf{332.65\text{ ps}}$$

* **3. Average Propagation Delay ($t_p$):**
  $$t_p = \frac{t_{pHL} + t_{pLH}}{2} = \frac{284.81\text{ ps} + 332.65\text{ ps}}{2} = \mathbf{308.73\text{ ps}}$$

