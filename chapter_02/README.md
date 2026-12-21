# Chapter 2: Field Quantization
### Numerical Simulations & Visual Interpretations
Based on **"Introductory Quantum Optics" by Christopher C. Gerry and Sir Peter L. Knight**, Chapter 2: *Field Quantization*.

---

## 📌 Chapter Overview
This folder contains computational models and phase-space representations illustrating the quantum nature of single-mode electromagnetic fields inside an optical cavity.

-  **1. Single-Mode Quantum Field Fluctuations & Vacuum Noise** (Sec. 2.2)
-  **2. Quadrature operators for a single-modefield** (Sec. 2.3)
-  **3. Photon Number Statistics: Thermal vs. Coherent Light** (Sec. 2.5) 
-  **4. Zero-Point Energy & Casimir Effect Regularization** (Sec. 2.6) 

---

### 1. Single-Mode Quantum Field Fluctuations & Vacuum Noise
**Reference:** Chapter 2 (*Field Quantization*), Section 2.2: *Quantum Fluctuations of a Single-Mode Field*

#### The Physics & Mathematics
In classical optics, an empty cavity contains no energy, and the electric field is identically zero everywhere. In quantum optics, the electric field operator inside a 1D single-mode cavity along the $z$-axis is quantized as:
$$\hat{E}_x(z, t) = \mathcal{E}_0 \left(\hat{a} e^{-i\omega t} + \hat{a}^\dagger e^{i\omega t}\right) \sin(kz)$$

where $\mathcal{E}_0 = \sqrt{\frac{\hbar \omega}{\epsilon_0 V}}$ is the electric field per photon, and $\hat{a}, \hat{a}^\dagger$ are the bosonic annihilation and creation operators.

For any photon number state (Fock state $|n\rangle$):
- **Expectation value vanishes everywhere:**
  $$\langle n | \hat{E}_x(z, t) | n \rangle = 0$$
- **Field uncertainty (fluctuation envelope) is non-vanishing:**
  $$\Delta E_x(z) = \sqrt{\langle \hat{E}_x^2 \rangle - \langle \hat{E}_x \rangle^2} = 2 \mathcal{E}_0 \sqrt{n + \frac{1}{2}} |\sin(kz)|$$

For the vacuum state ($n = 0$), zero-point energy induces irreducible quantum fluctuations:
$$\Delta E_{\text{vac}}(z) = \sqrt{2} \mathcal{E}_0 |\sin(kz)|$$

#### Simulation Output
![Quantum Field Fluctuations](figures/sim1_field_fluctuations.png)

#### Detailed Plot Guide & Analysis
* **Subplot (a) — Spatial Profile of Quantum Fluctuations:**
  * **X-Axis ($z/L$):** Normalized spatial coordinate along the cavity axis, from mirror $z = 0$ to mirror $z = 1$.
  * **Y-Axis ($E_x / \mathcal{E}_0$):** Normalized electric field amplitude.
  * **Black Dashed Line ($\langle E \rangle = 0$):** The classical average of the field is exactly zero everywhere across the cavity at all times.
  * **Colored Shaded Bands ($\pm \Delta E$):** The quantum uncertainty envelope around the zero mean. Because the field is constrained by perfectly conducting cavity walls, fluctuations vanish at the mirrors ($z=0, 1$) and reach maximum amplitude at the antinode ($z/L = 0.5$).
  * **Blue Band ($|0\rangle$ Vacuum State):** **The primary quantum takeaway!** Even with zero photons in the cavity, the field is never quiescent; it fluctuates within an envelope of $\pm \sqrt{2}\mathcal{E}_0$.
  * **Green ($|1\rangle$) & Red ($|3\rangle$) Bands:** Injecting photons expands the variance envelope proportional to $\sqrt{n + 1/2}$.

* **Subplot (b) — Fluctuation Amplitude vs. Photon Number:**
  * **X-Axis ($n$):** Cavity photon number ($n = 0, 1, 2, \dots, 10$).
  * **Y-Axis:** Peak field uncertainty at the antinode center ($z = L/2$).
  * **Blue Dot at $n=0$:** Highlights the irreducible zero-point vacuum noise floor ($\Delta E \approx 1.414 \mathcal{E}_0$).
  * **Brown Curve:** Demonstrates that the field fluctuation amplitude grows sub-linearly with excitation number as $\sim \sqrt{n + 1/2}$.

