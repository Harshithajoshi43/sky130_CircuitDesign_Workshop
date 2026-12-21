---

## Day 4: CMOS Noise Margin Robustness Evaluation

### Part 1: Static Behavior Evaluation — Noise Margins ($NM_H$ and $NM_L$)

---

### 🔹 Lecture 1: Introduction to Noise Margin — Ideal vs. Practical Inverter VTC

#### 1. Ideal Inverter vs. Finite-Slope Inverter
* **Ideal Inverter:**
  * Features an **infinite slope** (vertical transition) at $V_{\text{in}} = V_{dd}/2$.
  * Output switches instantaneously between exact $V_{dd}$ (Logic `1`) and $0\text{ V}$ (Logic `0`) with zero transition width.
* **Practical / Finite-Slope Inverter:**
  * Because real MOSFETs have finite gain, the VTC exhibits a **finite slope** during transition across a non-zero input range between **$V_{IL}$** and **$V_{IH}$**.
  * Output levels do not reach ideal $V_{dd}$ and $0\text{ V}$ until the input settles well past the transition thresholds:
    * **$V_{OH}$ (Output High Voltage):** Any output voltage level between **$V_{OH}$ and $V_{dd}$** is recognized as **Logic `1`**.
    * **$V_{OL}$ (Output Low Voltage):** Any output voltage level between **$0\text{ V}$ and $V_{OL}$** is recognized as **Logic `0`**.
<img width="1295" height="724" alt="image" src="https://github.com/user-attachments/assets/c5e29468-7190-4e21-b8f1-9fd53ddda737" />

---

### 🔹 Lecture 2: Noise Margin Voltage Parameters ($V_{IL}$, $V_{IH}$, $V_{OL}$, $V_{OH}$)

#### 1. Extracting Critical Voltage Points from the Actual CMOS VTC
On the smooth, continuous Voltage Transfer Characteristic ($V_{\text{out}}$ vs. $V_{\text{in}}$) of a real CMOS inverter, the four critical voltage thresholds are defined at the two **unity-gain points where the slope of the VTC equals $-1$** ($\frac{dV_{\text{out}}}{dV_{\text{in}}} = -1$):
<img width="1295" height="724" alt="image" src="https://github.com/user-attachments/assets/950fbcf3-8963-4b0c-aedb-b522bebd172b" />

| Parameter | Full Name | How It Is Defined on the VTC Curve | Logic Meaning |
| :--- | :--- | :--- | :--- |
| **$V_{IL}$** | **Input Low Voltage** | The **lower** input voltage point where $\dfrac{dV_{\text{out}}}{dV_{\text{in}}} = -1$. | Maximum input voltage that the gate still reliably interprets as **Logic `0`**. |
| **$V_{IH}$** | **Input High Voltage** | The **higher** input voltage point where $\dfrac{dV_{\text{out}}}{dV_{\text{in}}} = -1$. | Minimum input voltage that the gate still reliably interprets as **Logic `1`**. |
| **$V_{OH}$** | **Output High Voltage** | Output voltage corresponding to $V_{\text{in}} = V_{IL}$ (typically $\approx V_{dd}$ for static CMOS). | Minimum guaranteed output voltage representing **Logic `1`**. |
| **$V_{OL}$** | **Output Low Voltage** | Output voltage corresponding to $V_{\text{in}} = V_{IH}$ (typically $\approx 0\text{ V}$ for static CMOS). | Maximum guaranteed output voltage representing **Logic `0`**. |

---

### 🔹 Lecture 3: Noise Margin Equations ($NM_H$, $NM_L$), Undefined Region & Noise Bumps

#### 1. Noise Margin Formulas
Noise margin quantifies the maximum allowable spurious noise voltage that can be added to a logic signal without corrupting the logic state at the next gate's input:
* **Noise Margin High ($NM_H$):**
  $$NM_H = V_{OH} - V_{IH}$$
* **Noise Margin Low ($NM_L$):**
  $$NM_L = V_{IL} - V_{OL}$$

