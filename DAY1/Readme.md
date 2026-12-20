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
