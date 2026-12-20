# CMOS Circuit Design and SPICE Simulations using Sky130

## Day 1: Basics of NMOS Drain Current ($I_d$) vs. Drain-to-Source Voltage ($V_{ds}$)

### Introduction to Circuit Design and SPICE Simulations

---

### Why Do We Need SPICE?

#### 1. What is SPICE?
* **SPICE** (**S**imulation **P**rogram with **I**ntegrated **C**ircuit **E**mphasis) is the industry-standard **transistor-level circuit simulator** used in VLSI design to accurately predict electrical behavior—such as voltages, currents, timing, and power—before a chip is fabricated.
* Developed at **UC Berkeley** in the 1970s, it solves non-linear circuit differential equations using **foundry device models** (like Sky130) and a **text netlist**.

#### 2. Why Does SPICE Matter?
* Fabricating silicon masks and performing a chip re-spin is extremely **expensive and time-consuming**.
* SPICE catches **analog, timing, power, and process variation issues early** in the design cycle.
* Higher-level physical design and timing concepts—such as **Clock Tree Synthesis (CTS)**, **crosstalk**, **Static Timing Analysis (STA)**, and cell **delay**—are fundamentally derived from SPICE characterization.

#### 3. Where Do Engineers Use SPICE?
Because transistor-level simulation is computationally slower than gate-level or RTL simulation, VLSI engineers typically run SPICE on:
* **Analog and mixed-signal blocks**
* **Standard cells, SRAM, and memory bitcell arrays**
* **Critical timing paths and post-layout parasitic netlists**

#### 4. Connecting Delay Models to SPICE (Power-Aware CTS Example)
In Static Timing Analysis (STA), tools calculate cell delay using **2D Non-Linear Delay Model (NLDM) lookup tables** indexed by **Input Slew** and **Output Load Capacitance**:

* **Buffer Tree Capacitance Example:**
  * Consider a 2-level clock buffer tree where Level 1 (`CBUF 1`) drives node `A` connected to two Level 2 buffers (`Cbuf1` and `Cbuf2`), which in turn drive nodes `B` and `C`.
  * Each final sink load is $C_1 = C_2 = C_3 = C_4 = 25\text{ fF}$.
  * Each Level 2 buffer input capacitance is $C_{\text{buf1}} = C_{\text{buf2}} = 30\text{ fF}$.
  * **Total Capacitance at Node A:** $C_A = C_{\text{buf1}} + C_{\text{buf2}} = 30\text{ fF} + 30\text{ fF} = 60\text{ fF}$
  * **Total Capacitance at Node B:** $C_B = C_1 + C_2 = 25\text{ fF} + 25\text{ fF} = 50\text{ fF}$
  * **Total Capacitance at Node C:** $C_C = C_3 + C_4 = 25\text{ fF} + 25\text{ fF} = 50\text{ fF}$
* **Lookup Table Interpolation & Verification:**
  * For `CBUF 2` with an **Input Slew of $60\text{ ps}$** and an **Output Load of $50\text{ fF}$**, the delay is directly read from the table cell **`y15`**.
  * For `CBUF 1` with an **Input Slew of $40\text{ ps}$** and an **Output Load of $60\text{ fF}$** (which lies between $50\text{ fF}$ (`x9`) and $70\text{ fF}$ (`x10`)), the tool estimates the delay (`x9'`) via interpolation.
  * **Key Takeaway:** SPICE answers the fundamental questions behind these tables:
    1. *Where does the delay of a cell actually come from?*
    2. *Are the simplified delay models accurate?*
    3. *How do we verify that our Static Timing Analysis (STA) results are correct?*
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2d6e0dbc-e359-4ba7-9c22-745af5ee2f41" />

---

### 🔹 Lecture 2: Introduction to Basic Elements in Circuit Design — NMOS

#### 1. Physical Structure & Terminals
An **NMOS** (N-channel Metal-Oxide-Semiconductor) transistor is a **4-terminal device** built on a **P-type substrate**:

