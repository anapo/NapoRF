# NapoRF

Modular DIY RF expansion platform for the M5Stack Cardputer and Bruce firmware.

## Overview

NapoRF is a hardware-oriented project focused on the design, development, and testing of compact external radio frequency (RF) modules for the M5Stack Cardputer.

The project explores Sub-GHz and 2.4 GHz wireless technologies through modular hardware, practical experimentation, and incremental prototyping.

## Project objectives

- Extend the RF capabilities of the M5Stack Cardputer.
- Design compact, modular, and reproducible hardware.
- Explore wireless communication technologies and protocols.
- Develop practical RF diagnostic capabilities.
- Gain hands-on experience in embedded electronics, SPI communication, power management, and RF design.
- Document hardware designs, assembly procedures, and test results.

## Module lineup

| Module | Transceiver | Frequency range | Target version |
|---|---|---|---|
| NapoRF-SoloCC | CC1101 | Sub-GHz | v1.0 |
| NapoRF-SoloNR | nRF24L01+ | 2.4 GHz | v1.0 |
| NapoRF-Link | CC1101 + nRF24L01+ | Sub-GHz and 2.4 GHz | v1.0 |

### NapoRF-SoloCC

A single-transceiver module based on the CC1101, designed for Sub-GHz RF experimentation.

Two hardware configurations are planned:

- **Variant A — Grove:** SPI interface through a microSD adapter, with a Grove control connection.
- **Variant B — Stealth:** compact configuration without an external Grove connection, subject to compatibility validation.

### NapoRF-SoloNR

A single-transceiver module based on the nRF24L01+, designed for 2.4 GHz wireless experimentation.

The design focuses on stable power delivery, compact wiring, and reliable communication with the host platform.

### NapoRF-Link

A dual-transceiver module combining the CC1101 and nRF24L01+ into a single hardware assembly.

The design will explore shared SPI communication, independent peripheral control, power integrity, and RF coexistence.

## Hardware platform

- M5Stack Cardputer
- ESP32-S3 microcontroller
- CC1101 RF transceiver
- nRF24L01+ RF transceiver
- microSD SPI breakout adapter
- Grove interface
- Custom 3D-printed enclosures

## Firmware

The initial development phase relies on the existing Bruce firmware.

Custom firmware may be introduced in future development phases if justified by specific requirements.

## Design principles

- Simplicity and modularity
- Incremental development
- Low-cost and accessible components
- Electrical and mechanical reliability
- Reproducible assembly
- Measurement-driven validation
- Clear technical documentation

## Development roadmap

- [ ] Validate NapoRF-SoloCC — Variant A
- [ ] Evaluate NapoRF-SoloCC — Variant B
- [ ] Develop and validate NapoRF-SoloNR
- [ ] Develop and validate NapoRF-Link
- [ ] Design dedicated enclosures
- [ ] Evaluate custom PCB designs

## Repository structure

The repository will progressively include:

- Hardware schematics and wiring diagrams
- Bills of materials (BOM)
- Mechanical designs and 3D-printable models
- Assembly instructions
- Firmware configuration
- Test procedures and validation results

Each module will be versioned independently.

## Project status

**Early development — hardware design and feasibility validation.**

The proposed configurations are not yet validated prototypes. Hardware and firmware compatibility are subject to testing.

## References

- [M5Stack](https://m5stack.com/)
- [Bruce firmware](https://github.com/BruceDevices/firmware)
- [Texas Instruments CC1101](https://www.ti.com/product/CC1101)
- [Nordic Semiconductor](https://www.nordicsemi.com/)

## Responsible use

NapoRF is intended for educational purposes, authorized wireless experimentation, and RF diagnostics.

Users are responsible for complying with applicable radio regulations and operating only on equipment and systems they own or are authorized to test.

## License

The original NapoRF hardware designs are licensed under the **CERN Open Hardware Licence Version 2 — Weakly Reciprocal (CERN-OHL-W-2.0)**. See [LICENSE](LICENSE) for the full terms and [NOTICE](NOTICE) for attribution and source location requirements.

General project documentation, including this README, is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [LICENSE-docs](LICENSE-docs) and [NOTICE](NOTICE) for the full terms and attribution information. Hardware design materials, including design documentation distributed as part of the hardware source, remain covered by CERN-OHL-W-2.0.

Third-party materials, including Bruce firmware, retain their respective licences. Any future original software will carry a separately specified licence.
