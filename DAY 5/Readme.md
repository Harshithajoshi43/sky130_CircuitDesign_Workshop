---

## Day 5: Power Supply & Device Variation Robustness Evaluation

### Part 1: Static & Dynamic Behavior — Power Supply Scaling ($V_{dd}$)

---

### 🔹 Lecture 1: Smart SPICE Scripting & Supply Voltage Scaling Setup

#### 1. Multi-Supply DC Sweep Experiment (`dc1` through `dc5`)
Instead of running separate SPICE decks for each supply voltage, a `.control` loop sweeps $V_{dd}$ across multiple discrete levels—**$2.5\text{ V}$ (`dc1`), $2.0\text{ V}$ (`dc2`), $1.5\text{ V}$ (`dc3`), $1.0\text{ V}$ (`dc4`), and $0.5\text{ V}$ (`dc5`)**—for a fixed CMOS inverter ($W_p = 0.9375\ \mu\text{m},\, W_n = 0.375\ \mu\text{m}$).

#### 2. Effect of Scaling $V_{dd}$ ($2.5\text{ V} \to 1\text{ V} \to 0.5\text{ V}$) on the VTC
* Regardless of the supply level (as long as $V_{dd} > V_{tn} + |V_{tp}|$), the inverter still passes through the same five operating regions:
  1. **PMOS `linear`, NMOS `off`** ($V_{\text{out}} = V_{dd}$)
  2. **PMOS `linear`, NMOS `sat`**
  3. **PMOS `sat`, NMOS `sat`** (steep transition region around $V_M$)
  4. **PMOS `sat`, NMOS `linear`**
  5. **PMOS `off`, NMOS `linear`** ($V_{\text{out}} = 0\text{ V}$)
* **Noise Margin Compression:** Scaling $V_{dd}$ downward shrinks the absolute width of $NM_H$ and $NM_L$, reducing noise immunity against crosstalk and supply droop.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/330a9906-50ab-4646-8fc1-29b8f352f290" />

---

### 🔹 Lecture 2: Advantages & Trade-Offs of Power Supply Scaling

Scaling $V_{dd}$ down from **$2.5\text{ V}$** to **$0.5\text{ V}$** produces three major circuit-level effects:

#### 1. Advantage 1: Higher Voltage Gain ($|\text{Gain}|$) in the Transition Region
* **Measured Small-Signal Voltage Gain ($|A_v| = \left|\frac{dV_{\text{out}}}{dV_{\text{in}}}\right|$ at $V_M$):**
  * At **$V_{dd} = 2.5\text{ V}$ (`dc1`)**: $|\text{gain}| = \mathbf{7.38}$
  * At **$V_{dd} = 0.5\text{ V}$ (`dc5`)**: $|\text{gain}| = \mathbf{11.53}$ (**$56\%$ improvement in gain**)
* **Why Gain Increases:** At lower $V_{dd}$, the drain-to-source voltage $V_{ds}$ across both transistors is smaller, reducing channel length modulation ($\lambda V_{ds}$), increasing output resistance ($r_o$), and sharpening the VTC transition slope—making lower $V_{dd}$ attractive for high-gain analog inverter stages.

#### 2. Advantage 2: Massive Switching Energy Reduction ($96\%$ Reduction)
* Dynamic switching energy per cycle is proportional to the square of the supply voltage:
  $$E = \frac{1}{2} C_L V_{dd}^2$$
* **Comparison ($V_{dd} = 2.5\text{ V} \to 0.5\text{ V}$):**
  * At $V_{dd} = 2.5\text{ V}$: $E_{2.5\text{V}} = \frac{1}{2} C (2.5)^2 = 3.125\,C$
  * At $V_{dd} = 0.5\text{ V}$: $E_{0.5\text{V}} = \frac{1}{2} C (0.5)^2 = 0.125\,C$
  * **Energy Savings:**
    $$\frac{3.125 - 0.125}{3.125} = \frac{3.0}{3.125} = \mathbf{96\% \text{ energy reduction}}$$

