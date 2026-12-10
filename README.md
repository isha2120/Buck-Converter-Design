# Design of a Closed-Loop Synchronous Buck Converter

🗃️ 48 V to 12 V synchronous buck converter in CCM with bootstrap gate drive and Type III compensation | TINA-TI<br>
📌 EE 299 Project Course, Prof. Madhav Pathak, IIT Gandhinagar<br>
🗓️ Jan '26 – Apr '26<br>
🖼️ [Poster](docs/Closed_loop_Buck_Converter.pdf) for the final closed-loop design, its formulae and all results<br>
📊 [Mid-semester slides](docs/Midsem_Slides.pdf) for the open-loop design, the four topologies simulated on the way and the bootstrap sizing

Done by Ineesha Sankar and Anuj Choithani; all design and simulation were done jointly.

## Reading Guide

- **This README** summarises the project. It gives the specifications, the design values, the progression of topologies, the bootstrap and compensator design, and the main results.
- **The poster** has the governing formulae, the Bode plots of the LC filter and of the compensator (the latter marked as from [4]), and a discussion of the converter's loss mechanisms.
- **The mid-semester slides** show the circuit and waveforms of each topology in turn, with the numerical design steps. Their block diagram of a half-bridge gate driver follows [5].

## Highlights

- Designed a 48 V to 12 V closed-loop synchronous buck converter in CCM using TINA-TI, with a **bootstrap gate driver** for the high-side MOSFET, and analysed its conduction and switching losses.
- Designed a **Type III compensator** to remove steady-state error and improve phase margin, verifying closed-loop stability through Bode analysis and transient response for a 1 A to 500 mA load step.
- Achieved **< 10 mV** output ripple and **< 30 %** inductor current ripple at a **100 kHz** switching frequency.

## Specifications and Design

| Parameter | Value |
|---|---|
| Input voltage | 48 V |
| Output voltage | 12 V |
| Load | 120 Ω (100 mA) |
| Switching frequency | 100 kHz |
| Output voltage ripple | ≤ 10 mV |
| Inductor current ripple | ≤ 30 % of the output current |

With the CCM relations for a synchronous buck converter [1], V<sub>out</sub> = D·V<sub>in</sub>, L<sub>min</sub> = R<sub>L</sub>(1 − D)/2f<sub>sw</sub>, Δi = V<sub>in</sub>D(1 − D)/Lf<sub>sw</sub> and ΔV<sub>o</sub> = V<sub>in</sub>D(1 − D)/8LCf<sub>sw</sub><sup>2</sup>:

| Quantity | Value |
|---|---|
| Duty cycle D | 0.25 |
| Minimum inductance for CCM | 450 µH |
| Inductance for Δi = 30 mA | 3 mH |
| Output capacitance | 3.75 µF |

## Topologies Simulated

1. **Asynchronous buck converter**, with a high-side switch and a freewheeling diode.
2. **Synchronous buck converter with ideal switches**, the diode replaced by a low-side switch.
3. **Synchronous buck converter with MOSFETs and ideal PWM**. Δi<sub>out</sub> = 29.4 mA at i<sub>out</sub> = 100.95 mA (29 %), and ΔV<sub>out</sub> = 9.91 mV.
4. **Synchronous buck converter with MOSFETs and a bootstrap circuit** for the high-side gate drive.
5. **Closed-loop synchronous buck converter** with a Type III compensator, a PWM comparator and the bootstrap gate drive.

## Bootstrap Gate Drive

The source of the high-side MOSFET is the switching node, which swings between ground and the supply, so its gate must be driven above the instantaneous source voltage. A bootstrap capacitor charged while the low-side switch conducts provides this voltage. It was sized with the relations of [2], [3]:

ΔV<sub>boot</sub> = V<sub>cc</sub> − V<sub>f</sub> − V<sub>GS</sub>, Q<sub>boot</sub> = Q<sub>gate</sub> + (I<sub>GSS</sub> + I<sub>lk,diode</sub>)(1 − D)T, C<sub>boot</sub> = Q<sub>boot</sub>/ΔV<sub>boot</sub>, and R<sub>boot</sub>C<sub>boot</sub> = τ with 5τ shorter than the charging time,