| Terminal | Symbol | Function |
| :--- | :---: | :--- |
| **Gate** | `G` | Polysilicon or metal control electrode separated from the substrate by a thin **Gate Oxide** ($\text{SiO}_2$) insulating layer. |
| **Source** | `S` | Heavily doped **$n^+$ diffusion region** that supplies majority carriers (electrons). |
| **Drain** | `D` | Heavily doped **$n^+$ diffusion region** that collects carriers. |
| **Body / Bulk** | `B` | The underlying **P-substrate** in which the device is fabricated. |

* **Isolation Region ($\text{SiO}_2$):** Thick oxide regions (STI/LOCOS) flanking the transistor to electrically isolate it from neighboring devices on the wafer.

<img width="543" height="491" alt="image" src="https://github.com/user-attachments/assets/44c5379c-f4a7-40d1-9823-50c55270b044" />

#### 2. Behavior at Zero Gate Bias ($V_{gs} = 0\text{ V}$)
* When **Drain (`D`), Source (`S`), and Bulk (`B`)** are connected to **GND ($0\text{ V}$)** and **$V_{gs} = 0\text{ V}$**:
  * The **Bulk–Source (`B–S`)** and **Bulk–Drain (`B–D`)** junctions form two back-to-back **p–n junction diodes**.
  * Both junctions are **OFF** (zero-biased), resulting in a **very high resistance** between Source and Drain—no current can flow.
<img width="847" height="462" alt="image" src="https://github.com/user-attachments/assets/d1ac4123-f339-4d38-af49-dbf1936c4bc3" />
<img width="847" height="462" alt="image" src="https://github.com/user-attachments/assets/e89e6c4b-fd8d-43b9-a6a2-46c98d7c6ad8" />

---

### 🔹 Lecture 3: Strong Inversion, Threshold Voltage ($V_t$), and Body Effect

#### 1. Forming the Channel (Strong Inversion)
1. **Applying Positive Gate Voltage ($V_{gs} > 0$):**
   * Positive charges accumulate on the Gate electrode (`G`).
   * This positive potential repels majority carrier holes from the P-substrate directly beneath the gate oxide, uncovering negatively charged acceptor ions and creating a **depletion region**.
2. **Reaching Strong Inversion & Threshold Voltage ($V_t$):**
   * As $V_{gs}$ increases further, minority carriers (**electrons**) are attracted from the heavily doped **$n^+$ source/drain regions** toward the surface under the gate oxide.
   * When the surface concentration of electrons equals the bulk hole concentration, **strong inversion** occurs, forming a continuous **n-channel** connecting Source and Drain.
   * **Threshold Voltage ($V_t$):** The specific gate-to-source voltage ($V_{gs}$) at which **strong inversion** is achieved and a conductive n-channel forms.
3. **Increasing $V_{gs}$ Beyond $V_t$ ($V_{gs} > V_t$):**
   * Once strong inversion is reached, there is **no further increase in the depletion layer width**.
   * Additional positive gate voltage draws even more electrons from the $n^+$ source into the channel, **modulating (increasing) the channel's conductivity**.

#### 2. Body Effect ($V_{sb} > 0$)
* **Case 1: $V_{sb} = 0\text{ V}$ (Source and Bulk tied together):**
  * The depletion layer width is uniform along the channel from Source to Drain.
* **Case 2: $V_{sb} > 0\text{ V}$ (Positive voltage between Source and Bulk):**
  * Applying a positive potential to the Source relative to the Bulk introduces an **additional reverse bias** across the Source–Bulk (`S–B`) p–n junction.
  * As a result, the **depletion layer width increases near the Source terminal**, requiring a higher gate voltage ($V_{gs}$) to achieve strong inversion—which effectively **increases the threshold voltage ($V_t$)**.

<img width="1853" height="753" alt="image" src="https://github.com/user-attachments/assets/e5ba87c7-ed2c-45be-91c4-843d4bad4172" />

### 🔹 Lecture 4: Body Effect & Threshold Voltage ($V_t$) Equation

#### 1. Comparing Zero Bias ($V_{sb} = 0$) vs. Positive Body Bias ($V_{sb} > 0$)