#### 2. Logic Regions & The Undefined Region
* **Valid Logic `1` Band ($V_{IH} \leq V \leq V_{dd}$):** Any signal within $NM_H$ is unambiguously treated as **Logic `1`**.
* **Valid Logic `0` Band ($0\text{ V} \leq V \leq V_{IL}$):** Any signal within $NM_L$ is unambiguously treated as **Logic `0`**.
* **Undefined Region ($V_{IL} < V < V_{IH}$):** Any signal falling between $V_{IL}$ and $V_{IH}$ enters the **Undefined Region**—its logic level is **indefinite**, and cascaded gates can enter metastability or switch erroneously.

<img width="1295" height="724" alt="image" src="https://github.com/user-attachments/assets/38f7e4ee-b33d-4251-ad06-89aa88202808" />

#### 3. Noise Margin Summary — Effect of Noise-Induced Bumps
When crosstalk or power-supply noise injects a voltage bump onto a signal line:
* **Case (a) — Small Noise Bump ($V_{OL} \leq V_{\text{bump}} \leq V_{IL}$):**
  * The bump stays entirely within **$NM_L$**. The receiving gate safely interprets the signal as **Logic `0`** and suppresses the noise.
* **Case (b) — Moderate Noise Bump ($V_{IL} < V_{\text{bump}} < V_{IH}$):**
  * The bump crosses above $V_{IL}$ into the **Undefined Region**. The output logic state becomes **undefined / corrupted**.
* **Case (c) — Large Noise Bump ($V_{IH} \leq V_{\text{bump}} \leq V_{OH}$):**
  * The bump crosses all the way into **$NM_H$**, causing the receiving gate to falsely register a **Logic `1` glitch**.
* **Key Rule:** For any signal to be reliably recognized as Logic `0` or Logic `1`, it must remain strictly inside the **$NM_L$** and **$NM_H$** bands, respectively.

<img width="1018" height="488" alt="image" src="https://github.com/user-attachments/assets/f3573d4b-29ef-45d9-8776-871f212c587a" />

---

### 🔹 Lecture 4: Impact of Transistor Sizing on $NM_H$ & $NM_L$ — Digital vs. Analog Design

#### 1. Measuring $NM_H$ and $NM_L$ Across PMOS Sizing ($V_{dd} = 2.5\text{ V}$)
Drawing the two $\text{Slope} = -1$ tangent lines on the SPICE VTC curve for each PMOS-to-NMOS sizing ratio ($W_p/L_p = x \cdot W_n/L_n$) gives the following noise margins and switching thresholds:

| PMOS Aspect Ratio ($W_p / L_p$) | Multiplier ($x \cdot W_n / L_n$) | $NM_H$ (V) | $NM_L$ (V) | Switching Threshold ($V_M$) | Observation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| $W_p / L_p$ | **$1 \cdot (W_n / L_n)$** | $0.30\text{ V}$ | $0.30\text{ V}$ | $0.99\text{ V}$ | Balanced $NM_H = NM_L = 0.30\text{ V}$ |
| $W_p / L_p$ | **$2 \cdot (W_n / L_n)$** | $0.35\text{ V}$ | $0.30\text{ V}$ | $1.20\text{ V}$ | $NM_H$ increases slightly while $NM_L$ stays at $0.30\text{ V}$ |
| $W_p / L_p$ | **$3 \cdot (W_n / L_n)$** | $0.40\text{ V}$ | $0.30\text{ V}$ | $1.25\text{ V}$ | $V_M = V_{dd}/2$; $NM_H$ rises to $0.40\text{ V}$ |
| $W_p / L_p$ | **$4 \cdot (W_n / L_n)$** | $0.42\text{ V}$ | $0.27\text{ V}$ | $1.35\text{ V}$ | VTC shifts right, increasing $NM_H$ at the cost of lowering $NM_L$ |
| $W_p / L_p$ | **$5 \cdot (W_n / L_n)$** | $0.42\text{ V}$ | $0.27\text{ V}$ | $1.40\text{ V}$ | Maximum $NM_H = 0.42\text{ V}$, reduced $NM_L = 0.27\text{ V}$ |