---

### 2. Quadrature Operators & Phase Space Uncertainty Disks
**Reference:** Chapter 2 (*Field Quantization*), Section 2.3: *Quadrature Operators for a Single-Mode Field*

#### The Physics & Mathematics
The non-Hermitian ladder operators ($\hat{a}, \hat{a}^\dagger$) can be decomposed into two dimensionless, Hermitian quadrature operators:
$$\hat{X}_1 = \frac{1}{2}(\hat{a} + \hat{a}^\dagger), \quad \hat{X}_2 = \frac{1}{2i}(\hat{a} - \hat{a}^\dagger)$$

These operators are optical analogues of dimensionless position and momentum, obeying the fundamental commutation relation $[\hat{X}_1, \hat{X}_2] = \frac{i}{2}$, which establishes the Heisenberg uncertainty relation:
$$\Delta X_1 \Delta X_2 \ge \frac{1}{4}$$

For any Fock state $|n\rangle$:
- **Mean quadrature values vanish:** $\langle n | \hat{X}_1 | n \rangle = \langle n | \hat{X}_2 | n \rangle = 0$
- **Isotropic uncertainties:**
  $$\Delta X_1 = \Delta X_2 = \sqrt{\frac{2n + 1}{4}}$$
- **Uncertainty product:**
  $$\Delta X_1 \Delta X_2 = \frac{2n + 1}{4}$$

For the vacuum state ($n = 0$), the equality holds ($\Delta X_1 \Delta X_2 = 1/4$), proving that the **vacuum is an ideal minimum-uncertainty state**.

#### Simulation Output
![Quadrature Phase Space](figures/sim2_quadrature_phase_space.png)

#### Detailed Plot Guide & Analysis
* **Subplot (a) — Quadrature Phase Space $(X_1 - X_2)$:**
  * **Axes ($X_1, X_2$):** Represent the in-phase and out-of-phase field amplitudes (equivalent to real and imaginary components of the complex optical field).
  * **Blue Solid Disk ($|0\rangle$ Vacuum State):** Classically, a quiescent field would be a point at $(0, 0)$. In quantum optics, the uncertainty principle enforces a minimum fuzzy area: a circular disk of radius $\Delta X = 1/2$.
  * **Concentric Rings ($|1\rangle, |2\rangle, |3\rangle$ Fock States):** 
    * Why rings? In a Fock state, the photon number $n$ is known with zero uncertainty ($\Delta n = 0$). By the quantum number-phase complementarity, its optical phase $\phi$ is completely undefined and uniformly distributed over $[0, 2\pi)$.
    * The ring has mean radius $\sqrt{n}$, and its radial thickness matches the quantum quadrature noise.
  * **Phase Symmetry:** All states are strictly rotationally symmetric around $(0,0)$, confirming that number states carry no preferred optical phase.
 
  * * **Subplot (b) — Quadrature Uncertainty Product:**
  * **Black Dashed Line ($1/4$):** The lower quantum bound enforced by Heisenberg's uncertainty principle ($\Delta X_1 \Delta X_2 \ge 1/4$).
  * **Blue Point ($n=0$):** The vacuum state touches the lower bound exactly, validating its status as a minimum-uncertainty state.
  * **Purple Line ($n \ge 1$):** Number states with $n \ge 1$ are *not* minimum-uncertainty states; their phase-space uncertainty area scales linearly with photon number as $\frac{2n+1}{4}$.
 
  

---

### 3. Photon Number Statistics: Thermal Fields vs. Coherent States
**Reference:** Chapter 2 (*Field Quantization*), Section 2.5: *Thermal Fields*

#### The Physics & Mathematics
A single-mode field in thermal equilibrium with a heat reservoir at temperature $T$ is in a statistical mixture described by the thermal density operator:

$$
\hat{\rho}_{\mathrm{th}} = \frac{e^{-\hat{H}/k_B T}}{\mathrm{Tr}\left[e^{-\hat{H}/k_B T}\right]} = \sum_{n=0}^{\infty} P_n |n\rangle \langle n|
$$

where $\hat{H} = \hbar \omega \left(\hat{a}^\dagger \hat{a} + \frac{1}{2}\right)$. The average photon number is given by Planck's distribution:

