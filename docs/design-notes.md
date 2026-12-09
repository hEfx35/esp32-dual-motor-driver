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

- PMODE pin strapping for IN/IN mode: **(verify)** in the datasheet.

### 4.3 Current sense (IPROPI)
- R_IPROPI = **2.7 kΩ**.
- Current mirror gain 450 µA/A **(verify)** → at 2.3 A: I_IPROPI = 1.035 mA (max 3 mA) → V = 1.035 mA × 2.7 kΩ ≈ **2.8 V**, within the ESP32 ADC range.

### 4.4 Hardware current limit (VREF)
- Divider from 3.3 V: R1 = 10 kΩ (top), R2 = 27 kΩ (bottom) → VREF = 3.3 × 27 / 37 ≈ **2.41 V**.
- I_limit = VREF / (A_IPROPI × R_IPROPI) = 2.41 / (450 µA/A × 2.7 kΩ) ≈ **1.98 A**.
- VREF allowed range: **(verify)**.

### 4.5 Control and status pins
- **nSLEEP:** one ESP32 GPIO shared by both drivers, with a pull-down resistor. Motors stay off during boot/reset and the line works as a software emergency stop.
- **nFAULT:** open-drain, pulled up to 3.3 V, read by an ESP32 GPIO (fault = low).
- **VM decoupling:** 0.1 µF ceramic next to the VM pin + ~100 µF ≥ 25 V bulk capacitor.

### 4.6 Thermal estimate
- R_DS(on) (HS + LS) = 120 + 120 mΩ max at 25 °C → 0.24 Ω.
- At 1 A: P = 1² × 0.24 = **0.24 W**; with R_θJA ≈ 40 °C/W **(verify, layout-dependent)** → ~10 °C rise.
- At stall (2.3 A): P ≈ 1.27 W → ~50 °C rise. Still safe, and the ~2 A current limit caps it further.
- Layout: thermal vias under the exposed pad into the GND plane.

## 5. Encoders

- Signals are unidirectional (encoder → MCU), counted by the ESP32 **PCNT** hardware unit instead of interrupts.
- Worst case: ~10,000 RPM no-load on the motor shaft → 10,000 / 60 × 11 × 4 ≈ **7,300 counts/s**, far below PCNT limits.
- Output type assumed open-collector → A/B pulled up to 3.3 V, no level shifter needed.
  - If the encoder module has on-board 5 V pull-ups: add a Schmitt-trigger buffer (e.g. 74LVC14) to bring the signal to 3.3 V.
- Encoder supply: 5 V LDO (~20 mA total). Not needed if the encoder works reliably at 3.3 V.
- Connector per motor: 6 pins (M+, M−, VCC, GND, A, B); 2 connectors in total.

## 6. Layout guidelines

- Short, wide motor current paths, kept separate from the logic area.
- Bulk capacitor close to the drivers' VM pins.
- Thermal vias under each DRV8874.
- ESP32 antenna at the board edge, away from motor and power sections, with keep-out.
- Continuous GND plane.

## 7. Open items

- [ ] Confirm 450 µA/A IPROPI gain, R_θJA, VREF range and PMODE strapping in the DRV8874 datasheet.
- [ ] Measure encoder output type (open-collector vs. push-pull/pull-up) and 3.3 V operation on the real motor.
- [ ] Next blocks: power, ESP32-S3 pin assignment, CAN, connectors.
- [ ] Altium schematic with hierarchical sheets.

---

## Türkçe özet

- **Kart:** ESP32-S3-WROOM-1, 2 × DRV8874, 2 × JGB37-520 12 V enkoderli motor, 3S Li-ion besleme.
- **Motor:** ~1 A yük, 2.3 A stall, 11 PPR (motor milinde). 65 mm teker ve 0.5 m/s için ~150 RPM → 150–200 RPM versiyon. Sayım/tur = 11 × 4 × oran.
- **Sürücü:** Tepe 6 A > 2.3 A. IN/IN PWM modu. R_IPROPI = 2.7 kΩ (2.3 A'de ~2.8 V). VREF 10k/27k → ~2.41 V → akım sınırı ~2 A. nSLEEP ortak + pull-down, nFAULT open-drain + 3.3 V pull-up. Isınma 1 A'de ~10 °C, stall'da ~50 °C.
- **Enkoder:** PCNT ile donanım sayacı, open-collector varsayımıyla 3.3 V pull-up. Motor başına 6 pinli konnektör.
- **Doğrulanacaklar:** 450 µA/A, R_θJA, VREF aralığı, PMODE; enkoder çıkış tipi ölçülecek.