#### 3. Critical Trade-Off / Disadvantage: Severe Delay Degradation & Functional Failure at Very Low $V_{dd}$
* **At Nominal Supply ($V_{dd} = 2.5\text{ V}$):**
  * Rise delay $t_{pLH} = \mathbf{66\text{ ps}}$, Fall delay $t_{pHL} = \mathbf{78\text{ ps}}$ (fast, clean rail-to-rail switching).
* **At Ultra-Low Supply ($V_{dd} = 0.5\text{ V}$):**
  * Because the gate overdrive $(V_{dd} - V_t)$ becomes tiny (approaching the transistor threshold voltage $V_t \approx 0.45\text{ V}$), the transistor ON-resistance ($R_{\text{ON}} \propto \frac{1}{V_{dd} - V_t}$) skyrockets.
  * In the transient simulation at $V_{dd} = 0.5\text{ V}$ ($500\text{ mV}$) with a $4\text{ ns}$ input clock period, the output waveform (`out`, green) cannot charge or discharge fast enough within a clock half-cycle—failing to reach $500\text{ mV}$ or $0\text{ V}$ and causing **functional timing failure** (undefined rise/fall delays).

| Metric | $V_{dd} = 2.5\text{ V}$ (`dc1`) | $V_{dd} = 0.5\text{ V}$ (`dc5`) | Impact of Scaling $V_{dd}$ Down |
| :--- | :---: | :---: | :--- |
| **Voltage Gain ($|\text{Gain}|$)** | $7.38$ | $11.53$ | **$+56\%$ higher gain** (sharper VTC transition) |
| **Dynamic Energy ($\frac{1}{2}CV_{dd}^2$)** | $\frac{1}{2}C(2.5)^2$ | $\frac{1}{2}C(0.5)^2$ | **$-96\%$ energy reduction** (major low-power benefit) |
| **Propagation Delay ($t_{pLH} / t_{pHL}$)** | $66\text{ ps} / 78\text{ ps}$ | Fails to settle within cycle | **Severe slowdown** ($R_{\text{ON}}$ increases sharply as $V_{dd} \to V_t$) |
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ac9bd3e4-f8a7-4949-94f3-17cdf4709e00" />

---

### Day 5 (Part 1) Lab: Sky130 CMOS Inverter Supply Scaling & Gain Measurement

#### 1. Objective
Use a **Smart SPICE `.control` `dowhile` loop** with the `alter` command to automatically sweep the supply voltage $V_{dd}$ from **$1.8\text{ V}$ down to $0.8\text{ V}$** in steps of **$0.2\text{ V}$** (`dc1` through `dc6`), plot all six VTC curves simultaneously, and compute the voltage gain ($|\Delta V_{\text{out}} / \Delta V_{\text{in}}|$) across the transition region (`up` to `down`) for each colored curve.

#### 2. Smart SPICE Netlist
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

.control
let powersupply = 1.8
alter Vdd = powersupply
let voltagesupplyvariation = 0
dowhile voltagesupplyvariation < 6
    dc Vin 0 1.8 0.01
    let powersupply = powersupply - 0.2
    alter Vdd = powersupply
    let voltagesupplyvariation = voltagesupplyvariation + 1
end

plot dc1.out vs in dc2.out vs in dc3.out vs in dc4.out vs in dc5.out vs in dc6.out vs in xlabel "input voltage(V)" ylabel "output voltage(V)" title "Inveter dc characteristics as a function of supply voltage"
.endc

