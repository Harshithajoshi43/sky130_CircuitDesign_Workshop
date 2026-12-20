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


  ---

### Part 2: Static Behavior Evaluation — CMOS Inverter Robustness

---

### Lecture 1: Switching Threshold ($V_M$) & Transistor Sizing Impact

#### 1. Definition of Switching Threshold ($V_M$)
* The **Switching Threshold ($V_M$)** is defined as the exact point on the Voltage Transfer Characteristic (VTC) curve where the input voltage equals the output voltage:
  $$V_{\text{in}} = V_{\text{out}} = V_M$$
* Graphically, $V_M$ is located at the intersection of the CMOS VTC curve ($V_{\text{out}}$ vs. $V_{\text{in}}$) and the unity-gain line $V_{\text{out}} = V_{\text{in}}$.
* At $V_{\text{in}} = V_{\text{out}} = V_M$, **both the PMOS and NMOS transistors operate in saturation** simultaneously, and the steady-state current satisfies:
  $$I_{dsP} = -I_{dsN} \quad \Longleftrightarrow \quad I_{dsP} + I_{dsN} = 0$$

<img width="1303" height="447" alt="image" src="https://github.com/user-attachments/assets/fcdcb39c-503b-4238-a2f0-e0c88f6ae3ed" />

#### 2. Effect of PMOS/NMOS Sizing on $V_M$ ($V_{dd} = 2.5\text{ V}$, $L_n = L_p = 0.25\ \mu\text{m}$)
Because hole mobility ($\mu_p$) is lower than electron mobility ($\mu_n$), making PMOS and NMOS the same width shifts $V_M$ below $V_{dd}/2$. Widening the PMOS relative to the NMOS pulls $V_M$ up toward the ideal midpoint ($V_{dd}/2 = 1.25\text{ V}$):

| Device Sizing | Aspect Ratios | Measured Switching Threshold ($V_M$) | Observation |
| :--- | :--- | :---: | :--- |
| **$W_n = W_p = 0.375\ \mu\text{m}$** (Equal widths) | $\dfrac{W_n}{L_n} = \dfrac{W_p}{L_p} = 1.5$ | **$V_M \approx 0.98\text{ V}$** | NMOS is stronger than equal-width PMOS, pulling $V_M$ lower ($< V_{dd}/2$). |
| **$W_n = 0.375\ \mu\text{m},\, W_p = 0.9375\ \mu\text{m}$** ($W_p = 2.5\, W_n$) | $\dfrac{W_n}{L_n} = 1.5,\quad \dfrac{W_p}{L_p} = 3.75$ | **$V_M \approx 1.2\text{ V}$** | Increasing $W_p$ strengthens the PMOS pull-up network and shifts $V_M$ closer to $V_{dd}/2 = 1.25\text{ V}$. |

<img width="1548" height="656" alt="image" src="https://github.com/user-attachments/assets/3959faa0-c4bb-4fc9-ab4d-e16813b7c304" />

---

### Lecture 2: Analytical Expression for $V_M$ as a Function of $(W/L)_p$ and $(W/L)_n$

#### 1. Short-Channel Drain Current Setup (Velocity Saturation)
For short-channel devices ($L = 0.25\ \mu\text{m}$), both transistors operate in **velocity saturation** at $V_{\text{in}} = V_{\text{out}} = V_M$. Ignoring the channel length modulation term $(1 + \lambda V_{ds})$ for first-order hand analysis:

$$I_d = \mu C_{ox} \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{dsat} - \frac{V_{dsat}^2}{2} \right]$$

Substituting **$V_{\text{in}} = V_M$** into the NMOS ($V_{gsN} = V_M$) and PMOS ($V_{gsP} = V_M - V_{dd}$) current equations:

* **NMOS Drain Current ($I_{dsn}$):**
  $$I_{dsn} = k_n \left[ (V_M - V_{tn}) V_{dsatn} - \frac{V_{dsatn}^2}{2} \right]$$

* **PMOS Drain Current ($I_{dsp}$):**
  $$I_{dsp} = k_p \left[ (V_M - V_{dd} - V_{tp}) V_{dsatp} - \frac{V_{dsatp}^2}{2} \right]$$
  *(Note: For PMOS, $V_{tp} < 0$ and $V_{dsatp} < 0$, making the product $(V_M - V_{dd} - V_{tp})V_{dsatp} > 0$, while $-\frac{V_{dsatp}^2}{2}$ carries the negative sign of $I_{dsp}$.)*

#### 2. Equating Currents ($I_{dsp} + I_{dsn} = 0$) & Solving for $V_M$
Setting $I_{dsp} + I_{dsn} = 0$:

$$k_p \left[ (V_M - V_{dd} - V_{tp}) V_{dsatp} - \frac{V_{dsatp}^2}{2} \right] + k_n \left[ (V_M - V_{tn}) V_{dsatn} - \frac{V_{dsatn}^2}{2} \right] = 0$$