| Condition | Depletion Region Behavior | Threshold Voltage ($V_t$) |
| :--- | :--- | :--- |
| **$V_{sb} = 0\text{ V}$** (Source & Bulk grounded) | Uniform depletion layer width between Source (`S`) and Drain (`D`). | $V_t = V_{t0}$ (base threshold voltage) |
| **$V_{sb} > 0\text{ V}$** (Source at higher potential than Bulk) | Additional reverse bias between Source (`S`) and Bulk (`B`) causes the **depletion layer width to widen near `S`**. | $V_t = V_{t0} + V_1$ (higher $V_{gs}$ required to achieve strong inversion) |

* **Key Conclusion:** In the presence of a positive substrate (body) bias $V_{sb}$, additional gate potential is required to invert the semiconductor surface into an n-type channel.

#### 2. Threshold Voltage ($V_t$) Equation
The threshold voltage under body bias is given by:

$$V_t = V_{t0} + \gamma \left( \sqrt{|-2\Phi_f + V_{sb}|} - \sqrt{|-2\Phi_f|} \right)$$

Where:
* **$V_{t0}$:** Threshold voltage at $V_{sb} = 0\text{ V}$ (determined by the manufacturing process)
* **$V_{sb}$:** Source-to-body (substrate) bias voltage
* **$\gamma$:** **Body effect coefficient** (or body factor), which quantifies the impact of changes in $V_{sb}$ on $V_t$ (Unit: $\text{V}^{0.5}$)
* **$\Phi_f$:** **Fermi potential** of the substrate

#### 3. Supporting Equations & Physical Parameters

* **Body Effect Coefficient ($\gamma$):**
  $$\gamma = \frac{\sqrt{2 q N_A \varepsilon_{si}}}{C_{ox}}$$

* **Fermi Potential ($\Phi_f$):**
  $$\Phi_f = -\Phi_T \ln\left(\frac{N_A}{n_i}\right)$$

| Symbol | Parameter Description |
| :--- | :--- |
| $\varepsilon_{si}$ | Permittivity of silicon ($\varepsilon_r = 11.7$) |
| $N_A$ | Acceptor doping concentration in the P-substrate |
| $q$ | Magnitude of electron charge ($1.6 \times 10^{-19}\text{ C}$) |
| $C_{ox}$ | Gate oxide capacitance per unit area |
| $\Phi_T$ | Thermal voltage ($\frac{kT}{q} \approx 26\text{ mV}$ at room temperature) |
| $n_i$ | Intrinsic carrier concentration of the silicon substrate |

---

### Part 2: NMOS Resistive Region and Saturation Region of Operation

---

### 🔹 Lecture 1: Resistive Region of Operation with Small Drain-Source Voltage

#### 1. Three Modes of NMOS Operation
Depending on the gate-to-source voltage ($V_{gs}$) and drain-to-source voltage ($V_{ds}$), an NMOS operates in three primary modes:
1. **Cutoff Region** ($V_{gs} < V_t$): No conducting channel is formed; drain current $I_d \approx 0$.
2. **Resistive (Linear / Triode) Region** ($V_{gs} > V_t$ and small $V_{ds}$, specifically $V_{ds} < V_{gs} - V_t$): A continuous conducting channel connects Source (`S`) and Drain (`D`), behaving like a voltage-controlled resistor.
3. **Saturation Region** ($V_{gs} > V_t$ and $V_{ds} \geq V_{gs} - V_t$): The channel pinches off near the drain, and $I_d$ saturates.

#### 2. Channel Formation & Induced Charge ($Q_i$)
* **Threshold Condition ($V_{gs} = V_t$):** Strong inversion occurs, inverting the P-substrate surface directly beneath the gate oxide into an **n-type conducting channel**.
* **Overdrive Condition ($V_{gs} > V_t$):**
  * Increasing $V_{gs}$ beyond $V_t$ attracts more charge carriers (electrons) into the channel, increasing channel conductivity.
  * The **induced inversion charge density ($Q_i$)** in the channel is proportional to the gate overdrive voltage $(V_{gs} - V_t)$:
    $$Q_i \propto (V_{gs} - V_t)$$

