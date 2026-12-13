<img width="760" height="2093" alt="image" src="https://github.com/user-attachments/assets/54c6cb3e-a9b7-4238-8baf-29f1fcbe7784" />

## ESB branch (`esb`)

The `esb` branch replaces the default BLE split with
[zmk-feature-split-esb](https://github.com/badjeff/zmk-feature-split-esb),
using the **USB-only Dongle with ONLY ESB** topology:

- `meow_dongle` is the split central and connects to the host over USB only.
  BLE is disabled on the dongle.
- `meow_left` and `meow_right` are ESB peripherals (IDs 1 and 2). They talk to
  the dongle over ESB only, with BLE disabled.
- The ESB address is defined once in `boards/shields/meow/meow.dtsi` and shared
  by all three builds. Change it if another ESB keyboard is used nearby.
- `config/west.yml` pins the module's `zmk-0.3` branch and NCS 2.6.4 to match
  this config's ZMK v0.3.

The `main` branch keeps the original BLE split setup.

