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

### 🔹 Lecture 3: Drain Current ($I_d$) Equation in the Resistive Region

#### 1. Integrating Along the Channel
Integrating both sides of the differential current equation from Source ($x = 0, V = 0$) to Drain ($x = L, V = V_{ds}$):

$$\int_{0}^{L} I_d \, dx = \int_{0}^{V_{ds}} \mu_n C_{ox} W \Big([V_{gs} - V] - V_t\Big) \, dV$$

$$I_d \cdot L = \mu_n C_{ox} W \left[ (V_{gs} - V_t)V - \frac{V^2}{2} \right]_{0}^{V_{ds}}$$

Dividing by the effective channel length $L$ gives the **NMOS drain current equation in the resistive (linear/triode) region**:

$$I_d = \mu_n C_{ox} \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right]$$

#### 2. Transconductance Parameters ($k_n'$ and $k_n$)
To simplify the equation, we define two standard device parameters:
* **Process Transconductance Parameter ($k_n'$):**
  $$k_n' = \mu_n C_{ox}$$
* **Gain Factor ($k_n$):**
  $$k_n = k_n' \left(\frac{W}{L}\right) = \mu_n C_{ox} \left(\frac{W}{L}\right)$$

Substituting these into the drain current equation:

$$I_d = k_n' \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right] = k_n \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right]$$

#### 3. Numerical Example & Linear Approximation (Small $V_{ds}$)
Using our earlier operating point (**$V_{gs} = 1\text{ V}$**, **$V_{ds} = 0.05\text{ V}$**, **$V_t = 0.45\text{ V}$**):

$$I_d = k_n \left[ (1 - 0.45)(0.05) - \frac{(0.05)^2}{2} \right]$$

$$I_d = k_n \big[ 0.0275 - 0.00125 \big] = 0.02625\,k_n$$

* **Small-$V_{ds}$ Approximation:**
  * Because $V_{ds} = 0.05\text{ V}$ is very small, the quadratic term $\frac{V_{ds}^2}{2} = 0.00125 \approx 0$ can be neglected compared to $(V_{gs} - V_t)V_{ds} = 0.0275$.
  * Thus, $I_d \approx 0.0275\,k_n$, which simplifies to the **linear/resistive region approximation**:
    $$I_d \approx k_n (V_{gs} - V_t) V_{ds}$$
  * **Key Takeaway:** For small $V_{ds}$, $I_d$ is a **linear function of $V_{ds}$**, meaning the NMOS behaves like a voltage-controlled resistor with resistance $R_{on} = \frac{1}{k_n(V_{gs} - V_t)}$.

### 🔹 Lecture 4: SPICE Sweeps & Motivation for Saturation Analysis

#### 1. Characterizing $I_d$ Across $V_{gs}$ and $V_{ds}$
* In SPICE simulations, we characterize an NMOS device by sweeping **$V_{gs}$** across multiple discrete bias values (e.g., **$V_{gs} = 0.5\text{ V}, 1.0\text{ V}, 1.5\text{ V}, 2.0\text{ V}, 2.5\text{ V}$**) and, for each $V_{gs}$, sweeping **$V_{ds}$** (e.g., from **$0\text{ V}$ to $2.05\text{ V}$**).
* Given $V_t = 0.45\text{ V}$, the corresponding overdrive voltages $(V_{gs} - V_t)$ are **$0.05\text{ V}, 0.55\text{ V}, 1.05\text{ V}, 1.55\text{ V}, 2.05\text{ V}$**.
* **Key Question:** The linear equation $I_d = k_n (V_{gs} - V_t) V_{ds}$ only holds when $V_{ds} \ll (V_{gs} - V_t)$. How does $I_d$ behave when $V_{ds}$ increases up to and beyond $(V_{gs} - V_t)$?

---

### 🔹 Lecture 5: Pinch-Off Region Condition

#### 1. Channel Voltage ($V_{gs} - V_{ds}$) Sweep Analysis
Keeping **$V_{gs} = 1\text{ V}$** and **$V_t = 0.45\text{ V}$** constant while sweeping **$V_{ds}$** from $0.05\text{ V}$ to $0.95\text{ V}$ shows how the local gate-to-channel voltage at the drain end ($V_{gd} = V_{gs} - V_{ds}$) drops below $V_t$:

<img width="554" height="459" alt="image" src="https://github.com/user-attachments/assets/7ea6c276-5a08-4299-86d5-004bc5cc49fd" />

| $V_{gs}$ (V) | $V_{ds}$ (V) | Drain-End Channel Voltage ($V_{gs} - V_{ds}$) | Comparison with $V_t$ ($0.45\text{ V}$) | Channel State Near Drain |
| :---: | :---: | :---: | :---: | :--- |
| $1$ | $0.05$ | $0.95\text{ V}$ | $> V_t$ | Continuous conducting channel (Resistive region) |
| $1$ | $0.15$ | $0.85\text{ V}$ | $> V_t$ | Channel begins tapering near Drain |
| $1$ | $0.25$ | $0.75\text{ V}$ | $> V_t$ | Channel tapers further near Drain |
| $1$ | $0.35$ | $0.65\text{ V}$ | $> V_t$ | Channel tapers further near Drain |
| $1$ | $0.45$ | $0.55\text{ V}$ | $> V_t$ | Channel still present across entire length |
| **$1$** | **$0.55$** | **$0.45\text{ V}$** | **$= V_t$** | **Pinch-off begins** (channel disappears right at the Drain edge) |
| $1$ | $0.65$ | $0.35\text{ V}$ | $< V_t$ | **Pinched-off** (no inversion channel near Drain) |
| $1$ | $0.75$ | $0.25\text{ V}$ | $< V_t$ | Pinched-off (pinch-off point shifts slightly toward Source) |
| $1$ | $0.85$ | $0.15\text{ V}$ | $< V_t$ | Pinched-off |
| $1$ | $0.95$ | $0.05\text{ V}$ | $< V_t$ | Pinched-off |

#### 2. Pinch-Off Condition
* **Source End ($x = 0$):** Potential is $V(0) = 0\text{ V}$, so gate-to-channel voltage remains $V_{gs} - 0 = 1\text{ V} > V_t$ (strong inversion is maintained).
* **Drain End ($x = L$):** When $V_{ds}$ increases such that **$V_{gs} - V_{ds} \leq V_t$** (equivalently, **$V_{ds} \geq V_{gs} - V_t$**), strong inversion can no longer be sustained at the drain end, and the inversion channel disappears near the drain.
* **Pinch-Off Condition:**
  $$V_{gs} - V_{ds} \leq V_t \quad \Longleftrightarrow \quad V_{ds} \geq V_{gs} - V_t$$

---

### 🔹 Lecture 6: Drain Current ($I_d$) Equation in Saturation & Channel Length Modulation

#### 1. Ideal Saturation Drain Current Equation
At the onset of pinch-off, the effective voltage across the conducting portion of the channel is clamped at **$V_{ds,\text{sat}} = V_{gs} - V_t$**. Substituting $V_{ds} = V_{gs} - V_t$ into the resistive drain current equation:

$$I_d = k_n \left[ (V_{gs} - V_t)(V_{gs} - V_t) - \frac{(V_{gs} - V_t)^2}{2} \right]$$

$$I_d = \frac{k_n}{2} (V_{gs} - V_t)^2 = \frac{k_n'}{2} \left(\frac{W}{L}\right) (V_{gs} - V_t)^2 = \frac{\mu_n C_{ox}}{2} \left(\frac{W}{L}\right) (V_{gs} - V_t)^2$$

* **Key Observation:** In the ideal first-order model, $I_d$ is **no longer a linear function of $V_{ds}$**—it appears constant and independent of $V_{ds}$ (depending quadratically only on $V_{gs} - V_t$).

#### 2. Channel Length Modulation ($\lambda$)
* In real short-channel devices (such as **Sky130**), $I_d$ still exhibits a slight upward slope with increasing $V_{ds}$ in saturation.
* **Physical Cause:** As $V_{ds}$ increases beyond $V_{gs} - V_t$, the **depletion region width at the drain widens**, reducing the **effective channel length ($L_{\text{eff}}$)**. Since $I_d \propto \frac{1}{L_{\text{eff}}}$, $I_d$ increases slightly with $V_{ds}$.
* **Complete Saturation Equation (with Channel Length Modulation):**
  $$I_d = \frac{k_n'}{2} \left(\frac{W}{L}\right) (V_{gs} - V_t)^2 (1 + \lambda V_{ds})$$
  Where **$\lambda$** is the **channel length modulation parameter** (Unit: $\text{V}^{-1}$).


---

### 📌 Part 3: Introduction to SPICE

---

### 🔹 Lecture 1: Basic SPICE Setup

#### 1. How Device Physics Maps to SPICE Simulation
To simulate an NMOS transistor and generate its \(I_d\) vs. \(V_{ds}\) characteristics across different \(V_{gs}\) values, a SPICE simulator takes two core inputs:
1. **SPICE Model Parameters (Technology File):** Foundry-provided files containing physical constants and empirical fitting parameters extracted from the analytical device equations:
   * **Threshold Voltage & Body Effect:** \(V_{t0}\), γ, \(\Phi_f\)
   * **Linear & Saturation Current:** \(k_n'\) (\(\mu_n C_{ox}\)), channel length modulation parameter (λ)
2. **SPICE Netlist:** A text-based description of the circuit schematic—defining device dimensions (W, L), terminal connections, passive elements (like gate resistor `R1`), and DC voltage sources (`Vin`, `Vdd`, `Vss`).

#### 2. Simulation Flow
```text
[ SPICE Model Parameters (Vto, γ, kn', λ, etc.) ]  +  [ SPICE Netlist (Circuit Schematic & W/L) ]
                                            │
                                            ▼
                                 [   SPICE Software   ]
                                            │
                                            ▼
                      [ Output Waveforms: Id vs. Vds for Vgs1..VgsN ]
```

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c7f98b8e-1f5e-4f96-a154-c77c8f80a2d1" />

### 🔹 Lecture 2: Circuit Description in SPICE Syntax

#### 1. Complete SPICE Netlist for the NMOS Testbench
```spice
M1 vdd n1 0 0 nmos W=1.8u L=1.2u
R1 in n1 55
Vdd vdd 0 2.5
Vin in 0 2.5
```
*(Paired with the **Technology File** containing the `nmos` device model parameters.)*

#### 2. Line-by-Line Syntax Breakdown

* **MOSFET Instantiation (`MXX = MOSFETXX`):**
  ```spice
  M1 vdd n1 0 0 nmos W=1.8u L=1.2u
  ```

  | Token | Meaning in SPICE Syntax | Connection / Value in Circuit |
  | :--- | :--- | :--- |
  | **`M1`** | `MXX = MOSFETXX` (`M` prefix denotes a MOSFET instance) | Transistor instance `1` |
  | **`vdd`** | **Drain** terminal node | Connected to node `vdd` |
  | **`n1`** | **Gate** terminal node | Connected to node `n1` |
  | **`0`** | **Source** terminal node | Connected to reference ground (`0` / `Vss`) |
  | **`0`** | **Substrate / Bulk** terminal node | Connected to reference ground (`0` / `Vss`) |
  | **`nmos`** | **MOSFET name in Technology file** | Links to the `nmos` model definition |
  | **`W=1.8u`** | **Width of GATE** ($W$) | $1.8\ \mu\text{m}$ |
  | **`L=1.2u`** | **Length of GATE** ($L$) | $1.2\ \mu\text{m}$ |

* **Resistor Instantiation (`RXX = ResistorXX`):**
  ```spice
  R1 in n1 55
  ```
  * **`R1`:** Resistor instance `1` (`R` prefix denotes a resistor).
  * **`in n1`:** Connected between node **`in`** and node **`n1`**.
  * **`55`:** Resistance value of **$55\ \Omega$**.

* **DC Voltage Sources (`VXX = VoltageSourceXX`):**
  ```spice
  Vdd vdd 0 2.5
  Vin in 0 2.5
  ```
  * **`Vdd vdd 0 2.5`:** DC voltage source named `Vdd` with positive terminal at **`vdd`**, negative terminal at ground (**`0`** / `Vss`), and value **$2.5\text{ V}$**.
  * **`Vin in 0 2.5`:** DC voltage source named `Vin` with positive terminal at **`in`**, negative terminal at ground (**`0`** / `Vss`), and value **$2.5\text{ V}$**.
<img width="1291" height="484" alt="image" src="https://github.com/user-attachments/assets/5a4c4c28-0444-4573-b0b1-9c7756429779" />

---

### Day 1 Lab: Simulating Sky130 NMOS $I_d$ vs. $V_{ds}$ Characteristics

#### 1. Objective
Simulate and plot the drain current ($I_d$) versus drain-to-source voltage ($V_{ds}$) output characteristics of a **Sky130 1.8V NMOS (`sky130_fd_pr__nfet_01v8`)** device across multiple gate-to-source voltages ($V_{gs}$) using **Ngspice**.

#### 2. SPICE Netlist (`day1_nfet_idvds_L2_W5.spice`)
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
R1 n1 in 55
Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

#### 3. Key Netlist Details
* **Temperature & Corner:** Simulated at room temperature (`.param temp=27`) using the Typical-Typical (`tt`) Sky130 device corner.
* **Sky130 Subcircuit Instantiation (`XM1`):** Because Sky130 transistors are wrapped inside subcircuit models in the PDK, the instance starts with **`X`** (`XM1`) and instantiates `sky130_fd_pr__nfet_01v8` with width **$W = 5\ \mu\text{m}$** and length **$L = 2\ \mu\text{m}$**.
* **Nested DC Sweep (`.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2`):**
  * **Inner sweep (`Vdd`):** Sweeps $V_{ds}$ from **$0\text{ V}$ to $1.8\text{ V}$** in steps of **$0.1\text{ V}$** (x-axis `v-sweep`).
  * **Outer sweep (`Vin`):** Steps $V_{gs}$ from **$0\text{ V}$ to $1.8\text{ V}$** in increments of **$0.2\text{ V}$** ($0\text{ V}, 0.2\text{ V}, 0.4\text{ V}, 0.6\text{ V}, 0.8\text{ V}, 1.0\text{ V}, 1.2\text{ V}, 1.4\text{ V}, 1.6\text{ V}, 1.8\text{ V}$), generating a family of characteristic curves.

#### 4. Running the Simulation in Ngspice
1. Launch Ngspice on the netlist from the terminal:
   ```bash
   ngspice day1_nfet_idvds_L2_W5.spice
   ```
2. Inside the interactive `ngspice` prompt, plot the drain current:
   ```spice
   plot -vdd#branch
   ```
   *(Note: In SPICE convention, current entering the positive terminal of voltage source `Vdd` is reported as negative; plotting **`-vdd#branch`** flips the sign to display positive drain current $I_d$ flowing from Drain to Source.)*

#### 5. Waveform Observations (`dc1: *model description`)
* **Cutoff Region ($V_{gs} \leq 0.4\text{ V}$):** For curves below the threshold voltage ($V_t \approx 0.45\text{ V}$), $I_d \approx 0\ \mu\text{A}$ flat along the horizontal axis.
* **Resistive / Linear Region ($V_{ds} < V_{gs} - V_t$):** At low $V_{ds}$, $I_d$ rises steeply and nearly linearly with $V_{ds}$ for each active $V_{gs}$ curve.
* **Pinch-Off & Saturation Region ($V_{ds} \geq V_{gs} - V_t$):** Once $V_{ds}$ reaches $V_{gs} - V_t$, each curve bends into saturation and levels off—reaching **$\approx 380\ \mu\text{A}$** at $V_{gs} = 1.8\text{ V}, V_{ds} = 1.8\text{ V}$ (with a slight positive slope due to channel length modulation).
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/39f1c98e-c744-43c6-abd3-fec499734f62" />

