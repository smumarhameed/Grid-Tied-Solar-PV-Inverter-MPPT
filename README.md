# 4.8 kW Two-Stage Grid-Tied Solar PV Inverter with MPPT (MATLAB/Simulink)

A complete simulation model of a **single-phase, two-stage grid-connected photovoltaic (PV) inverter** featuring Perturb & Observe (P&O) Maximum Power Point Tracking (MPPT), DC-link voltage regulation, Phase-Locked Loop (PLL) grid synchronization, and an LCL harmonic filter compliant with **IEEE 1547**.

![System Architecture](images/01_simulink_architecture.png)

---

## Key System Specifications

| Parameter | Value / Topology |
| :--- | :--- |
| **Rated Output Power** | ~4.8 kW (at 1000 W/m², 25 °C) |
| **Converter Topology** | Two-Stage (DC-DC Boost + Single-Phase H-Bridge Inverter) |
| **MPPT Algorithm** | Perturb & Observe (P&O) |
| **DC-Link Voltage** | 400 V DC |
| **Utility Grid** | 230 V RMS, 50 Hz (Single-Phase) |
| **Grid Synchronization** | Single-Phase Phase-Locked Loop (PLL) |
| **Control Strategy** | Cascaded Dual-Loop PI (Voltage Loop + Current Loop w/ Feedforward) |
| **Output Filter** | Damped LCL Filter |
| **Grid Current THD** | **3.67%** at 26.68 A peak fundamental (IEEE 1547 < 5% compliant) |

---

## System Architecture

### Stage 1: PV Array & MPPT DC-DC Boost Converter
* Models a PV array operating under Standard Test Conditions (`1000 W/m²`, `25 °C`).
* Runs a custom MATLAB Function implementing **Perturb & Observe (P&O)** MPPT to continuously adjust the boost switch duty cycle (`D`) and extract maximum available solar power.
* Steps up the variable PV array voltage (`~325 V` at MPP) to feed a regulated **400 V DC-link**.

### Stage 2: Grid-Synchronized Single-Phase Inverter
* **PLL Synchronization:** Extracts the instantaneous phase angle ($\omega t$) of the `230 V / 50 Hz` grid to ensure unity power factor operation.
* **Dual-Loop Control:** An outer PI controller regulates the `400 V` DC bus to generate the peak current reference ($I_{\text{ref}}$), while an inner PI controller with grid-voltage feedforward shapes the injected sinusoidal current.
* **LCL Filtering:** Attenuates high-frequency PWM switching harmonics before grid injection.

---

## Simulation Results

### 1. Grid Synchronization & Unity Power Factor (`0.4 s – 0.6 s`)
Steady-state grid current (`26.68 A` peak) locked precisely in phase with the `230 V RMS` (`~325 V` peak) utility grid voltage, while the DC-link holds steady around `400 V`.

![Grid Sync Waveforms](images/02_grid_sync_waveforms.png)

### 2. MPPT Tracking & Power Extraction (`0.0 s – 0.6 s`)
Duty cycle progression, PV terminal voltage, and PV power converging to `~4.8 kW`.

![MPPT Scope](images/03_mppt_tracking_scope.png)

### 3. Harmonic Spectrum & IEEE 1547 Compliance
FFT analysis over 10 steady-state cycles (`0.4 s – 0.6 s`) confirms a **Total Harmonic Distortion (THD) of 3.67%**, well below the `5.0%` grid-code limit.

![FFT Analysis](images/04_fft_thd_analysis.png)

---

## How to Run the Simulation
1. Clone or download this repository.
2. Open **MATLAB R2024b** (or compatible version with **Simscape Electrical** installed).
3. Open `model/Grid_Tied_PV_Inverter_MPPT.slx`.
4. Click **Run** (simulation stop time: `0.6 s`, discrete solver sample time: `1e-5 s`).
5. Inspect waveforms via the Stage 1 and Stage 2 Scopes, or open `powergui` -> **FFT Analysis** to verify harmonic performance.

---

## Future Improvements
* Implement a 100 Hz moving-average/notch filter on $V_{\text{pv}}$ and $I_{\text{pv}}$ to decouple double-line-frequency ($2f$) ripple from MPPT sampling.
* Add dynamic irradiance and temperature step profiles (e.g., `1000 W/m²` $\rightarrow$ `600 W/m²`).
* Generate embedded C code for deployment on a TI C2000 or STM32 microcontroller.