$$
\bar{n} = \langle \hat{n} \rangle = \frac{1}{e^{\hbar \omega / k_B T} - 1}
$$


The probability distribution of finding exactly $n$ photons in the mode follows the **Bose-Einstein distribution**:
$$P_n = \frac{1}{1 + \bar{n}} \left(\frac{\bar{n}}{1 + \bar{n}}\right)^n = \frac{\bar{n}^n}{(1 + \bar{n})^{n+1}}$$

The photon number variance exhibits an essential difference compared to coherent light:
$$(\Delta n)^2 = \langle \hat{n}^2 \rangle - \langle \hat{n} \rangle^2 = \bar{n} + \bar{n}^2$$

- **$\bar{n}$ (Shot noise / Particle nature):** The standard quantum Poissonian noise.
- **$\bar{n}^2$ (Wave noise / Photon bunching):** Extra intensity fluctuations arising from interference between random thermal wave packets. Because $(\Delta n)^2 > \bar{n}$, thermal light is strictly **super-Poissonian**.

#### Simulation Output
![Thermal Photon Statistics](figures/sim3_thermal_photon_statistics.png)

#### Detailed Plot Guide & Analysis
* **Subplot (a) — Thermal Distributions ($P_n$ vs. $n$):**
  * **X-Axis ($n$):** Discrete photon number ($0, 1, 2, \dots$).
  * **Y-Axis ($P_n$):** Probability of measuring $n$ photons.
  * **Exponential Decay Profile:** Notice that for any temperature (any $\bar{n}$), the curve decays monotonically. 
  * **The Zero-Photon Paradox:** The most probable photon number in thermal light is **always zero** ($P_0 = \frac{1}{1+\bar{n}} > P_n$ for all $n \ge 1$), even when the average photon number is large (e.g., $\bar{n} = 6$).
* **Subplot (b) — Thermal vs. Coherent Light ($\bar{n} = 5$):**
  * **Red Bars (Thermal Light):** Shows maximum probability at $n=0$ and drops monotonically. Photons arrive in bunches.
  * **Blue Bars (Coherent / Laser Light):** Follows a Poissonian distribution peaked around the mean ($n \approx \bar{n} = 5$). Photons arrive independently with no correlations.
  * **Contrast:** While a laser produces a predictable amplitude with a well-defined Poisson peak, thermal light has massive fluctuations around zero.
* **Subplot (c) — Photon Number Variance (Super-Poissonian Noise):**
  * **X-Axis ($\bar{n}$):** Mean photon number.
  * **Y-Axis ($(\Delta n)^2$):** Photon number variance.
  * **Blue Dashed Line (Coherent / Shot Noise):** Linear relation $(\Delta n)^2 = \bar{n}$.
  * **Red Solid Curve (Thermal):** Quadratic relation $(\Delta n)^2 = \bar{n} + \bar{n}^2$.
  * **Shaded Region (Excess Wave Noise):** Highlights the quadratic excess noise $\bar{n}^2$ responsible for the Hanbury Brown–Twiss effect (photon bunching).
 
   ---

### 4. Zero-Point Energy & Casimir Effect Regularization
**Reference:** Chapter 2 (*Field Quantization*), Section 2.6: *Vacuum Fluctuations and the Zero-Point Energy*

#### The Physics & Mathematics
The zero-point energy of the quantized electromagnetic field is obtained by summing $\frac{1}{2}\hbar \omega$ over all allowed spatial modes and polarizations. For two parallel, perfectly conducting uncharged plates of area $A$ separated by distance $d$:

- **Inside the cavity:** The conducting boundary conditions discretize the wavevector component normal to the plates: $k_z = \frac{n \pi}{d}$ ($n = 0, 1, 2, \dots$). For $n \ge 1$ there are two transverse polarizations (TE and TM), while for $n = 0$ only a single polarization (TM) is permitted.
- **Outside the cavity:** The modes form a continuous spectrum with two polarizations.

The difference in zero-point energy between the bounded cavity and an equivalent volume of free space is formally infinite:

$$
\Delta E_0(d) = \hbar c A \left[ {\sum_{n=0}^{\infty}}' \int \frac{d^2 k_{\perp}}{(2\pi)^2} \sqrt{k_{\perp}^2 + \left(\frac{n\pi}{d}\right)^2} - \int_0^{\infty} dn \int \frac{d^2 k_{\perp}}{(2\pi)^2} \sqrt{k_{\perp}^2 + \left(\frac{n\pi}{d}\right)^2} \right]
$$

where the prime indicates that the $n=0$ term is weighted by $\frac{1}{2}$.

To extract the physical, measurable energy, a high-frequency exponential cutoff factor $e^{-\lambda \omega}$ ($\lambda \to 0^+$) is introduced. Defining $F(n)$ as the cutoff-regularized $k_{\perp}$-integral and applying the **Euler-Maclaurin summation formula**:

$$
{\sum_{n=0}^{\infty}}' F(n) - \int_0^{\infty} F(n) \, dn = -\frac{1}{12} F'(0) + \frac{1}{720} F'''(0) - \dots
$$

With the boundary conditions $F'(0) = 0$ and $F'''(0) = -\frac{\pi^2 \hbar c A}{d^3}$, the divergent volume term proportional to $\lambda^{-4}$ cancels identically (and the $\lambda^{-3}$ term cancels with the $n=0$ TM mode), while all higher-order derivatives vanish as $\lambda \to 0^+$. This leaves a finite, negative regularized energy:

$$
\frac{\Delta E_0(d)}{A} = -\frac{\pi^2 \hbar c}{720 \, d^3}
$$

Differentiating with respect to the separation $d$ yields an attractive **Casimir force per unit area (Casimir pressure)**:

$$
P_{\mathrm{Casimir}} = \frac{F}{A} = -\frac{\partial}{\partial d}\left(\frac{\Delta E_0}{A}\right) = -\frac{\pi^2 \hbar c}{240 \, d^4}
$$

#### Simulation Output
![Casimir Effect](figures/sim4_casimir_effect.png)

#### Detailed Plot Guide & Analysis
* **Subplot (a) — Numerical Demonstration of Mode Regularization:**
  * **X-Axis ($\lambda$):** Dimensionless soft high-frequency cutoff parameter used in the model test function $f(n) = n^3 e^{-\lambda n}$ (the physical limit corresponds to $\lambda \to 0^+$).
  * **Y-Axis:** Numerical difference between the discrete mode sum $\sum_{n=1}^{\infty} n^3 e^{-\lambda n}$ and the continuous integral $\int_0^{\infty} x^3 e^{-\lambda x}\,dx = \frac{6}{\lambda^4}$.
  * **Blue Curve:** Evaluates the regularized difference numerically over $\lambda \in [0.015, 0.15]$. As $\lambda$ decreases, the curve smoothly rises and converges toward the Euler-Maclaurin limit (with leading finite-cutoff correction $-\frac{\lambda^2}{504}$).
  * **Red Dashed Line ($+\frac{1}{120} \approx +0.0083$):** The exact analytic residue $\zeta(-3) = -\frac{B_4}{4!} f'''(0) = +\frac{6}{720} = +\frac{1}{120}$ predicted by the Euler-Maclaurin formula. *(Note: this test sum is positive because $f'''(0) = +6$, whereas in the 3D Casimir derivation above, $F'''(0) = -\frac{\pi^2\hbar c A}{d^3}$ is negative, producing the attractive energy $-\frac{\pi^2\hbar c}{720 d^3}$.)*
* **Subplot (b) — Casimir Pressure vs. Plate Separation:**
  * **X-Axis ($d$):** Plate separation distance on a logarithmic scale from $10\,\mathrm{nm}$ to $1000\,\mathrm{nm}$ ($1\,\mu\mathrm{m}$).
  * **Y-Axis ($|F/A|$):** Absolute attractive pressure in Pascals ($\mathrm{N/m^2}$) on a logarithmic scale.
  * **Power Law Scaling ($1/d^4$):** Because of the inverse fourth-power law, the pressure drops precipitously with distance (a slope of $-4$ on the log-log plot).
  * **Macroscopic Impact at the Nanoscale:**
    * At $d = 100\,\mathrm{nm}$, the pressure is approximately $13.0\,\mathrm{Pa}$.
    * At $d = 10\,\mathrm{nm}$, the quantum pressure surges to approximately $1.3 \times 10^5\,\mathrm{Pa}$ (**$\approx 1.3$ atmospheres**). This quantum mechanical force is large enough to cause "stiction" (spontaneous sticking) in Micro- and Nano-Electro-Mechanical Systems (MEMS/NEMS).
