# Design Notes

Living document of design decisions for the ESP32-S3 dual motor driver board (Rev A). Values marked **(verify)** are still to be confirmed against datasheets or bench measurements.

## 1. System overview

- One board, two brushed DC motors (left/right wheel of a differential-drive robot).
- MCU: ESP32-S3-WROOM-1 module. Native USB, EN and BOOT buttons, antenna keep-out at the board edge, away from the motor area.
- Future host interface: micro-ROS over USB/Wi-Fi, subscribing to `/cmd_vel` and publishing `/odom`.

## 2. Power

- Source: 3S Li-ion, 12 V nominal, 12.6 V fully charged.
- Input path: fuse → P-MOSFET reverse-polarity protection → VM rail for the motor drivers.
- Logic: buck converter 12 V → 3.3 V for the ESP32-S3.
- Battery monitoring: resistor divider → ESP32 ADC.
- Detailed power block design is the next step.

## 3. Motor selection

**JGB37-520, 12 V, with hall encoder**

| Parameter | Value |
|---|---|
| Nominal voltage | 12 V |
| Load current (typ.) | ~1 A |
| Stall current | 2.3 A |
| Encoder | Hall, 11 PPR on the motor shaft (before the gearbox) |

- Target wheel: 65 mm diameter. For 0.5 m/s: 0.5 / (π × 0.065) ≈ 2.45 rev/s ≈ **147 RPM** → a 150–200 RPM gearbox version is recommended.
- The gearbox version only changes a firmware constant:
  `counts per wheel revolution = 11 × 4 × gear_ratio` (×4 quadrature decoding).
- Example, 1:30 gearbox: 11 × 30 = **330 pulses per wheel revolution**, **1320 counts** with ×4 decoding.
  With a 65 mm wheel: π × 65 mm / 1320 ≈ **0.155 mm per count**.

## 4. Motor driver: DRV8874 (one per motor)

### 4.1 Current capability
- Peak output current 6 A (datasheet) > 2.3 A stall current → OK.
- No continuous current rating is given; it is thermally limited (see 4.6).

### 4.2 Control mode
- PWM (IN/IN) mode:

| IN1 | IN2 | Output |
|---|---|---|
| 0 | 0 | Coast |
| 0 | 1 | Reverse |
| 1 | 0 | Forward |
| 1 | 1 | Brake |

- PMODE is tri-level: logic low = PH/EN, **logic high = PWM (IN/IN)**, Hi-Z = independent half-bridge. Tied to 3.3 V through **10 kΩ** (R9, R15). The mode is latched when the driver wakes from nSLEEP.

### 4.3 Current sense (IPROPI)
- R_IPROPI = **2.7 kΩ**.
- Current mirror gain A_IPROPI = 450 µA/A (typ., datasheet) → at 2.3 A: I_IPROPI = 1.035 mA (max 3 mA) → V = 1.035 mA × 2.7 kΩ ≈ **2.8 V**, within the ESP32 ADC range.
- **IPROPI filter:** 10 nF X7R (C9, C10) in parallel with R_IPROPI, placed next to the IPROPI pin, as recommended by the datasheet. It keeps PWM-edge current spikes from triggering current chopping early and smooths the ADC reading. τ = 2.7 kΩ × 10 nF = 27 µs (vs. 50 µs PWM period at 20 kHz); larger values would slow the current regulation response.

### 4.4 Hardware current limit (VREF)
- Divider from 3.3 V: R1 = 10 kΩ (top), R2 = 27 kΩ (bottom) → VREF = 3.3 × 27 / 37 ≈ **2.41 V**.
- I_limit = VREF / (A_IPROPI × R_IPROPI) = 2.41 / (450 µA/A × 2.7 kΩ) ≈ **1.98 A**.
- VREF recommended range 0–3.6 V (datasheet) → 2.41 V is OK.
- **One divider (R2/R3) is shared by both drivers** (net `VREF`): same limit for both motors, two fewer resistors.

### 4.5 Overcurrent / chopping mode (IMODE)
- IMODE is quad-level. Chosen: **62 kΩ to GND (level 3)** → cycle-by-cycle current chopping at the VREF limit + overcurrent protection with **outputs latched off**.

| IMODE | Chopping | Overcurrent response |
|---|---|---|
| GND | Fixed off-time | Auto retry |
| 20 kΩ | Cycle-by-cycle | Auto retry |
| **62 kΩ** | **Cycle-by-cycle** | **Latched off** |
| Hi-Z | Fixed off-time | Latched off |

- Rationale: a stall at start-up or on a slope must **not** shut the motor down, it is only current-limited (~2 A). The firmware detects a real stall from IPROPI + encoder (high current, no counts) and decides. A short circuit (OCP) is a real fault, so outputs latch off; reset by toggling `MOT_nSLEEP` (or removing VM).
- **One 62 kΩ resistor per driver** (R1, R10) on separate nets `M1_IMODE` / `M2_IMODE`. A shared resistor would put both IMODE pins in parallel and shift the detected level.
- 62 kΩ ±1% is inside the datasheet window (57.6–66.4 kΩ).
- **Firmware note:** in cycle-by-cycle mode the driver also pulls **nFAULT low while it is chopping** (indicator only, no functional effect). So nFAULT low ≠ fault by itself; the firmware must read it together with the IN states / IPROPI. A latched OCP keeps nFAULT low until reset.

