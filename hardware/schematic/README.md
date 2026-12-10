# Schematic (Rev A)

Altium Designer multi-sheet schematic in a flat structure (no sheet symbols). Each functional block is a separate sheet; Net Identifier Scope is set to **Global**, so net labels with the same name connect across sheets.

| Sheet | Status | Files |
|---|---|---|
| Motor driver (2 × DRV8874 + motor/encoder connectors) | Done, validated | [Motor_Driver.SchDoc](Motor_Driver.SchDoc), [Motor_Driver.pdf](Motor_Driver.pdf) (PDF predates C9/C10) |
| Power (RPP, fuse, buck 3.3 V, battery sense) | Planned | – |
| ESP32-S3 (MCU, USB, buttons, pin assignment) | Planned | – |
| CAN + expansion connectors | Planned | – |


![Motor driver sheet](Motor_Driver_preview.png)

## Motor_Driver sheet: reference designators

| Ref | Part | Function |
|---|---|---|
| U1, U2 | TI DRV8874PWPR | H-bridge, U1 = M1 (left), U2 = M2 (right) |
| C1, C5 | Panasonic EEUFM1E101B, 100 µF 25 V low-ESR | VM bulk |
| C2, C6 | Murata GRM188R71H104KA93D, 0.1 µF 50 V X7R | VM local decoupling |
| C3, C7 | Murata GCE188R71H223MA01D, 22 nF 50 V X7R | CPH–CPL charge pump |
| C4, C8 | 0603B104K500CT, 0.1 µF 50 V | VCP–VM charge pump |
| C9, C10 | KEMET C0603C103K5RACTU, 10 nF 50 V X7R | IPROPI filter, parallel to R8 / R14 |
| R2, R3 | 10 kΩ / 27 kΩ | Shared VREF divider (≈2.41 V) |
| R8, R14 | 2.7 kΩ | R_IPROPI |
| R1, R10 | 62 kΩ | IMODE (level 3) |
| R9, R15 | 10 kΩ | PMODE pull-up to 3.3 V (PWM mode) |
| R4, R11 | 10 kΩ | nFAULT pull-ups |
| R7 | 100 kΩ | Shared nSLEEP pull-down |
| R5, R6, R12, R13 | 10 kΩ | Encoder A/B pull-ups to 3.3 V |
| J1, J2 | JST B6B-XH-AM(LF)(SN) | Motor + encoder connector |

## Sheet nets (to the ESP32 sheet)

| Net | Direction (ESP32 view) | Notes |
|---|---|---|
| `M1_IN1`, `M1_IN2`, `M2_IN1`, `M2_IN2` | Output (PWM) | Currently single-pin nets; ERC error expected until the ESP32 sheet is added |
| `MOT_nSLEEP` | Output | Shared by both drivers, 100 kΩ pull-down |
| `M1_nFAULT`, `M2_nFAULT` | Input | Open-drain, separate per driver |
| `M1_IPROPI`, `M2_IPROPI` | ADC input | 0–~2.8 V |
| `M1_ENC_A/B`, `M2_ENC_A/B` | Input (PCNT) | 3.3 V logic |

## ERC status

Validated in Altium. Only expected messages remain:
- Errors: `Mx_INx` nets have a single pin (resolved when the ESP32 sheet is connected).
- Warnings: benign "net has no driving source" on passive/open-drain nets.
