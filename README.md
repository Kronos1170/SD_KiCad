# IBM Card Reader

KiCad 10 project for the IBM card reader prototype board (ESP32-S3).


## Rev 2026-11-30 (pre-order changes)

- **Gain stage removed.** CD4066 (IC2) and gain resistors R109–R112 are gone. U22B is now a
  unity-gain buffer from the mux common (COM__) to the ESP32 ADC (COM_); R108 is a 0 Ω jumper.
  U22A still makes Vs/2 for the motor-signal amp. Shift-register bits that drove GA–GD are now spare.
- **Motor-amp outputs fixed.** On the root sheet the Motor sheet's M+/M- pins were wired to VSS
  labels, shorting U23's outputs to ground. They now carry M+/M- to J7 pins 13/14.
- **Schottky clamps added** on M+ and M- to VDD and VSS (D7–D10, BAT85 or similar, in
  LED_D5.0mm footprints; square pad = cathode), placed to the right of J7.
