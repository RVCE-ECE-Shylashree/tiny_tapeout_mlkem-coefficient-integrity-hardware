# ML-KEM — Coefficient Integrity Verification Hardware

**Tiny Tapeout submission, SkyWater 130nm, TTSKY26c shuttle**

- [Read the full project documentation](docs/)
- [Architecture and design details](docs/)

## What is this?

This project implements a compact hardware integrity-verification engine for **ML-KEM (Kyber)**. It processes the packed ciphertext stream, reconstructs the encoded coefficients, and compares them against regenerated/reference coefficients to detect coefficient-level tampering or corruption.

Three ML-KEM parameter sets are supported: **ML-KEM-512, ML-KEM-768, and ML-KEM-1024**, with configurable coefficient widths and ciphertext boundaries handled by the same hardware architecture.

The verification flow was implemented in RTL, verified using Cocotb at both RTL and gate level, and physically implemented through the SkyWater 130nm RTL-to-GDS flow. The final implementation completed DRC, LVS, antenna, timing, and GDS generation checks.

## Design summary

- **Top module:** `tt_um_mlkem_integrity`
- **Technology:** SkyWater 130nm `sky130_fd_sc_hd`
- **Clock:** 50 MHz (20ns period)
- **ML-KEM-512:** `du=10`, `dv=4`, 768 coefficients
- **ML-KEM-768:** `du=10`, `dv=4`, 1024 coefficients
- **ML-KEM-1024:** `du=11`, `dv=5`, 1280 coefficients
- **Verification:** Cocotb RTL and gate-level regression
- **Physical verification:** DRC, LVS, Antenna, Setup and Hold checks
- **Implementation:** Complete RTL-to-GDS flow using LibreLane/OpenROAD
- **Final GDS:** Successfully generated

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital and analog designs manufactured on a real chip.

To learn more, visit https://tinytapeout.com/.

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Build your design locally](https://tinytapeout.com/guides/local/)