### 4.6 Control and status pins
- **nSLEEP:** one ESP32 GPIO shared by both drivers (net `MOT_nSLEEP`), a single **100 kΩ** pull-down (R7). Motors stay off during boot/reset and the line works as a software emergency stop.
- Side effect: resetting a latched fault on one driver also restarts the other one (acceptable for a diff-drive robot, both wheels should stop anyway).
- **nFAULT:** open-drain, **separate net per driver** (`M1_nFAULT`, `M2_nFAULT`), each with its own 10 kΩ pull-up to 3.3 V (R4, R11), so the ESP32 knows which motor faulted.
- **VM decoupling (per driver):** Panasonic EEUFM1E101B 100 µF 25 V low-ESR electrolytic (C1, C5) + Murata GRM188R71H104KA93D 0.1 µF 50 V X7R (C2, C6) next to the VM pin.
- **Charge pump:** CPH–CPL 22 nF 50 V (C3, C7), VCP–VM 0.1 µF 50 V (C4, C8). 50 V parts chosen because of the DC-bias capacitance drop of small MLCCs at 12–24 V.

### 4.7 Thermal estimate
- R_DS(on) (HS + LS) = 120 + 120 mΩ max at 25 °C → 0.24 Ω.
- At 1 A: P = 1² × 0.24 = **0.24 W**; with R_θJA ≈ 40 °C/W **(verify, layout-dependent)** → ~10 °C rise.
- At stall (2.3 A): P ≈ 1.27 W → ~50 °C rise. Still safe, and the ~2 A current limit caps it further.
- Layout: thermal vias under the exposed pad into the GND plane.

## 5. Encoders

- Signals are unidirectional (encoder → MCU), counted by the ESP32 **PCNT** hardware unit instead of interrupts.
- Worst case: ~10,000 RPM no-load on the motor shaft → 10,000 / 60 × 11 × 4 ≈ **7,300 counts/s**, far below PCNT limits.
- **Encoder supply: 3.3 V** (the JGB37-520 encoder datasheet allows 3.3–5 V). Signals are therefore already 3.3 V logic → **no 5 V regulator and no level shifter**.
- A/B pulled up to 3.3 V with 10 kΩ (R5, R6, R12, R13).

### 5.1 Motor connector
- **JST B6B-XH-AM(LF)(SN)** (J1 = M1, J2 = M2), 3 A per pin > 2.3 A stall. Mating housing XHP-6 with SXH-series crimp contacts.
- Pin order matches the motor's cable, so the stock cable can be re-crimped straight:

| Pin | Signal | Wire colour |
|---|---|---|
| 1 | M+ (OUT1) | Red |
| 2 | M− (OUT2) | White |
| 3 | ENC_A | Yellow |
| 4 | ENC_B | Green |
| 5 | 3.3 V | Blue |
| 6 | GND | Black |

### 5.2 Passives
- 0603 is the standard size. Resistors ±1% thin/thick film (Stackpole RMCF / Yageo RT, AC, AF series in the current sheet).

## 6. Layout guidelines

- Short, wide motor current paths, kept separate from the logic area.
- Bulk capacitor close to the drivers' VM pins.
- Thermal vias under each DRV8874.
- ESP32 antenna at the board edge, away from motor and power sections, with keep-out.
- Continuous GND plane.

## 7. Open items

- [x] Confirm IPROPI gain (450 µA/A), VREF range (0–3.6 V), PMODE and IMODE levels in the DRV8874 datasheet.
- [x] Motor driver sheet drawn and ERC-checked ([hardware/schematic/Motor_Driver.pdf](../hardware/schematic/Motor_Driver.pdf)).
- [ ] R_θJA depends on layout, check after Rev A layout.
- [ ] Verify the 3.3 V encoder supply on the real motor (clean A/B edges at full speed).
- [ ] Check the electrolytic footprint polarity (C1, C5): the + pad on the PCB footprint must match the + side of the symbol.
- [ ] Next sheets: power, ESP32-S3 pin assignment, CAN, connectors. Convert the motor sheet's net labels to sheet ports when connecting.

---

## Türkçe özet

- **Kart:** ESP32-S3-WROOM-1, 2 × DRV8874, 2 × JGB37-520 12 V enkoderli motor, 3S Li-ion besleme.
- **Motor:** ~1 A yük, 2.3 A stall, 11 PPR (motor milinde). 65 mm teker ve 0.5 m/s için ~150 RPM → 150–200 RPM versiyon. Sayım/tur = 11 × 4 × oran.
- **Sürücü (U1 = sol, U2 = sağ, DRV8874PWPR):** Tepe 6 A > 2.3 A. PMODE 10k ile 3.3 V'a → PWM (IN/IN). R_IPROPI = 2.7 kΩ + paralel 10 nF filtre (C9/C10). Tek ortak VREF bölücü 10k/27k → ~2.41 V → ~2 A akım sınırı.
- **IMODE = 62 kΩ (her sürücüye ayrı):** cycle-by-cycle chopping, kısa devrede çıkışlar kilitlenir (reset: nSLEEP). Stall kapatmaz, sadece sınırlar; stall'ı firmware IPROPI + enkoderle anlar. Not: chopping sırasında nFAULT da low olur, firmware bunu IN durumuyla birlikte yorumlamalı.
- **Pinler:** nSLEEP ortak + tek 100k pull-down; nFAULT her sürücüye ayrı 10k pull-up.
- **Kondansatörler:** 100 µF 25 V low-ESR + 0.1 µF 50 V (VM), 22 nF 50 V (CPH-CPL), 0.1 µF 50 V (VCP-VM). DC bias yüzünden 50 V.
- **Enkoder:** 3.3 V ile besleniyor → 5 V regülatör ve seviye dönüştürücü yok. 1:30 redüktörde 1320 sayım/tur, 65 mm tekerde ~0.155 mm/sayım.
- **Konnektör:** JST XH 6 pin (B6B-XH-AM), motor kablo sırasıyla: M+, M−, A, B, 3.3 V, GND.
- **Şematik:** [hardware/schematic/Motor_Driver.pdf](../hardware/schematic/Motor_Driver.pdf).
