## Theory

### 1. Introduction

A ring resonator is a microwave resonant structure formed by bending a transmission line into a closed loop. In this experiment, the ring is a **microstrip ring resonator**: a conducting strip arranged in a circular loop over a dielectric substrate with a ground plane beneath it. Two microstrip feed lines couple energy into and out of the ring through small gaps without directly touching it.

Resonators are used in microwave filters, frequency-selective circuits, characterization of dielectric materials, and other RF systems. Their response is described by resonant frequency, impedance, quality factor, bandwidth, insertion loss, and scattering parameters (S-parameters).

The accompanying Virtual Labs simulation uses an **analytical, single-mode model**. It is intended to demonstrate the fundamental ring resonance and its dependence on geometry, substrate properties, losses, and coupling. It is **not** a full-wave electromagnetic (EM) solver.

### 2. Physical structure and design parameters

The microstrip ring and its two feed lines are characterized by:

| Symbol | Parameter | Meaning |
|---|---|---|
| $R$ | Ring radius | Mean radius, measured along the centre of the ring strip |
| $W$ | Ring strip width | Width of the ring conductor |
| $h$ | Substrate height | Dielectric thickness above the ground plane |
| $\varepsilon_r$ | Relative permittivity | Dielectric constant of the substrate |
| $\tan\delta$ | Loss tangent | Dielectric loss parameter |
| $g$ | Coupling gap | Separation between each feed end and the ring |
| $W_f$ | Feed-line width | Width of the input/output microstrip lines |
| $L_f$ | Feed-line length | Port-to-gap feed-line length |

The mean ring circumference is

$$
\ell = 2\pi R.
$$

The inner and outer radii of the metal ring are $R-W/2$ and $R+W/2$, respectively. Physically meaningful geometry requires $R>W/2$.

### 3. Resonance principle

A wave travelling around the loop accumulates phase. In the ideal unperturbed ring, resonance occurs when the round-trip phase equals an integer multiple of $2\pi$, or equivalently when the circumference contains an integer number of guided wavelengths:

$$
2\pi R=n\lambda_g,\qquad n=1,2,3,\ldots
$$

The guided wavelength and phase velocity in the quasi-TEM approximation are

$$
\lambda_g=\frac{c_0}{f\sqrt{\varepsilon_{\mathrm{eff}}}},
\qquad
v_p=\frac{c_0}{\sqrt{\varepsilon_{\mathrm{eff}}}},
$$

where $c_0\approx3\times10^8\ \mathrm{m/s}$ and $\varepsilon_{\mathrm{eff}}$ is the effective relative permittivity of the microstrip line.

Consequently, the **ideal** $n$-th resonance is

$$
f_n\approx\frac{n c_0}{2\pi R\sqrt{\varepsilon_{\mathrm{eff}}}}.
$$

For the fundamental mode ($n=1$),

$$
f_1\approx\frac{c_0}{2\pi R\sqrt{\varepsilon_{\mathrm{eff}}}}.
$$

A larger radius or higher effective permittivity reduces the ideal resonant frequency. The ring has no open ends, unlike a linear open-ended half-wavelength resonator, so **no open-end length correction** $\Delta L$ is included in the ideal ring condition. Curvature, dispersion, and coupling still perturb real resonance frequencies.

**Important distinction:** The simulation reports both $f_1$ (the ideal, unperturbed ring resonance) and $f_{\mathrm{res}}$ (the coupled resonance after the analytical coupling-gap loading). These are not interchangeable. Only the fundamental $n=1$ response is simulated; the ideal higher-mode estimate $2f_1$ is informative only and does not create a second peak on the graphs.

### 4. Microstrip effective permittivity and characteristic impedance

Because microstrip fields occupy both air and substrate, the guided wave experiences an effective relative permittivity that lies between the air and substrate values. The simulator computes $\varepsilon_{\mathrm{eff}}$ and the microstrip characteristic impedance $Z_0$ using quasi-static closed-form approximations.

Define $u=W/h$. The model uses

$$
\varepsilon_{\mathrm{eff}}=\frac{\varepsilon_r+1}{2}
+\frac{\varepsilon_r-1}{2}F(u),
$$

where

