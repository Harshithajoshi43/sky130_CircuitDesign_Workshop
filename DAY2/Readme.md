---

## Day 2: Velocity Saturation Effect & Basics of CMOS Inverter VTC

### Part 1: Velocity Saturation Effect

---

### 🔹 Lecture 1: SPICE Waveform Review & Boundary Between Linear and Saturation Regions

#### 1. Reviewing the Long-Channel Device ($W = 1.8\ \mu\text{m}, L = 1.2\ \mu\text{m} \implies W/L = 1.5$)
* Plotting $I_d$ (`-vdd#branch`) vs. $V_{ds}$ (`v-sweep`) across stepped $V_{gs}$ values clearly divides the output characteristics into two regions separated by the parabolic boundary **$V_{ds} = V_{gs} - V_t$**:
  * **Linear (Resistive) Region ($V_{ds} < V_{gs} - V_t$):**
    $$I_d = k_n \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right]$$
  * **Saturation Region ($V_{ds} \geq V_{gs} - V_t$):**
    $$I_d = \frac{k_n'}{2} \left(\frac{W}{L}\right) (V_{gs} - V_t)^2 (1 + \lambda V_{ds})$$

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3bee3180-80c8-4368-91e8-7a5d8f96e22d" />

---

### 🔹 Lecture 2: Drain Current ($I_d$) Observation — Long-Channel vs. Short-Channel Devices

#### 1. Comparing Two Devices with Identical Aspect Ratio ($W/L = 1.5$)
Even when two NMOS transistors have the **exact same $W/L = 1.5$ ratio**, scaling down the channel length $L$ changes how $I_d$ depends on $(V_{gs} - V_t)$ in saturation:

| Device Dimensions | Aspect Ratio ($W/L$) | Spacing Between $I_d$ Curves ($I_d$ vs. $V_{ds}$) | Transfer Curve ($I_d$ vs. $V_{gs}$ at high $V_{ds}$) | Governing Phenomenon |
| :--- | :---: | :--- | :--- | :--- |
| **$W = 1.8\ \mu\text{m}, L = 1.2\ \mu\text{m}$** (Long Channel) | $1.5$ | **Quadratic spacing:** Gap between curves widens quadratically as $V_{gs}$ increases ($\approx 45\ \mu\text{A} \to 145\ \mu\text{A} \to 270\ \mu\text{A} \to 410\ \mu\text{A}$). | **Quadratic curve** ($I_d \propto (V_{gs} - V_t)^2$) | Classical **Pinch-Off Saturation** |
| **$W = 0.375\ \mu\text{m}, L = 0.25\ \mu\text{m}$** (Short Channel) | $1.5$ | **Equal / Linear spacing:** Adjacent $V_{gs}$ curves are nearly equally spaced ($\approx 40\ \mu\text{A} \to 100\ \mu\text{A} \to 155\ \mu\text{A} \to 205\ \mu\text{A}$). | **Linear slope** above $V_t$ ($I_d \propto (V_{gs} - V_t)$) | **Velocity Saturation Effect** |

#### 2. Key Takeaway (Observation 1)
* In long-channel devices ($L = 1.2\ \mu\text{m}$), saturation drain current scales **quadratically** with overdrive voltage: $I_d \propto (V_{gs} - V_t)^2$.
* In short-channel devices ($L = 0.25\ \mu\text{m}$), the lateral electric field ($E = V_{ds}/L$) becomes large enough that carrier drift velocity hits a ceiling (**velocity saturation**), causing the saturation drain current to scale **linearly** with $(V_{gs} - V_t)$ instead of quadratically, and reducing peak $I_d$ from $\approx 410\ \mu\text{A}$ down to $\approx 205\ \mu\text{A}$ despite having the exact same $W/L = 1.5$.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/67c3b502-d739-4264-9d06-e67e20240574" />

### 🔹 Lecture 3: Physics of Velocity Saturation & Carrier Drift Velocity

#### 1. Carrier Drift Velocity ($v_n$) vs. Lateral Electric Field ($\varepsilon$)
* In classical long-channel theory, electron drift velocity increases linearly with the lateral electric field ($\varepsilon = \frac{dV}{dx}$):
  $$v_n(x) = \mu_n \cdot \varepsilon = \mu_n \frac{dV}{dx}$$
* However, at high lateral electric fields ($\varepsilon \geq \varepsilon_c$), carriers experience frequent **scattering effects** with the silicon lattice, causing their drift velocity to plateau at a constant maximum **saturation velocity ($v_{\text{sat}} \approx 10^5\text{ m/s}$)**:

$$v_n(\text{m/s}) = \begin{cases} \dfrac{\mu_n \cdot \varepsilon}{1 + (\varepsilon / \varepsilon_c)} & \text{for } \varepsilon \leq \varepsilon_c \quad (\text{Linear / sub-critical field}) \\[10pt] v_{\text{sat}} & \text{for } \varepsilon \geq \varepsilon_c \quad (\text{Velocity saturation}) \end{cases}$$

Where **$\varepsilon_c$** is the **critical electric field** ($\varepsilon_c \approx 1.5\text{ V}/\mu\text{m}$ for electrons in silicon):
$$\varepsilon_c = \frac{2 v_{\text{sat}}}{\mu_n}$$

#### 2. Re-deriving Drain Current with Velocity Saturation
Substituting the field-dependent velocity $v_n(x)$ into $I_d = -v_n(x) \cdot Q_i(x) \cdot W$ yields:

$$I_d = \frac{\mu_n C_{ox}}{1 + \left(\dfrac{V_{ds}}{\varepsilon_c L}\right)} \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{ds} - \frac{V_{ds}^2}{2} \right]$$

