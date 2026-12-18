# PSOC™ 4 Multi-Sense Training

Learn to build low-power sensing applications with the fifth-generation Multi-Sense Converter with Low-Power (MSCLP) on PSOC™ 4000T and PSOC™ 4100T Plus. Start with capacitive sensing, then focus on inductive or liquid-level sensing, or continue into advanced test libraries.

<p align="center"><img src="assets/image_psoc_sense_applications.png" alt="PSOC™ 4 Multi-Sense applications across appliances, personal care, robotics, smart home, wearables, and gaming" width="640"></p>

## Access the training material

There are two ways to get the training material:

- **Open a single training:** Select any course link on this page to open that training on Infineon GitHub. No cloning is needed.
- **Get everything:** Clone this repository with submodules to download all six courses under `courses/` at once:

  ```sh
  git clone --recurse-submodules https://github.com/kyle-reynolds-IFX/psoc-training-control-c3sx3-multi-sense.git
  ```

  If you already cloned it without submodules, initialize them with:

  ```sh
  git submodule update --init --recursive
  ```

## Get started

New to PSOC™ 4 MSCLP? Start with CAPSENSE™, then choose the sensing path that fits your application:

1. [PSOC™ 4 CAPSENSE™ training](https://github.com/Infineon/mtb-training-psoc-4-msclp-capsense) — Learn the MSCLP fundamentals and practice capacitive sensor performance and low-power tuning.
2. Choose a sensing specialization:
   - [Inductive sensing (ISX)](https://github.com/Infineon/mtb-training-psoc-4-msclp-inductive) — Explore fly-back sensing, sensor design and construction, reliability, and manual and SmartSense™ tuning.
   - [Liquid Level Sensing (LLS)](https://github.com/Infineon/mtb-training-psoc-4-msclp-lls) — Learn liquid-level calibration and foam rejection through hands-on labs.

## Dive deeper

### Peripherals and fundamentals

- [PSOC™ digital peripherals training](https://github.com/Infineon/mtb-training-psoc-digital-peripherals) — Build a foundation in project creation and common peripherals, including GPIO, UART, SCBs, TCPWMs, interrupts, SysTick, and WDT across PSOC™ 4, PSOC™ 6, and PSOC™ Edge.

### Deep dive into MSCLP CAPSENSE™

These advanced trainings build on PSOC™ 4 and CAPSENSE™ experience:

- [CAPSENSE™ deep dive](https://infineon.github.io/mtb-training-psoc-4-msclp-capsense-deep-dive/) - Explore the MSCLP ratio-metric converter on the latest PSOC™ 4 devices.
- [Advanced CAPSENSE™ widgets](https://infineon.github.io/mtb-training-psoc-4-msclp-advanced-widgets) - Practice tuning sliders and touchpads, configuring gestures, and enabling CAPSENSE™ wear detection.

### Testing and safety

These advanced trainings add details for how to enable testing and functional safety for PSOC™ 4 and CAPSENSE™ applications:

- [CAPSENSE™ built-in self-test (BIST)](https://infineon.github.io/mtb-training-psoc-4-msclp-bist/) — Understand CAPSENSE middleware self-tests, when to run them, and how to execute them at startup or periodically during runtime.
- [Safety Test Library](https://infineon.github.io/mtb-training-psoc-4-safety-test/) — Explore functional-safety concepts and practice core peripheral, analog peripheral, and UART loopback tests using the PSOC™ 4 Safety Test Library.

## Training index

Browse the [PSOC™ 4 section of the ModusToolbox™ training catalog](https://github.com/luisreynosoIFX/training-modustoolbox) for these and other PSOC™ 4 trainings.