$$
F(u)=\begin{cases}
\displaystyle \frac{1}{\sqrt{1+12/u}}+0.04(1-u)^2, &u<1,\\[5pt]
\displaystyle \frac{1}{\sqrt{1+12/u}}, &u\ge1.
\end{cases}
$$

The associated impedance approximation is

$$
Z_0=\begin{cases}
\displaystyle\frac{60}{\sqrt{\varepsilon_{\mathrm{eff}}}}
\ln\!\left(\frac8u+\frac u4\right), &u\le1,\\[8pt]
\displaystyle\frac{120\pi}{\sqrt{\varepsilon_{\mathrm{eff}}}\left[u+1.393+0.667\ln(u+1.444)\right]}, &u>1.
\end{cases}
$$

The same method is used for the feed line, but with width $W_f$, producing its impedance $Z_f$. The S-parameters use a **fixed reference impedance of $50\ \Omega$**, which is not necessarily identical to the calculated ring or feed-line impedance.

### 5. Gap coupling and loaded resonance

The feed lines are separated from the ring by physical gaps. Energy transfers across each gap through its fringing electric field, giving **capacitive coupling**. A smaller gap generally increases capacitance and strengthens external coupling.

The simulator estimates the coupling capacitance $C_s$ (displayed as $C_{\mathrm{gap}}$) using a **Kirschning–Jansen–Koster microstrip gap model**. The estimate includes a feed-side shunt open-end capacitance $C_{P,\mathrm{feed}}$. The ring-side shunt capacitance from that gap model is neglected because the ring is continuous.

The gap formula originally describes two **collinear microstrip strips**. Here it is applied to a feed end facing a curved ring, so it is a useful educational approximation, **not a validated electromagnetic characterization of that geometry**.

The loading of the two gaps shifts the coupled resonance away from the ideal value. The simulator finds the coupled angular frequency $\omega_{\mathrm{res}}$ iteratively from


$$
\omega_{\mathrm{res}}^2 L_{\mathrm{eq}}
\left(
C_{\mathrm{eq}}+
\frac{2\,\mathrm{Im}\left[Y_{\mathrm{port}}(\omega_{\mathrm{res}})\right]}
{\omega_{\mathrm{res}}}
\right)=1
$$


where $Y_{\mathrm{port}}$ is the admittance seen at a ring tap through one coupling network and the terminated feed line. With capacitive loading, $f_{\mathrm{res}}=\omega_{\mathrm{res}}/(2\pi)$ is below the ideal $f_1$ for the standard design. The exact frequency shift depends on the estimated gap capacitance and the rest of the port network.

### 6. Losses and quality factors

The **unloaded quality factor** $Q_u$ characterizes the ring's internal losses without external port loading. The simulation considers approximate smooth-conductor and dielectric attenuation:

$$
\alpha_c\approx\frac{R_s}{Z_0W},\qquad
R_s=\sqrt{\frac{\pi f_1\mu_0}{\sigma}},
$$

$$
\alpha_d\approx\frac{\pi f_1\sqrt{\varepsilon_{\mathrm{eff}}}\tan\delta}{c_0},
$$

where the code uses copper conductivity $\sigma=5.8\times10^7\ \mathrm{S/m}$ and $W$ in metres. Its unloaded-Q approximation is

$$
Q_u\approx\frac{\pi}{(\alpha_c+\alpha_d)\,2\pi R}.
$$

The dielectric attenuation formula treats the substrate approximately as homogeneous; it can overestimate dielectric loss compared with a more detailed microstrip filling-factor treatment. Radiation, conductor roughness and other higher-order losses are not included.

The **external quality factor** $Q_{\mathrm{ext}}$ represents energy leaving through **one** of the two identical feed ports. In the implemented circuit model,


$$
Q_{\mathrm{ext}}=
\frac{\omega_{\mathrm{res}}C_{\mathrm{eq}}}
{\mathrm{Re}\left[Y_{\mathrm{port}}(\omega_{\mathrm{res}})\right]}
$$


The **loaded quality factor** $Q_L$ includes internal loss and coupling through both ports:

$$
\boxed{\frac1{Q_L}=\frac1{Q_u}+\frac2{Q_{\mathrm{ext}}}}.
$$