Solving this linear equation for **$V_M$** (assuming symmetric thresholds and saturation velocities, $|V_{tp}| \approx V_{tn}$ and $|V_{dsatp}| \approx V_{dsatn}$, or grouping the transconductance-velocity ratio $R$):

$$V_M = \frac{R \cdot V_{dd}}{1 + R}$$

Where the **drive-strength ratio ($R$)** is defined as:

$$R = \frac{k_p \cdot V_{dsatp}}{k_n \cdot V_{dsatn}} = \frac{\left(\dfrac{W_p}{L_p}\right) k_p' \cdot V_{dsatp}}{\left(\dfrac{W_n}{L_n}\right) k_n' \cdot V_{dsatn}}$$

* **Key Design Insights from $V_M = \dfrac{R \cdot V_{dd}}{1 + R}$:**
  1. When **$R = 1$** (matched PMOS and NMOS drive strengths), $V_M = \dfrac{1 \cdot V_{dd}}{1 + 1} = \dfrac{V_{dd}}{2}$ (ideal symmetric switching threshold).
  2. Increasing **$(W_p / L_p)$** increases $R$, which **increases $V_M$** (as verified in SPICE: $V_M$ rises from $0.98\text{ V}$ to $1.2\text{ V}$ when $W_p$ increases from $0.375\ \mu\text{m}$ to $0.9375\ \mu\text{m}$).
  3. Increasing **$(W_n / L_n)$** decreases $R$, which **decreases $V_M$**.

### 🔹 Lecture 3: Analytical Derivation of Required PMOS-to-NMOS Sizing Ratio

#### 1. Rearranging the Current Balance Equation for $(W_p / L_p) / (W_n / L_n)$
In Lecture 2, we derived $V_M$ for a given transistor sizing. Conversely, a circuit designer often wants to **set a target switching threshold ($V_M$)** (such as $V_{dd}/2$) and calculate the exact ratio of PMOS size $(W_p/L_p)$ to NMOS size $(W_n/L_n)$ required to achieve it.

Starting from the current equality at $V_{\text{in}} = V_{\text{out}} = V_M$:

$$I_{dsp} + I_{dsn} = 0$$

$$k_p \left[ (V_M - V_{dd} - V_{tp}) V_{dsatp} - \frac{V_{dsatp}^2}{2} \right] + k_n \left[ (V_M - V_{tn}) V_{dsatn} - \frac{V_{dsatn}^2}{2} \right] = 0$$

Moving the PMOS term to the right-hand side and factoring out the negative signs (using magnitude notation $|V_{tp}| = V_t$ and $|V_{dsatp}| = V_{dsatp}$):

$$k_n \cdot V_{dsatn} \left[ (V_M - V_t) - \frac{V_{dsatn}}{2} \right] = k_p \cdot V_{dsatp} \left[ (-V_M + V_{dd} + V_t) + \frac{V_{dsatp}}{2} \right]$$

Expanding $k_p = \left(\frac{W_p}{L_p}\right) k_p'$ and $k_n = \left(\frac{W_n}{L_n}\right) k_n'$, and isolating the geometric aspect ratio on the left-hand side:

$$\frac{\left(\dfrac{W_p}{L_p}\right)}{\left(\dfrac{W_n}{L_n}\right)} = \frac{k_n' \cdot V_{dsatn} \left[ (V_M - V_t) - \dfrac{V_{dsatn}}{2} \right]}{k_p' \cdot V_{dsatp} \left[ (-V_M + V_{dd} + V_t) + \dfrac{V_{dsatp}}{2} \right]}$$

* **Design Takeaway:** Once the target $V_M$ and technology parameters ($k_n'$, $k_p'$, $V_t$, $V_{dsatn}$, $V_{dsatp}$) are known, this closed-form expression directly gives the required **PMOS-to-NMOS sizing ratio**.

---

### 🔹 Lectures 4 & 5: Static & Dynamic Simulation Across Increasing PMOS Widths

#### 1. Sweep Experiment ($W_p / L_p = x \cdot W_n / L_n$ for $x = 1 \text{ to } 5$)
By keeping the NMOS size fixed ($W_n / L_n = 1.5$) and stepping the PMOS aspect ratio from $1\times$ to $5\times$ the NMOS aspect ratio in SPICE (with $V_{dd} = 2.5\text{ V}$), we observe both the **static switching threshold ($V_M$)** and the **dynamic rise/fall propagation delays**:

| PMOS Aspect Ratio ($W_p / L_p$) | Multiplier ($x \cdot W_n / L_n$) | Rise Delay ($t_{pLH}$) | Fall Delay ($t_{pHL}$) | Switching Threshold ($V_M$) | Design Classification |
| :---: | :---: | :---: | :---: | :---: | :--- |
| $W_p / L_p$ | **$1 \cdot (W_n / L_n)$** | $148\text{ ps}$ | $71\text{ ps}$ | $0.99\text{ V}$ | Regular inverter/buffer (weak pull-up) |
| **$W_p / L_p$** | **$2 \cdot (W_n / L_n)$** | **$80\text{ ps}$** | **$76\text{ ps}$** | **$1.20\text{ V}$** | **Clock inverter/buffer** (matched rise & fall delays, $V_M \approx V_{dd}/2$) |
| $W_p / L_p$ | **$3 \cdot (W_n / L_n)$** | $57\text{ ps}$ | $80\text{ ps}$ | $1.25\text{ V}$ | Regular data-path inverter/buffer |
| $W_p / L_p$ | **$4 \cdot (W_n / L_n)$** | $45\text{ ps}$ | $84\text{ ps}$ | $1.35\text{ V}$ | Skewed high-drive pull-up cell |
| $W_p / L_p$ | **$5 \cdot (W_n / L_n)$** | $37\text{ ps}$ | $88\text{ ps}$ | $1.40\text{ V}$ | Strongly skewed pull-up cell |

#### 2. Key Circuit Trends from the Table
1. **Rise Delay ($t_{pLH}$) Decreases ($148\text{ ps} \to 37\text{ ps}$):** Widening the PMOS reduces its ON-resistance ($R_{\text{ON,PMOS}} \propto 1/W_p$), charging the output load capacitance much faster.
2. **Fall Delay ($t_{pHL}$) Slightly Increases ($71\text{ ps} \to 88\text{ ps}$):** Widening the PMOS adds extra drain diffusion capacitance ($C_{db,p}$) to the output node, which the fixed-size NMOS must discharge during a high-to-low transition.
3. **Switching Threshold ($V_M$) Increases ($0.99\text{ V} \to 1.40\text{ V}$):** A stronger PMOS pulls the VTC curve to the right, increasing $V_M$.

---

### 🔹 Lecture 6: Applications of CMOS Inverter Sizing in Clock Networks & STA

#### 1. Why Clock Buffers Require Matched Rise and Fall Delays ($W_p / L_p \approx 2 \text{ to } 2.5 \times W_n / L_n$)
* **Device Physics Imbalance:** Because hole mobility is roughly $2.5\times$ lower than electron mobility, an equal-sized PMOS has roughly $2.5\times$ higher ON-resistance than an NMOS (e.g., at $0.25\ \mu\text{m}$ and $1\text{ V}$, if $R_{\text{ON}}(\text{NMOS}) = 40\ \text{k}\Omega$, then $R_{\text{ON}}(\text{PMOS}) \approx 100\ \text{k}\Omega$).
* **Preventing Pulse-Width Distortion in H-Tree Clock Networks:**
  * A **Clock Buffer** consists of two inverters back-to-back.
  * When a clock pulse propagates down a multi-stage **H-Tree** to sequential flip-flops, an unequal rise and fall delay causes one edge to move faster than the other—shrinking or stretching the **clock pulse width** and distorting the **duty cycle** until the pulse can vanish completely.
  * Sizing the PMOS at **$W_p / L_p \approx 2 \cdot (W_n / L_n)$** equalizes the pull-up and pull-down resistances ($R_{\text{ON,PMOS}} \approx R_{\text{ON,NMOS}} = R$), ensuring **High-to-Low Delay ($D_1$) = Low-to-High Delay ($D_1$)** so both **Clock Skew** and **Pulse Width / Duty Cycle** remain intact across the entire chip.

#### 2. Clock Buffers vs. Regular Data-Path Cells in Static Timing Analysis (STA)
In single-clock setup timing analysis:
$$\text{Data Arrival Time} < \text{Data Required Time}$$
$$(\Theta + \Delta_1) < (T + \Delta_2 + 3x) - S - SU$$
*(Where $\Theta$ is launch-to-Q + combinational data-path delay, $\Delta_1$ and $\Delta_2$ are clock tree latencies, $x$ is useful clock buffer skew, $S$ is clock uncertainty/jitter, and $SU$ is flip-flop setup time.)*
<img width="936" height="999" alt="image" src="https://github.com/user-attachments/assets/b59fabda-ff9e-44da-ad1c-0082c27224fd" />

* **Clock Network Cells (`C` buffers/inverters):** Must use **symmetric sizing** ($W_p/L_p \approx 2\,W_n/L_n$, $t_{pLH} \approx t_{pHL}$, $V_M \approx V_{dd}/2$) to preserve clock duty cycle, minimize skew, and guarantee clean edge transitions.
* **Data-Path Cells (combinational logic between Launch and Capture Flops):** Can use **regular/asymmetric sizing** ($W_p/L_p = 1\times, 3\times, 4\times, \text{or } 5\times W_n/L_n$) because data signals only need to arrive before the setup window—allowing STA/synthesis tools to trade off rise delay, fall delay, area, and power to meet timing slack.

<img width="1918" height="1080" alt="image" src="https://github.com/user-attachments/assets/1346d485-3aa2-4527-b999-8f4071c50803" />