#### 2. Digital Design vs. Analog Design Regions on the VTC Curve
* **Digital Design Focus (Flat Top & Bottom Regions — $NM_H$ and $NM_L$):**
  * Digital designers care primarily about maximizing the **flat high ($V_{OH} \to V_{IH}$) and flat low ($V_{OL} \to V_{IL}$) regions** so that logic `1` and logic `0` states have large noise immunity ($NM_H$ and $NM_L$) against supply droop and crosstalk.
* **Analog Design Focus (Steep Transition Region — High-Gain Linear Amplifier):**
  * Analog designers bias the CMOS inverter right in the **steep middle transition region** (around $V_{\text{in}} \approx V_M$, where both PMOS and NMOS are in saturation), exploiting the steep negative slope ($\frac{dV_{\text{out}}}{dV_{\text{in}}} \ll -1$) to operate the inverter as a **high-gain inverting voltage amplifier**.
<img width="1407" height="1064" alt="image" src="https://github.com/user-attachments/assets/9ed83ada-5beb-42b6-9189-fa7b37c19786" />

---

### Day 4 Lab: Measuring Sky130 CMOS Inverter Noise Margins ($NM_H$ & $NM_L$)

#### 1. Objective
Simulate the Voltage Transfer Characteristic (VTC) of a **Sky130 CMOS Inverter** ($W_p = 1\ \mu\text{m},\, W_n = 0.36\ \mu\text{m},\, L = 0.15\ \mu\text{m}$ at $V_{dd} = 1.8\text{ V}$) in Ngspice, locate the two unity-gain points ($\text{Slope} = -1$), and compute **$NM_H$** and **$NM_L$**.

#### 2. SPICE Netlist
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
2. Inside the interactive `ngspice` prompt, plot the Voltage Transfer Characteristic:
   ```spice
   plot out vs in
   ```
3. Right-click at the two knee points on the VTC curve where the slope equals $-1$ ($\frac{dV_{\text{out}}}{dV_{\text{in}}} = -1$) to read $(V_{IL}, V_{OH})$ and $(V_{IH}, V_{OL})$.

#### 4. Waveform Observations
* **Symmetric & Robust Margins:** Because $W_p = 1\ \mu\text{m}$ ($\approx 2.78 \times W_n$), the switching threshold sits right near $V_{dd}/2 = 0.9\text{ V}$, yielding well-balanced noise margins ($NM_H \approx 0.72\text{ V}$ and $NM_L \approx 0.67\text{ V}$, both around $37\%–40\%$ of $V_{dd}$).
* **Undefined Region:** Only a narrow transition window of $V_{IH} - V_{IL} = 0.9846\text{ V} - 0.7714\text{ V} \approx \mathbf{0.213\text{ V}}$ lies in the undefined logic band.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/98518a76-22a7-4d6b-bd12-01c0bfa35e4a" />

#### 5. Measured Cursor Coordinates & Noise Margin Calculations

| Critical Point on VTC | Ngspice Cursor Readout (`x0`, `y0`) | Parameter Value |
| :--- | :--- | :--- |
| **Upper Unity-Gain Knee** ($\text{Slope} = -1$) | `x0 = 0.771429`, `y0 = 1.70612` | **$V_{IL} = 0.771429\text{ V}$**, **$V_{OH} = 1.70612\text{ V}$** |
| **Lower Unity-Gain Knee** ($\text{Slope} = -1$) | `x0 = 0.984615`, `y0 = 0.0979592` | **$V_{IH} = 0.984615\text{ V}$**, **$V_{OL} = 0.0979592\text{ V}$** |

* **1. Noise Margin High ($NM_H$):**
  $$NM_H = V_{OH} - V_{IH} = 1.70612\text{ V} - 0.984615\text{ V} = \mathbf{0.7215\text{ V}}\ (721.5\text{ mV})$$

* **2. Noise Margin Low ($NM_L$):**
  $$NM_L = V_{IL} - V_{OL} = 0.771429\text{ V} - 0.0979592\text{ V} = \mathbf{0.6735\text{ V}}\ (673.5\text{ mV})$$

