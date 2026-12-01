# AUV / ROV Power Distribution & Protection System

Custom power architecture, protection circuitry, and regulated buck conversion designed for a 6–8 thruster Autonomous Underwater Vehicle (AUV) competing in the TAC Challenge.

![System Power Block Diagram](docs/power-block-diagram.png)

## 1. System Overview & Power Architecture
* **Primary Battery Input:** 3S LiPo (`9.5 V – 12.6 V` nominal operating range, `5000 mAh`, `50C`) via `XT90PW` high-current connector.
* **High-Side Protection & Kill Switch:** `LM5060` high-side N-channel MOSFET controller driving parallel `CSD18510KCS` / `CSD18536KCS` MOSFETs, paired with a remote Hall-effect magnetic kill switch (`DRV5033` + `2N7002` inverter) and hardware undervoltage lockout (UVLO) to prevent battery over-discharge.
* **Propulsion Rail:** Direct battery bus feeding two 4-in-1 `60 A` ESCs driving `A2212` brushless thrusters, decoupled with bulk input capacitance and TVS transient suppression.
* **Compute & Avionics Rail (`5.1 V / 3 A` BEC):** Dedicated `TPS54302` (`400 kHz` synchronous buck) stepping down `3S` battery voltage to `5.1 V` for the Raspberry Pi 4 (running BlueOS) and ArduSub flight controller.

---

## 2. Key Engineering & Design Trade-Offs

### High-Side Protection & Magnetic Kill Switch (`LM5060`)
* **Why high-side switching:** Keeps system ground continuous across the AUV frame/tether while cleanly isolating battery power during emergency shutoff or UVLO events.
* **Simulation & Verification:** Modeled turn-off behavior, gate fall time, and high-current fault/inductive spike response in LTspice before PCB layout.

### Raspberry Pi `5.1 V / 3 A` Buck Converter (`TPS54302`)
* **Feed-Forward Compensation (`Cff`):** Placed `47 pF` (`C0G/NP0`) across the upper feedback resistor to introduce a phase-leading zero, improving transient recovery during sudden Raspberry Pi CPU/USB current steps.
* **MLCC DC-Bias Derating:** Sized output capacitance with parallel `22 µF` (`1206`) X5R/X7R ceramics so effective capacitance remains above `20 µF` at `5.1 V` bias, preventing undervoltage brownouts (`< 4.63 V`).
* **Hand-Assembly Constraints (DFM):** Selected leaded packages (`SOT-23-6` without exposed bottom thermal pads, `0805`/`1206` passives, and side-wrap shielded inductors) for reliable manual soldering and visual joint inspection.

---

## 3. Hardware & Layout Highlights

| Subsystem | Controller / Key IC | Input / Output | Protection & Key Features |
| :--- | :--- | :--- | :--- |
| **Main Smart PDB** | `LM5060` + `CSD18536KCS` | `9.5–12.6 V` In / High-Current Bus | Magnetic Hall kill switch (`DRV5033`), programmable UVLO, TVS surge clamping |
| **Pi 5.1 V BEC** | `TPS54302DDCR` | `9.5–12.6 V` In $\rightarrow$ `5.1 V @ 3 A` | `400 kHz` switching, `Cff` phase boost, `SMAJ5.8A` OVP clamp, top-pour thermal sinking |

![3D PCB Render](hardware/pcb-renders/pdb-top-3d.png)

---

## 4. Verification & Bring-Up Checklist
- [x] LTspice transient and UVLO cutoff simulation (`simulations/ltspice/`)
- [x] Schematic ERC and PCB DRC verification in Altium Designer / KiCad
- [ ] Bench power-supply bring-up (no-load `5.1 V` accuracy & switching node waveform check)
- [ ] Electronic load step test (`0.5 A` $\rightarrow$ `2.8 A` transient droop check for Raspberry Pi stability)
- [ ] Thermal imaging / thermocouple check at continuous `3 A` load
- [ ] Emergency magnetic kill-switch latency and UVLO trip threshold verification

---

## 5. Repository Contents
* `docs/` — Block diagrams, design rationale, and bench bring-up measurements
* `hardware/schematics/` — Exported PDF schematics for review without CAD tools
* `hardware/pcb-renders/` — Top/bottom 2D & 3D PCB layout views
* `simulations/ltspice/` — Pre-layout SPICE testbenches