.end
```

#### 3. How the Smart SPICE `.control` Loop Works
* **`let powersupply = 1.8` & `alter Vdd = powersupply`:** Initializes `Vdd` to $1.8\text{ V}$ before the first sweep.
* **`dowhile voltagesupplyvariation < 6`:** Runs six consecutive `.dc Vin 0 1.8 0.01` sweeps, automatically storing each run in `dc1`, `dc2`, `dc3`, `dc4`, `dc5`, and `dc6`.
* **Stepping $V_{dd}$:** After each DC sweep, `powersupply` is decremented by `0.2` and pushed into the circuit via `alter Vdd = powersupply` ($1.8\text{ V} \to 1.6\text{ V} \to 1.4\text{ V} \to 1.2\text{ V} \to 1.0\text{ V} \to 0.8\text{ V}$).

#### 4. Transition-Region Voltage Gain Calculations ($|A_v| = \left|\frac{y_2 - y_1}{x_2 - x_1}\right|$)

##### Nominal Supply ($V_{dd} = 1.8\text{ V}$ — `dc1.out`, Red) Terminal Cursor Measurement
* **Upper Transition Knee (`up`):** `x1 = 0.773333 V`, `y1 = 1.70612 V`
* **Lower Transition Knee (`down`):** `x2 = 0.991111 V`, `y2 = 0.0897959 V`
* **Voltage Gain Calculation:**
  $$\Delta y = y_2 - y_1 = 0.0897959 - 1.70612 = -1.6163241\text{ V}$$
  $$\Delta x = x_2 - x_1 = 0.991111 - 0.773333 = 0.217778\text{ V}$$
  $$|A_v| = \left|\frac{-1.6163241}{0.217778}\right| = \mathbf{7.42}$$

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ede27ebc-6a3c-4bcc-a1ab-3b0476c5d364" />

##### Comparison Across All Supply Voltages (`dc1.out` to `dc6.out`)

| Sweep Plot & Curve Color | Supply $V_{dd}$ | Upper Point $(x_1, y_1)$ (`up`) | Lower Point $(x_2, y_2)$ (`down`) | $\Delta y = y_2 - y_1$ | $\Delta x = x_2 - x_1$ | Voltage Gain $\|A_v\| = \|\Delta y / \Delta x\|$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`dc1.out`** (Red — *Cursor*) | **$1.8\text{ V}$** | $(0.773333\text{ V},\, 1.70612\text{ V})$ | $(0.991111\text{ V},\, 0.0897959\text{ V})$ | $-1.61632\text{ V}$ | $+0.21778\text{ V}$ | **$\mathbf{7.42}$** |
| **`dc2.out`** (Blue) | **$1.6\text{ V}$** | $(0.75\text{ V},\, 1.35\text{ V})$ | $(0.83\text{ V},\, 0.25\text{ V})$ | $-1.10\text{ V}$ | $+0.08\text{ V}$ | **$\mathbf{13.75}$** |
| **`dc3.out`** (Orange) | **$1.4\text{ V}$** | $(0.66\text{ V},\, 1.20\text{ V})$ | $(0.73\text{ V},\, 0.20\text{ V})$ | $-1.00\text{ V}$ | $+0.07\text{ V}$ | **$\mathbf{14.29}$** |
| **`dc4.out`** (Green) | **$1.2\text{ V}$** | $(0.58\text{ V},\, 1.05\text{ V})$ | $(0.64\text{ V},\, 0.15\text{ V})$ | $-0.90\text{ V}$ | $+0.06\text{ V}$ | **$\mathbf{15.00}$** |
| **`dc5.out`** (Pink) | **$1.0\text{ V}$** | $(0.51\text{ V},\, 0.90\text{ V})$ | $(0.555\text{ V},\, 0.10\text{ V})$ | $-0.80\text{ V}$ | $+0.045\text{ V}$ | **$\mathbf{17.78}$** |
| **`dc6.out`** (Brown) | **$0.8\text{ V}$** | $(0.435\text{ V},\, 0.72\text{ V})$ | $(0.47\text{ V},\, 0.08\text{ V})$ | $-0.64\text{ V}$ | $+0.035\text{ V}$ | **$\mathbf{18.29}$** |

#### 5. Key Takeaways
* **Gain Increases as $V_{dd}$ Scales Down:** Lowering $V_{dd}$ from $1.8\text{ V}$ to $0.8\text{ V}$ sharpens the VTC transition slope and boosts small-signal voltage gain ($7.42 \to 18.29$) because smaller $V_{ds}$ reduces channel length modulation and increases transistor output resistance ($r_o$).
* **Switching Threshold Shift:** As $V_{dd}$ scales down from $1.8\text{ V}$ to $0.8\text{ V}$, $V_M$ tracks $V_{dd}/2$ closely ($0.88\text{ V} \to 0.79\text{ V} \to 0.69\text{ V} \to 0.61\text{ V} \to 0.53\text{ V} \to 0.45\text{ V}$).

---

### Part 2: Static Behavior Evaluation — Device Variation

---

### 🔹 Lecture 1: Sources of Variation — Etching & Lithography Effects ($W$ and $L$)

#### 1. From Single Inverter Layout to an Inverter Chain
* In a standard CMOS inverter stick diagram / layout:
  * **Vertical red strip (`Poly`):** Forms the shared **Poly Gate** crossing both diffusion regions.
  * **Top horizontal diffusion (`P Diff`):** Forms the **PMOS** connected to the $V_{dd}$ rail.
  * **Bottom horizontal diffusion (`N Diff`):** Forms the **NMOS** connected to the $V_{ss}$ rail.
  * The overlap of **Poly** over **Diffusion** defines the transistor's **Channel Length ($L$)** (width of the poly strip) and **Channel Width ($W$)** (width of the diffusion region).
* In real VLSI circuits (such as a multi-stage **inverter chain** between a Launch Flip-Flop `FF` and a Capture Flip-Flop `FF`), multiple inverters are placed side-by-side in a dense array.

<img width="1227" height="435" alt="image" src="https://github.com/user-attachments/assets/2ad2311e-f511-4207-a828-f5241e47c5bf" />

#### 2. Ideal Mask vs. Actual Fabricated Mask (Etching & Proximity Effects)
* **Boundary vs. Interior Gates:** Gates located in the **middle** of an inverter chain have identical neighboring structures on both sides, whereas gates at the **outer edges** experience an asymmetric local environment.
* **Non-Uniform Etching & Lithography:** Because of variations in surrounding pattern density during photolithography and chemical etching:
  * **Ideal Mask:** Produces sharp, perfectly rectangular poly and diffusion edges with exact drawn dimensions $W$ and $L$.
  * **Actual Mask:** Produces rough, uneven edges where both **effective channel width ($W$)** and **effective channel length ($L$)** deviate from their nominal drawn values across different instances on the same die.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ad854e5c-d4ee-4c71-9db5-1a8257f3f763" />

#### 3. Impact on Drain Current ($I_d$) and Circuit Timing
* Looking at the MOSFET drain current equation:
  $$I_d = \mu C_{ox} \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right]$$
* Any process-induced variation in **$W$** or **$L$** directly alters the **$\left(\frac{W}{L}\right)$** aspect ratio, causing **drain current ($I_d$)**—and therefore **cell propagation delay** and **switching threshold ($V_M$)**—to vary from gate to gate across the chip.
<img width="1434" height="729" alt="image" src="https://github.com/user-attachments/assets/f7d5a3d0-0a0e-4ef2-9226-387606326334" />
---

### 🔹 Lecture 2: Sources of Variation — Gate Oxide Thickness ($t_{ox}$)

#### 1. Ideal Oxidation Process vs. Actual Oxidation Process
* Beneath the poly-silicon/metal gate lies a thin insulating layer of **gate oxide ($\text{SiO}_2$)** of thickness **$t_{ox}$** separating the gate from the P-substrate channel.
* **Ideal Oxidation Process:** Grows a perfectly uniform oxide layer of constant thickness $t_{ox}$ across every transistor on the wafer.
* **Actual Oxidation Process:** Thermal and chemical oxidation across a large silicon wafer introduces microscopic surface unevenness, causing **$t_{ox}$ to vary** from transistor to transistor.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bfa9373b-73b0-4a2a-abec-68273147b408" />

#### 2. Impact of $t_{ox}$ Variation on Drain Current ($I_d$)
* Recall that the gate oxide capacitance per unit area is inversely proportional to oxide thickness:
  $$C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}$$
* Substituting $C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}$ into the drain current equation highlights the direct sensitivity to $t_{ox}$:
  $$I_d = \mu \frac{\varepsilon_{ox}}{t_{ox}} \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right]$$
* **Key Takeaway:** Variations in **$t_{ox}$** directly alter **$C_{ox}$** (as well as threshold voltage $V_t$), changing the transistor's **drain current ($I_d$)**, **ON-resistance**, and **VTC switching characteristics** across process corners.

  ---

### 🔹 Lecture 3: Smart SPICE Sweep Across Device Strength Corners

#### 1. Simulating Extreme Device Variations (`dc1` through `dc5`)
To observe how process-induced variations in transistor width ($W$) and oxide thickness ($t_{ox}$) affect static inverter behavior, we sweep the device sizes in Smart SPICE across five discrete steps (`dc1.out` to `dc5.out`) at $V_{dd} = 2.5\text{ V}$—transitioning from a **Strong PMOS – Weak NMOS** configuration to a **Weak PMOS – Strong NMOS** configuration:

* **PMOS Width ($W_p$):** Swept downward from **$1.875\ \mu\text{m} \to 0.375\ \mu\text{m}$**
* **NMOS Width ($W_n$):** Swept upward from **$0.375\ \mu\text{m} \to 1.875\ \mu\text{m}$**

| Curve | Configuration Corner | $W_p$ ($\mu\text{m}$) | $W_n$ ($\mu\text{m}$) | Switching Threshold ($V_M$) | VTC Curve Position |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`dc1.out`** (Green) | **Strong PMOS – Weak NMOS** (`SF` / Slow-N Fast-P) | $1.875$ | $0.375$ | **$\approx 1.38\text{ V}$** ($> V_{dd}/2$) | Shifted furthest to the **right** |
| **`dc2.out`** (Red) | Moderately Strong PMOS | Intermediate | Intermediate | $\approx 1.18\text{ V}$ | Right of center |
| **`dc3.out`** (Blue) | Balanced / Nominal (`TT`) | Intermediate | Intermediate | $\approx 1.02\text{ V}$ | Near center |
| **`dc4.out`** (Yellow) | Moderately Strong NMOS | Intermediate | Intermediate | $\approx 0.88\text{ V}$ | Left of center |
| **`dc5.out`** (Pink) | **Weak PMOS – Strong NMOS** (`FS` / Fast-N Slow-P) | $0.375$ | $1.875$ | **$\approx 0.76\text{ V}$** ($< V_{dd}/2$) | Shifted furthest to the **left** |

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b5b1e293-e29c-416d-9299-c5064b0a8350" />

---

### 🔹 Lecture 4: Conclusion — Impact of Device Variation on $V_M$, $NM_H$, and $NM_L$

Plotting the unity-gain line ($V_{\text{out}} = V_{\text{in}}$) and marking the $\text{Slope} = -1$ knee points across all five curves (`dc1.out` to `dc5.out`) highlights three critical robustness effects caused by device variation:

1. **Large Shift in Switching Threshold ($V_M$):**
   * Moving from **Strong PMOS – Weak NMOS (`dc1.out`)** to **Weak PMOS – Strong NMOS (`dc5.out`)** shifts the VTC curve dramatically to the left, dropping $V_M$ from **$\approx 1.38\text{ V}$ down to $\approx 0.76\text{ V}$** (a **$\Delta V_M \approx 0.62\text{ V}$** spread across corners).
2. **Variation in Noise Margin High ($NM_H$):**
   * In the **Strong PMOS – Weak NMOS (`dc1.out`)** corner, the upper unity-gain knee ($V_{OH}$) drops lower and $V_{IH}$ shifts right, compressing **$NM_H$** compared to the Weak PMOS – Strong NMOS (`dc5.out`) corner.
3. **Variation in Noise Margin Low ($NM_L$):**
   * Conversely, in the **Weak PMOS – Strong NMOS (`dc5.out`)** corner, $V_{IL}$ shifts far to the left ($\approx 0.65\text{ V}$), significantly shrinking **$NM_L$** compared to the Strong PMOS – Weak NMOS (`dc1.out`) corner ($V_{IL} \approx 1.25\text{ V}$).
4. **Core VLSI Sign-Off Takeaway:**
   * A CMOS gate cannot be validated only at the nominal Typical-Typical (`TT`) corner—designers must verify static noise margins ($NM_H$, $NM_L$) and timing across **Fast/Slow process corners** (`FF`, `SS`, `SF`, `FS`) to guarantee reliable operation under manufacturing variations.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8be2a8ad-215f-45c1-b274-93848605af44" />

---

### Day 5 (Part 2) Lab: Measuring Sky130 CMOS Inverter Switching Threshold ($V_M$)

#### 1. Objective
Simulate the Voltage Transfer Characteristic (VTC) of a **Sky130 CMOS Inverter** ($W_p = 7\ \mu\text{m},\, W_n = 0.42\ \mu\text{m},\, L = 0.15\ \mu\text{m}$ at $V_{dd} = 1.8\text{ V}$) in Ngspice and determine its exact **switching threshold ($V_M$)** where $V_{\text{out}} = V_{\text{in}}$.

#### 2. SPICE Netlist
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=7 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.42 l=0.15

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

#### 3. Execution & Plotting
1. Run the simulation in Ngspice:
   ```bash
   ngspice <filename>.spice
   ```
2. Inside the interactive `ngspice` prompt, plot the VTC curve (and optionally the unity-gain line `in` to spot the intersection directly):
   ```spice
   plot out in vs in
 
   ```

<img width="1726" height="1036" alt="image" src="https://github.com/user-attachments/assets/fe60cfad-4fcb-4af9-a2c0-2687f2faea50" />

3. Zoom into the transition region around $850\text{ mV} \text{ to } 900\text{ mV}$ to read where $V_{\text{out}} = V_{\text{in}}$.

#### 4. Switching Threshold ($V_M$) Measurement & Calculation
From the zoomed-in VTC waveform around the switching region:
* **At $V_{\text{in}} = 870.0\text{ mV}$ ($0.870\text{ V}$):** $V_{\text{out}} = 0.950\text{ V}$ ($V_{\text{out}} > V_{\text{in}}$)
* **At $V_{\text{in}} = 880.0\text{ mV}$ ($0.880\text{ V}$):** $V_{\text{out}} = 0.845\text{ V}$ ($V_{\text{out}} < V_{\text{in}}$)

Interpolating the intersection where $V_{\text{out}} = V_{\text{in}} = V_M$:
* **Slope across the $870\text{ mV} \to 880\text{ mV}$ segment:**
  $$m = \frac{0.845 - 0.950}{0.880 - 0.870} = -10.5$$
* **Switching Threshold ($V_M$):**
  $$V_M \approx \mathbf{0.877\text{ V}}\ (\mathbf{877\text{ mV}})$$

<img width="1726" height="1036" alt="image" src="https://github.com/user-attachments/assets/b1f70426-1b4f-47d5-8459-ce2c7d28c414" />

#### 5. Key Observations
* **Close to Ideal Half-$V_{dd}$ ($0.9\text{ V}$):** Because the PMOS is sized significantly wider than the NMOS ($W_p / W_n = 7 / 0.42 \approx 16.67$), the stronger PMOS pull-up shifts $V_M$ right near $V_{dd}/2$ ($\mathbf{0.877\text{ V}}$ vs. $0.900\text{ V}$).
* **Steep Transition Gain:** The transition slope of $|A_v| \approx 10.5$ around $V_M$ produces a crisp, narrow switching window between Logic `1` ($1.8\text{ V}$) and Logic `0` ($0\text{ V}$).