#### 3. Voltage Gradient Along the Channel ($V(x)$)
Consider an operating point with **$V_{gs} = 1\text{ V}$**, **$V_{ds} = 0.05\text{ V}$** (small $V_{ds}$), and **$V_t = 0.45\text{ V}$**:
* Because $V_{gs} > V_t$ ($1\text{ V} > 0.45\text{ V}$) and $V_{ds} < V_t$, the transistor is turned **ON** in the **resistive region**.
* Define the **$x$-axis** horizontally along the channel from Source ($x = 0$) to Drain ($x = L$, the **effective channel length**), and the **$y$-axis** vertically perpendicular to the channel.
  * *Note on Channel Length:* Due to lateral diffusion during fabrication, the **effective channel length ($L$)** is slightly smaller than the drawn gate length.
* **Potential Profile $V(x)$:**
  * At the Source end ($x = 0$): $V(0) = 0\text{ V}$, so the local gate-to-channel voltage is $V_{gs} - V(0) = 1\text{ V} - 0\text{ V} = 1\text{ V}$.
  * At the Drain end ($x = L$): $V(L) = V_{ds} = 0.05\text{ V}$, so the local gate-to-channel voltage drops to $V_{gs} - V(L) = 1\text{ V} - 0.05\text{ V} = 0.95\text{ V}$.
  * **Key Takeaway:** Applying $V_{ds}$ creates a continuous **voltage gradient** from $0\text{ V}$ to $V_{ds}$ along the channel, causing the local gate-to-channel voltage $V_{gs} - V(x)$ to vary at every point $x$ and driving current flow.

---

### 🔹 Lecture 2: Drift Current Theory & First-Order Analysis

#### 1. Position-Dependent Induced Charge Density $Q_i(x)$
Because the channel potential $V(x)$ varies along $x$, the induced negative electron charge per unit area at any point $x$ along the channel is:

$$Q_i(x) \propto -\Big(\big[V_{gs} - V(x)\big] - V_t\Big)$$

$$Q_i(x) = -C_{ox}\Big(\big[V_{gs} - V(x)\big] - V_t\Big)$$

Where **$C_{ox}$** is the **gate oxide capacitance per unit area**:
$$C_{ox} = \frac{\varepsilon_{ox}}{t_{ox}}$$

| Symbol | Parameter | Value / Definition |
| :--- | :--- | :--- |
| $\varepsilon_{ox}$ | Permittivity of gate oxide ($\text{SiO}_2$) | $3.97 \times \varepsilon_0 \approx 3.5 \times 10^{-11}\text{ F/m}$ |
| $t_{ox}$ | Gate oxide thickness | Insulating layer thickness between Gate and P-substrate |

#### 2. Current Mechanisms in Semiconductor Devices
From a device physics standpoint, there are two mechanisms of current flow:
1. **Drift Current:** Current caused by the movement of charge carriers under an applied **electric field (potential difference)**—this is the primary current mechanism between Source and Drain when $V_{ds}$ is applied.
2. **Diffusion Current:** Current caused by a **difference in carrier concentration** (carriers moving from high-concentration to low-concentration regions).

#### 3. Setting Up the Drain Drift Current ($I_d$) Equation
Considering the top view of the MOSFET with **channel width ($W$)** and **effective channel length ($L$)**:

$$\text{Drain Current } (I_d) = (\text{Velocity of charge carriers}) \times (\text{Available charge per unit area}) \times (\text{Channel width})$$

$$I_d = -v_n(x) \cdot Q_i(x) \cdot W$$

* **Carrier Drift Velocity $v_n(x)$:**
  * Over a small distance $dx$ along the channel, the electric field is $E_x = -\frac{dV}{dx}$.
  * Electron drift velocity is proportional to the electric field via **electron mobility ($\mu_n$)**:
    $$v_n(x) = -\mu_n E_x = \mu_n \frac{dV}{dx}$$
  *(Note: Substituting the negative signs from $v_n(x)$ and $Q_i(x)$ yields a positive drain current flowing from Drain to Source.)*

* **Differential Current Expression:**
  Substituting $v_n(x)$ and $Q_i(x)$ into the $I_d$ equation:
  $$I_d = \mu_n \frac{dV}{dx} \cdot C_{ox}\Big(\big[V_{gs} - V(x)\big] - V_t\Big) \cdot W$$

  Rearranging variables to prepare for integration along the channel length $L$:
  $$I_d \, dx = \mu_n C_{ox} W \Big(\big[V_{gs} - V(x)\big] - V_t\Big) dV$$