which gives C<sub>boot</sub> > 2.79 nF and R<sub>boot</sub> < 500 Ω.

<img src="images/switching_waveforms.png" alt="Inductor current, gate voltage, gate-source voltage and switching-node voltage" width="560">

*Inductor current I<sub>L</sub>, gate voltage V<sub>G</sub>, gate-to-source voltage V<sub>GS</sub> and switching-node voltage V<sub>S</sub>.*

## Closed Loop with Type III Compensation

<img src="images/closed_loop_schematic.png" alt="Closed-loop synchronous buck converter with Type III compensator, and Type I compensator" width="720">

*(a) Closed-loop synchronous buck converter with the Type III compensator, (b) Type I compensator.*

The LC output filter places a pair of resonant poles at about 1.5 kHz, which cause a 180° phase drop and would make the loop unstable if left uncompensated. The Type III compensator provides three poles and two zeros.

- **Pole at the origin.** Acts as an integrator, giving high DC gain and removing the steady-state error.
- **Two zeros near the LC resonance.** Cancel the phase lag of the filter poles and raise the phase around the crossover frequency, which increases the phase margin and allows a higher crossover frequency and a faster loop response.
- **Two high-frequency poles.** Placed well above the crossover frequency so that the gain rolls off at the switching frequency and switching noise is not amplified.

The error-amplifier output is compared with a voltage ramp to generate the PWM signal.

<img src="images/ea_ramp_comparator.png" alt="Error amplifier output, ramp and comparator output" width="560">

*Error-amplifier output V<sub>EA</sub>, ramp V<sub>ramp</sub> and comparator output V<sub>comp</sub>.*

## Results

<img src="images/output_vi.png" alt="Output voltage and current for a fixed load and a load step" width="620">

*(a) Output voltage and current for a fixed load, (b) output voltage for a load step from 1 A to 500 mA.*

- For a fixed load, the output settles at 12 V in 1.68 ms, with an overshoot to 15.53 V.
- For a load step from 1 A to 500 mA, the output recovers to 12 V after a short transient.

The main non-ideal losses are the copper loss in the inductor windings and traces, the switching loss from the overlap of voltage and current during each transition, the diode or body-diode loss during freewheeling and dead time, and the reverse-recovery loss of the body diode.

## Future Work

1. Design a dedicated gate driver for the half-bridge.
2. Integrate the half-bridge driver with the buck converter.
3. Implement and optimise dead-time control to prevent shoot-through and reduce switching loss.

## Credits

- The driver circuit shown in the mid-semester slides as a direction for future work was made by Mr. Ayush Tiwari.
- The design formulae are from the application notes below, as cited where they are used.

## References

[1] Texas Instruments, "Bootstrap Circuitry for High-Side Gate Drive," Application Report SLVA057. [Online]. Available: https://www.ti.com/lit/an/slva057/slva057.pdf

[2] Fairchild Semiconductor, "AN-6076: Bootstrap Circuit for High-Voltage Gate-Drive IC," Application Note, Rev. 1.0.0, Sep. 2008. [Online]. Available: https://www.onsemi.com/pub/collateral/an-6076.pdf

[3] M. Diallo, "Bootstrap Circuitry Selection for Half-Bridge Configurations," Texas Instruments, Application Report SLUA887A, Aug. 2018, rev. Sep. 2023. [Online]. Available: https://www.ti.com/lit/an/slua887a/slua887a.pdf

[4] Texas Instruments, "Designing Bootstrap Circuits for Gate Drive Applications," Application Report SLVA662. [Online]. Available: https://www.ti.com/lit/an/slva662/slva662.pdf

[5] B. Madhaiyan and S. Palaniappan, "Introduction to Gate Drivers for Power Electronics," Talema Group. [Online]. Available: https://talema.com/gate-driver-introduction/