A higher $Q_L$ corresponds to a narrower resonance for a given resonant frequency, but **does not by itself guarantee a larger transmitted peak**; insertion loss also depends on internal loss and coupling.

The approximate 3-dB bandwidth is

$$
\boxed{\mathrm{BW}=\frac{f_{\mathrm{res}}}{Q_L}}.
$$

Use consistent frequency units: for example, if $f_{\mathrm{res}}$ is in GHz, multiply $f_{\mathrm{res}}/Q_L$ by $1000$ to obtain bandwidth in MHz.

### 7. S-parameters and frequency response

The two-port ring is described by scattering parameters:

- $S_{21}$ describes the ratio of the wave transmitted to Port 2 to the wave incident at Port 1.
- $S_{11}$ describes the wave reflected at Port 1 relative to its incident wave.

These quantities are **complex wave-amplitude ratios**, not power fractions. Their squared magnitudes represent power fractions when the ports are referenced and terminated consistently.

Near the fundamental coupled resonance, the simulator uses a **single-mode Lorentzian response**. With

$$
\delta=\frac{f-f_{\mathrm{res}}}{f_{\mathrm{res}}},
\qquad x=2Q_L\delta,
$$

its model is

$$
\boxed{S_{21}(f)=\frac{2Q_L/Q_{\mathrm{ext}}}{1+jx}},
\qquad
\boxed{S_{11}(f)=1-\frac{2Q_L/Q_{\mathrm{ext}}}{1+jx}}.
$$

The plotted magnitudes in decibels are

$$
|S_{21}|_{\mathrm{dB}}=20\log_{10}|S_{21}|,
\qquad
|S_{11}|_{\mathrm{dB}}=20\log_{10}|S_{11}|.
$$

The **insertion loss at coupled resonance** is reported as a nonnegative dB quantity:

$$
\boxed{\mathrm{IL}=-20\log_{10}\!\left(\frac{2Q_L}{Q_{\mathrm{ext}}}\right)}.
$$

At $f=f_{\mathrm{res}}$, the model gives

$$
|S_{21}|=\frac{2Q_L}{Q_{\mathrm{ext}}}
=1-\frac{Q_L}{Q_u},\qquad
|S_{11}|=\frac{Q_L}{Q_u}.
$$

These expressions explain why a weakly coupled, lossy ring can show a relatively small transmission peak and a shallow reflection dip, even though a resonance is present.

For the VSWR display, the reflection magnitude $|\Gamma|=|S_{11}|$ gives

$$
\mathrm{VSWR}=\frac{1+|\Gamma|}{1-|\Gamma|}.
$$

The VSWR graph limits the displayed vertical axis to 20 for readability; values may exceed that limit.

### 8. S-parameter phase, Smith chart and group delay

The **$S_{11}$ phase** represents the phase of the complex reflection coefficient in the model. The **Smith chart** plots the complex reflection coefficient $\Gamma=S_{11}$ as frequency varies, with a marker at the calculated coupled resonance when it lies within the selected sweep.

In this simulator, the Smith chart and plotted $S_{11}$ phase are **relative to the resonator plane**, not a fully de-embedded $50\ \Omega$ external port-plane phase. They are suitable for illustrating the chosen analytical response.

The group delay shown is the group delay of **$S_{21}$**, defined as

$$
\tau_g=-\frac{d\angle S_{21}}{d\omega}.
$$

For the implemented Lorentzian model,

$$
\boxed{\tau_g(f)=\frac{2Q_L}{\omega_{\mathrm{res}}(1+x^2)}},
\qquad \omega_{\mathrm{res}}=2\pi f_{\mathrm{res}}.
$$

It reaches its maximum at resonance:

$$
\tau_{g,\mathrm{max}}=\frac{2Q_L}{\omega_{\mathrm{res}}}.
$$

This is an idealized resonant contribution to group delay; the model does not simulate broadband feed-line background delay.

### 9. Parallel RLC equivalent circuit

Near resonance, the distributed ring is approximated by a parallel RLC resonant tank coupled to two ports through series capacitors. The tank values are

