# Class-D Half-Bridge Audio Amplifier

This repository documents an educational half-bridge Class-D audio amplifier designed and simulated in LTspice and later transferred to a KiCad PCB layout. The goal was to understand the main stages of a switching audio amplifier: triangle-wave generation, PWM modulation, dead-time generation, gate driving, the MOSFET half-bridge, and the output reconstruction filter.

The design is based on the report **"Simulation and Construction of a Half-Bridge Class D Audio Amplifier"** by Johan Engstrand, Niklas Kavathatzopoulos, and Jonathan Nordenholm. 

---

## Repository Tree

```text
.
├── README.md
├── Class_D.asc
├── Class_D.kicad_pro
├── Class_D.kicad_sch
├── DeadSync.kicad_sch
├── Class_D.kicad_pcb
├── 74HC/
│   ├── 74HC.lib
│   ├── 74hc00.asy
│   └── 74hc04.asy
└── images/
    ├── ltspice_schematic.png
    ├── pcb_3d_render.png
    ├── filter_transfer_function.png
    ├── input_output_transient.png
    └── pwm_deadtime_waveforms.png
```

## Reference Design

External reference used for the original design idea:

```text
Simulation and Construction of a Half-Bridge Class D Audio Amplifier
Johan Engstrand, Niklas Kavathatzopoulos, Jonathan Nordenholm
Uppsala University, 2018
```
---

## Full LTspice Schematic

![LTspice schematic](images/ltspice_schematic.png)

The full LTspice circuit contains the following stages.

### 1. Triangle-Wave Generator

The triangle-wave generator uses two active stages: one comparator/Schmitt-trigger stage and one integrator stage. The Schmitt trigger produces a square waveform and the integrator converts it into a triangle waveform. The triangle wave is the high-frequency carrier used by the PWM modulator.

The triangle-wave frequency was chosen to be around 200 kHz, which keeps the switching frequency far above the audio band and makes it easier for the output low-pass filter to attenuate the PWM carrier.

### 2. Comparator / PWM Stage

The comparator compares the audio input with the triangle wave. When the audio signal is higher than the triangle wave, the comparator output switches high. When the audio signal is lower, the comparator output switches low. This creates a PWM signal whose duty cycle follows the audio input.

The input signal must stay bounded inside the triangle waveform. If the input amplitude exceeds the triangle amplitude, the PWM saturates and clipping occurs.

### 3. Dead-Time Generator

The dead-time generator creates a small delay between the high-side and low-side switching commands. This prevents both MOSFETs from being on at the same time. If both MOSFETs conduct together, shoot-through current flows directly from the supply to ground, causing high losses and possible damage.

In this LTspice model the dead time is controlled with:

```text
.param T_d=100n
```

Reducing `T_d` reduces harmonic distortion because the PWM waveform is less distorted by the blanking time. However, reducing `T_d` also increases switching overlap risk and reduces efficiency.

The measured cases were:

| Dead time | Supply power | Output power | Efficiency | THD |
| --- | ---: | ---: | ---: | ---: |
| `T_d = 100 ns` | `5.82 W` | `4.71 W` | `≈ 81%` | `≈ 1.5%` |
| `T_d = 50 ns` | `9.57 W` | `4.97 W` | `≈ 52%` | `≈ 0.6%` |

The distortion is  high and it highlights that the design still has significant room for improvement. Since this was an educational project, those results are useful for showing the tradeoff between dead time, efficiency, and THD.

### 4. Level Shifter and Gate Drivers

The PWM from the logic stage cannot directly drive both MOSFETs because the high-side and low-side devices have different source references. The level-shifting stage moves the PWM signal to a voltage range suitable for the high-side MOSFET. The BJT push-pull drivers increase gate current so the MOSFET gates charge and discharge faster.

The BJT devices used here are 2N3904 and 2N3906. They were chosen because they are common, easy to simulate, and fast enough for this switching stage.

### 5. Half-Bridge Switching Stage

The power stage uses one high-side PMOS and one low-side NMOS. The PMOS connects the switching node to the positive supply, while the NMOS connects it to ground. The output node is therefore a high-power PWM waveform.

The output MOSFET models used were NMOS: SIJA72ADP and PMOS: AOD4185. They were chosen because they are practical power-MOSFET models with low on-resistance and suitable switching behavior for simulation. Fast diodes such as `MURS320` are used around the output stage for  current-spike paths caused by the inductive filter.

### 6. Output Filter and Load

The output of the half-bridge is still PWM, so it must be filtered before reaching the load. The output filter is a multi-section LC low-pass network plus a large series coupling capacitor. It passes the audio-frequency component and attenuates the high-frequency PWM carrier.

---

## PCB Render

![KiCad 3D PCB render](images/pcb_3d_render.png)

The PCB was designed in KiCad after the LTspice simulation. The layout keeps the signal/logic section separate from the power stage and output filter, with a ground pour.

---

## PWM and Dead-Time Waveforms

![PWM and dead-time waveforms](images/pwm_deadtime_waveforms.png)

The plot shows the high-side and low-side PWM signals along with the triangle wave. The two PWM signals are not allowed to turn on at the same time. The small blank interval between transitions is the dead time.

---

## Input and Output Transient Simulation

![Input and output transient](images/input_output_transient.png)

The transient result compares the input sine wave and the reconstructed output waveform.

---

## Output Filter Transfer Function

![Output filter transfer function](images/filter_transfer_function.png)

The transfer function was measured separately because the full Class-D amplifier is a switching circuit. For this reason, AC analysis was applied only to the passive output filter.
The response is mostly flat through the main audio range, with the passband roughly from `60 Hz` to around `20 kHz`.

After about 20–30 kHz, the gain begins to roll off more noticeably. Near the switching/PWM frequency range, the higher-order output filter provides steep attenuation, reaching roughly -80 dB to -85 dB.

---

## Limitations and Possible Improvements

This project was made only for educational purposes and has a lot of room for improvement. The main next steps could be:

- Add feedback to reduce distortion and improve output regulation.
- Use a full-bridge output stage to remove the output coupling capacitor and improve power delivery.
- Supply regulation and local decoupling around the logic, drivers, and power stage.
- Rework the LC output filter for a flatter audio passband and stronger PWM attenuation.
- Replace the simple discrete level-shifter/driver stage with a more robust half-bridge gate-driver solution.