* Because this exact expression is cumbersome for quick hand calculations, VLSI designers use a **unified piecewise model** using $V_{\min}$.

---
<img width="584" height="327" alt="image" src="https://github.com/user-attachments/assets/3ff58215-9d8d-4f3b-981e-96d6492d7710" />

### 🔹 Lecture 4: Unified $V_{\min}$ Drain Current Model & Observation 2

#### 1. Operating Modes: Long Channel ($> 250\text{ nm}$) vs. Short Channel ($< 250\text{ nm}$)

| Long Channel ($> 250\text{ nm}$) | Short Channel ($< 250\text{ nm}$) |
| :--- | :--- |
| 1. Cutoff | 1. Cutoff |
| 2. Resistive | 2. Resistive |
| 3. Saturation | 3. **Velocity Saturation** |
| | 4. Saturation |

#### 2. Unified Drain Current Equation ($V_{\min}$ Model)
Define the gate overdrive voltage as **$V_{gt} = V_{gs} - V_t$**:
* **Cutoff Mode ($V_{gt} < 0$):**
  $$I_d = 0$$
* **All Active Modes ($V_{gt} \geq 0$):**
  $$I_d = k_n \left[ (V_{gt} \cdot V_{\min}) - \frac{V_{\min}^2}{2} \right] (1 + \lambda V_{ds})$$
  Where:
  $$V_{\min} = \min(V_{gt},\, V_{ds},\, V_{dsat})$$
  * **$V_{dsat}$ (Saturation Voltage):** A technology-dependent parameter representing the drain-to-source voltage at which carrier velocity saturates and becomes independent of $V_{gs}$ or $V_{ds}$.

#### 3. How $V_{\min}$ Captures Every Operating Region

| Minimum Voltage ($V_{\min}$) | Active Operating Region | Resulting $I_d$ Equation | Behavior |
| :--- | :--- | :--- | :--- |
| **$V_{\min} = V_{ds}$** ($V_{ds} < V_{gt},\, V_{dsat}$) | **Resistive (Linear) Region** | $I_d = k_n \left[ V_{gt} V_{ds} - \dfrac{V_{ds}^2}{2} \right]$ *(for small $V_{ds}$, $\lambda V_{ds}$ vanishes)* | Quadratic/linear rise with $V_{ds}$ |
| **$V_{\min} = V_{gt}$** ($V_{gt} < V_{ds},\, V_{dsat}$) | **Pinch-Off Saturation** (Long Channel) | $I_d = k_n \left[ V_{gt}^2 - \dfrac{V_{gt}^2}{2} \right](1 + \lambda V_{ds}) = \dfrac{k_n}{2} V_{gt}^2 (1 + \lambda V_{ds})$ | **Quadratic** dependence on $V_{gt} = (V_{gs} - V_t)$ |
| **$V_{\min} = V_{dsat}$** ($V_{dsat} < V_{gt},\, V_{ds}$) | **Velocity Saturation** (Short Channel $< 250\text{ nm}$) | $I_d = \mu_n C_{ox} \left(\dfrac{W}{L}\right) \left[ V_{gt} V_{dsat} - \dfrac{V_{dsat}^2}{2} \right] (1 + \lambda V_{ds})$ | **Linear** dependence on $V_{gt} = (V_{gs} - V_t)$ |

