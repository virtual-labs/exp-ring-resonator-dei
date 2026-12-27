## Procedure

1. Click the **Concept** tab to review the structure, key concepts. Read the explanation of impedance matching in **Why 50 Ω?**, then select **Design & Simulation**.

2. **Enter the design parameters.** In the left-hand **Design Parameters** panel, set or retain the following default values:

   | Input section | Parameter | Symbol | Default value |
   |---|---|---|---:|
   | Ring geometry | Ring radius (mean radius) | $R$ | 10.91 mm |
   | Ring geometry | Strip width | $W$ | 3 mm |
   | Substrate & material | Relative permittivity | $\varepsilon_r$ | 4.4 |
   | Substrate & material | Loss tangent | $\tan\delta$ | 0.02 |
   | Substrate & material | Substrate height | $h$ | 1.6 mm |
   | Feed & coupling | Coupling gap | $g$ | 0.3 mm |
   | Feed & coupling | Feed line width | $W_f$ | 3 mm |
   | Feed & coupling | Feed line length | $L_f$ | 10 mm |

3. **Check or adjust the inputs.** Type values directly, or use the input step arrows / keyboard up and down arrow keys. Preset menus are available separately for **Permittivity** and **Loss tangent**; select the required value in each field when studying a different substrate. Verify that the panel displays **All parameters are within valid range.** Correct any highlighted invalid values before proceeding.

4. **Inspect the geometry.** Under **Geometry preview**, switch between **3D View**, **Top View**, and **Cross-section**. Identify the ring conductor, substrate, ground plane where shown, feed lines, and coupling gaps. In **3D View**, drag the model or use arrow keys to rotate it, and use the **−** and **+** controls to zoom. Change the ring radius or coupling gap briefly to observe the live geometry update, then restore the desired values.

5. **Observe the live analytical values.** Review the displayed **$f_{\mathrm{res}}$ (coupled)**, **$Q_u$**, **$Q_{\mathrm{ext}}$**, **$Q_L$**, **BW −3 dB**, and **Insertion loss at $f_{\mathrm{res}}$** tiles. Open **Additional live parameters** to inspect **$f_1$ (ideal)**, **$Z_0$**, effective permittivity, circumference, **$C_{\mathrm{gap}}$**, and other estimates. These values respond to valid design-input changes; they are not a substitute for running the frequency sweep.

6. **Configure the frequency sweep.** In the left-hand **Frequency sweep** section, examine **Start frequency**, **Stop frequency**, and **Sweep points**. Their defaults are **0.5 GHz**, **6 GHz**, and **201 points**. For a detailed view of the fundamental resonance, click **Focus on Resonance**. This sets a sweep around the calculated coupled resonant frequency (approximately $f_{\mathrm{res}}\pm5\,\mathrm{BW}$). **Focus on Resonance changes the frequency settings only; it does not execute the simulation.**

7. **Run the simulation.** Click **Run Simulation** in the left-hand action area. Wait for the run to complete and confirm that the results are current. If any input or sweep value is changed afterward, the old plots no longer represent the updated configuration; click **Run Simulation** again. Use **Reset** to restore the default design when required.

8. **Study the S-parameters.** In **Results & analysis**, select the **S-parameters** tab. Examine the **$S_{21}/S_{11}$ Magnitude** and **$S_{11}$ Phase** graphs. Identify the transmission response near $f_{\mathrm{res}}$, the analytical resonance markers, and the shaded analytical **−3 dB bandwidth** on the magnitude graph. Switch between **dB** and **VSWR** to compare the response formats. Use the graph hover readouts where available.

9. **Inspect the other frequency-response views.** Select **Smith Chart** to observe the reflection-coefficient locus and resonance marker. Select **Group Delay** to examine the variation of $S_{21}$ group delay near resonance. Select **Standing Waves** to examine the normalized $n=1$ voltage pattern around the ring and compare its magnitude with the signed standing-wave trace. These are separate tabs in **Results & analysis**, not additional pages below one another.

10. **Explore the fields.** Select **Field Distribution** within **Results & analysis**. Choose **Electric field (E)** and **Magnetic field (H)** in turn. Move the operating-frequency slider from below $f_{\mathrm{res}}$ through resonance to above it, and examine the field patterns, **Cross-section A–A′**, and **Phase and stored energy** displays. Click **Play** to view a slowed-down RF cycle; use the playback control, **Speed**, **Field vectors**, **Field intensity**, and field-panel **Reset** to explore the illustration.

11. **Examine the equivalent circuit and results.** Select **Equivalent Circuit** within **Results & analysis**. Identify the two series coupling capacitors and the parallel RLC resonator. Compare its **$R_p$**, **$L_{\mathrm{eq}}$**, **$C_{\mathrm{eq}}$**, and **$C_{\mathrm{gap}}$** values with the analytical results. Expand **Run results summary** to view the full **Results Summary** and record the results of the completed run.

12. **Repeat and compare.** Change **one parameter at a time**, such as ring radius $R$, coupling gap $g$, or relative permittivity $\varepsilon_r$. Inspect the updated geometry and live values, click **Focus on Resonance** if needed, and then click **Run Simulation**. Record the new results and compare the change in resonance frequency, loaded quality factor, bandwidth, and insertion loss. Click the main **Reset** button when finished.

### Suggested Observation Table

| Trial | Changed parameter | $R$ (mm) | $g$ (mm) | $\varepsilon_r$ | $f_1$ (GHz) | $f_{\mathrm{res}}$ (GHz) | $Q_L$ | BW (MHz) | Insertion loss (dB) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Default design | | | | | | | | |
| 2 | Ring radius | | | | | | | | |
| 3 | Coupling gap | | | | | | | | |
| 4 | Permittivity | | | | | | | | |

### Notes

- The title of the experiment is **Ring Resonator**. Its modeled physical structure is a **microstrip ring resonator**.
- $f_1$ is the ideal, unperturbed fundamental frequency; $f_{\mathrm{res}}$ is the coupled resonant frequency predicted by the analytical loading model. They may differ.
- The frequency-response plots represent the **fundamental ($n=1$) mode only**; the displayed ideal $2f_1$ estimate is not an additional simulated resonance.
- **Focus on Resonance** must be followed by **Run Simulation** to generate an updated sweep.
- The **Field Distribution** animation and geometry illustrations are qualitative. The ring-gap coupling and RLC results are analytical estimates, not full-wave electromagnetic or measurement-validated results.
