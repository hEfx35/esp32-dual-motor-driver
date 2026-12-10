# esp32-dual-motor-driver

ESP32-S3 based dual DC motor driver board (DRV8874) for a ROS2 diff-drive robot.

> **Status:** Design phase. Rev A schematic in progress (Altium Designer): motor driver sheet done ([PDF](hardware/schematic/Motor_Driver.pdf)). Firmware development starts in parallel on an ESP32-S3 DevKit + off-the-shelf driver modules.

## Goal

A single, compact board that drives the left and right wheels of a differential-drive mobile robot, reads their quadrature encoders, monitors current and battery voltage, and talks to a ROS2 host over micro-ROS (`/cmd_vel` in, `/odom` out). It is the first hardware building block of a larger robotics project (mobile robot → SLAM/Nav2 → CAN bus / BLDC-FOC → mobile manipulator).

## Key specifications (Rev A target)

| Item | Choice |
|---|---|
| MCU | ESP32-S3-WROOM-1 module, native USB (no USB-UART bridge), EN/BOOT buttons |
| Motor drivers | 2 × TI DRV8874 (one per motor), PWM (IN/IN) control |
| Motors | 2 × JGB37-520 12 V gear motors with hall encoders |
| Current sensing | DRV8874 IPROPI → ESP32 ADC, hardware current limit via VREF (~2 A), cycle-by-cycle chopping, latched OCP |
| Encoders | Powered at 3.3 V (no level shifting), ESP32 PCNT hardware counters, ×4 quadrature decoding |
| Motor connectors | 2 × JST XH 6-pin (M+, M−, A, B, 3.3 V, GND) |
| Power input | 3S Li-ion (12 V nominal, 12.6 V full) |
| Protection | P-MOSFET reverse-polarity protection + fuse |
| Logic supply | Buck converter 12 V → 3.3 V |
| Monitoring | Battery voltage divider → ADC, nFAULT lines → GPIO |
| Expansion | I2C (IMU), spare UART, CAN transceiver + connector (ESP32-S3 TWAI) |

## Block diagram

```
3S Li-ion ──► Fuse ──► P-MOSFET RPP ──┬──► VM ──► DRV8874 (L) ──► Motor L ─┐
                                      │          DRV8874 (R) ──► Motor R ─┤ encoders A/B
                                      ├──► Divider ──► ADC (VBAT)         │
                                      └──► Buck 3.3 V ──► ESP32-S3 ◄──────┘ (PCNT)
                                                          │  ├─ IPROPI ×2 (ADC), nFAULT, nSLEEP
                                                          │  ├─ I2C (IMU), UART
                                                          │  └─ CAN transceiver (TWAI)
                                                          └─ USB-C (native USB)
```

## Repository layout

```
docs/design-notes.md   Design decisions and calculations (motor, driver, encoder)
hardware/schematic/    Schematic sheets (PDF + Altium sources)
firmware/              ESP32-S3 firmware: PWM, encoder, PID, micro-ROS (coming)
```

## Roadmap

- [x] Requirements and architecture
- [x] Motor selection (JGB37-520 12 V) and driver sizing (DRV8874)
- [x] Motor driver + encoder block design notes
- [ ] Power block (RPP, fuse, buck, battery sensing)
- [ ] ESP32-S3 pin assignment
- [ ] CAN and connectors
- [x] Motor driver schematic sheet (2 × DRV8874, connectors)
- [ ] Rev A schematic (remaining hierarchical sheets) and layout
- [ ] Firmware on DevKit: PWM, encoder counting, speed PID
- [ ] Rev A fabrication, bring-up and test report
- [ ] micro-ROS integration (`/cmd_vel`, `/odom`) on a diff-drive robot

## Design notes

See [docs/design-notes.md](docs/design-notes.md).

## License

See [LICENSE](LICENSE).