#### 4. Observation 2: Peak Current Paradox at Lower Technology Nodes
* Looking purely at the analytical equation $I_d = \mu_n C_{ox} \left(\frac{W}{L}\right) \left[ V_{gt} V_{dsat} - \frac{V_{dsat}^2}{2} \right](1 + \lambda V_{ds})$, holding $W$ constant while shrinking $L$ at lower technology nodes makes it look like $I_d$ should **increase** (since $I_d \propto 1/L$).
* **Experimental SPICE Observation ($W/L = 1.5$ for both devices):**
  * **Long-Channel Device ($W = 1.8\ \mu\text{m},\, L = 1.2\ \mu\text{m}$):** Peak current = **$410\ \mu\text{A}$**
  * **Short-Channel Device ($W = 0.375\ \mu\text{m},\, L = 0.25\ \mu\text{m}$):** Peak current = **$210\ \mu\text{A}$**
* **Why Peak Current Drops Instead of Increasing:**
  * Velocity saturation caps carrier speed at $v_{\text{sat}}$, preventing current from scaling up with $1/L$.
  * Additionally, lower technology nodes use a **lower supply voltage ($V_{dd}$)**, which reduces the available gate overdrive $V_{gt} = (V_{gs} - V_t)$ and further lowers peak drain current.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bec5b902-1a8f-4f0f-bf9d-a440db4beb83" />
---

### 🧪 Day 2 (Part 1) Labs: Observing Velocity Saturation in Short-Channel Sky130 NMOS

#### 1. Objective
Verify the **velocity saturation effect** experimentally in Ngspice using a minimum-length **Sky130 1.8V NMOS (`sky130_fd_pr__nfet_01v8`)** transistor with **$W = 0.39\ \mu\text{m}$** and **$L = 0.15\ \mu\text{m}$** ($W/L = 2.6$).

---

#### 2. Lab 1 (Lecture 5): Output Characteristics ($I_d$ vs. $V_{ds}$) of Short-Channel NMOS

##### SPICE Netlist
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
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

##### Execution & Plotting
```bash
ngspice day2_nfet_idvds_L015_W039.spice.spice
```
Inside the Ngspice prompt:
```spice
plot -vdd#branch
```

##### Waveform Observations (`Id` vs. `Vds`)
* **Linear / Equal Curve Spacing:** Unlike the Day 1 long-channel device ($W = 5\ \mu\text{m},\, L = 2\ \mu\text{m}$), where higher $V_{gs}$ curves spread apart quadratically, the saturation curves here are spaced at **nearly uniform $\approx 40\ \mu\text{A}$ intervals** ($\approx 40\ \mu\text{A}$ at $1.0\text{ V}$, $\approx 79\ \mu\text{A}$ at $1.2\text{ V}$, $\approx 118\ \mu\text{A}$ at $1.4\text{ V}$, $\approx 158\ \mu\text{A}$ at $1.6\text{ V}$, and **$\approx 198\ \mu\text{A}$** at $1.8\text{ V}$).
* **Lower Peak Current Despite Higher $W/L$:** Even though this short-channel device has a larger aspect ratio ($W/L = 2.6$) than the Day 1 long-channel device ($W/L = 2.5$), its peak current drops from **$\approx 380\ \mu\text{A}$** down to **$\approx 198\ \mu\text{A}$** due to **velocity saturation**.

---

#### 3. Lab 2 (Lecture 6): Transfer Characteristics ($I_d$ vs. $V_{gs}$) of Short-Channel NMOS

##### SPICE Netlist
```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
R1 n1 in 55
Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vin 0 1.8 0.1

.control
run
display
setplot dc1
.endc

.end
```

##### Execution & Plotting
```bash
ngspice day2_nfet_idvds_L015_W039.spice
```
Inside the Ngspice prompt:
```spice
plot -vdd#branch
```

##### Waveform Observations (`Id` vs. `Vgs` at $V_{ds} = 1.8\text{ V}$)
* **Cutoff Region ($V_{gs} < 0.6\text{ V}$):** Drain current remains $\approx 0\ \mu\text{A}$ below the threshold voltage.
  <img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/02a3466e-87ba-4904-aa1e-b50adc424e7b" />

* **Linear $I_d$ vs. $V_{gs}$ Relationship:** Once $V_{gs}$ exceeds $\approx 0.8\text{ V}$ (where $V_{gt} > V_{dsat}$), the plot transitions from a quadratic bend into a **straight line** rising linearly to **$\approx 198\ \mu\text{A}$** at $V_{gs} = 1.8\text{ V}$—directly confirming the short-channel velocity saturation equation:
  $$I_d = \mu_n C_{ox} \left(\frac{W}{L}\right) \left[ (V_{gs} - V_t)V_{dsat} - \frac{V_{dsat}^2}{2} \right] (1 + \lambda V_{ds}) \propto (V_{gs} - V_t)$$
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/5889360b-b25a-4be2-a793-623b83872cc3" />