$$
C_{\mathrm{eq}}=\frac{\pi}{\omega_1 Z_0},
\qquad
L_{\mathrm{eq}}=\frac1{\omega_1^2 C_{\mathrm{eq}}},
\qquad
R_p=\frac{Q_u}{\omega_1 C_{\mathrm{eq}}},
$$

where $\omega_1=2\pi f_1$.

The tank reproduces the unperturbed fundamental frequency and internal Q of the analytical ring model. The coupling networks modify the loaded resonance and Q. The equivalent circuit's ground/reference node indicates an electrical **return path**; it does **not** mean that the physical copper ring is shorted to the ground plane. The values are an approximate near-resonance representation, **not uniquely measured lumped components**.

### 10. Standing-wave voltage and qualitative field distribution

The simulator illustrates the fundamental standing-wave pattern along the ring. For position angle $\phi$ measured from Port 1,

$$
V(\phi,t)\propto A\cos\phi\cos\theta,
\qquad
I(\phi,t)\propto A\sin\phi\sin\theta,
$$

where $\theta$ is the animated RF phase and $A$ is a normalized frequency-dependent amplitude.

This illustrative model places **voltage antinodes** at the feed coupling positions (Port 1 and the diametrically opposite Port 2) and **current antinodes** at the sides. The two voltage antinodes have opposite instantaneous polarity. Electric and magnetic stored energy alternate during the displayed RF cycle.

The frequency response used for this field animation is

$$
A(f)=\frac1{\sqrt{1+x^2}},
\qquad
\psi(f)=-\tan^{-1}x.
$$

Within **Results & analysis → Field Distribution**, the **Electric field (E)** and **Magnetic field (H)** controls show qualitative field intensity, field vectors, a cross-section, and an animated phase view. The displayed field patterns and fringing lengths are **illustrative**: they are not solutions to Maxwell's equations for the complete 3D structure. A frequency slider changes the analytical detuning around $f_{\mathrm{res}}$.

### 11. Interpretation of the simulation results

The main trends illustrated by the model are:

1. **Ring radius:** Increasing $R$ increases circumference and generally lowers $f_1$.
2. **Substrate permittivity:** Increasing $\varepsilon_r$ generally increases $\varepsilon_{\mathrm{eff}}$ and lowers the resonance frequency.
3. **Ring and feed widths:** Changing $W$ or $W_f$ changes microstrip impedance and effective permittivity; it may also affect coupling.
4. **Coupling gap:** Reducing $g$ generally strengthens capacitive coupling and changes $Q_{\mathrm{ext}}$, loaded bandwidth, and transmission level.
5. **Dielectric loss:** Increasing $\tan\delta$ raises the modelled attenuation, typically lowering $Q_u$ and modifying the resonant response.
6. **Sweep resolution:** A broad frequency sweep with too few points may miss the narrow shape of a resonance. The **Focus on Resonance** control selects approximately $f_{\mathrm{res}}\pm5\,\mathrm{BW}$; **Run Simulation** then generates the graphs for the selected frequency samples.

A resonance curve should therefore be interpreted together with its sweep range, sampling interval, $Q_L$, and the model's stated limitations.

### 12. Model assumptions and limitations

The Virtual Labs simulation is based on these approximations:

- A quasi-static microstrip effective-permittivity and characteristic-impedance model; frequency dispersion and curvature corrections are not solved explicitly.
- A Kirschning–Jansen–Koster **collinear-strip** capacitive-gap estimate adapted to a curved ring/feed geometry. This adaptation has **not** been verified by full-wave EM simulation or measurements.
- A simplified conductor/dielectric-loss model; radiation, metal surface roughness, and other parasitic losses are omitted.
- A **single fundamental mode** ($n=1$) Lorentzian response, intended for frequencies near the coupled resonance. Higher-order modes, broadband feed-through, and off-resonance background transmission are not included.
- The Smith chart and $S_{11}$ phase use the resonator-plane model response, not a complete port-plane calibration or electromagnetic de-embedding.
- Field Distribution is a conceptual animation, **not** a full-wave field solution.

The software warns when geometry or frequency falls outside selected documented ranges for its gap approximation. Even values inside these ranges do **not** constitute validation of the curved-ring coupling geometry.
