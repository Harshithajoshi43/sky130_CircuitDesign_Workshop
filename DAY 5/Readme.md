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
