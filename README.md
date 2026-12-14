# Pineapple EEG

**Status: Under development**

Pineapple EEG is an experimental, three-channel EEG research prototype built around an ESP32. This repository currently contains the editable hardware design files. Firmware and the bill of materials (BOM) will be added in a later update.

## Project status

This project is a work in progress. The circuit, PCB, firmware, and measurements may change as development and testing continue. No performance, accuracy, or safety validation is claimed.

## Current hardware design

The current schematic includes the following main parts and features:

- ESP32-WROOM-32 development module
- Three INA118 instrumentation-amplifier stages
- ADS1115 analog-to-digital converter
- OPA333 reference/buffer stage
- 3.3 V regulator stage
- Battery-voltage monitoring input
- Power/status LED indicators
- Three signal-channel inputs and a shared reference input

The ADS1115 is used because it is the ADC currently available for this prototype. It is a multiplexed ADC, so its channels are not sampled simultaneously. Its total conversion-rate limit must be considered when interpreting multi-channel data.

## Repository contents

```text
Pineapple-EEG/
├── README.md
├── LICENSE
└── Hardware/
    ├── SCH_Pineapple-eeg_2026-12-14.json
    └── PCB_PCB_Pineapple-eeg_2026-12-14.json
```

The PDF schematic export has not yet been added. The JSON files are the editable EasyEDA source exports.

## Planned additions

- PDF schematic export
- ESP32 firmware and setup instructions
- Bill of materials (BOM)
- PCB fabrication and assembly notes
- Test results and development notes

## Safety notice

**Research prototype only. Not a medical device. Not validated for connection to a person.** Do not connect this prototype to human electrodes or use it for diagnosis, treatment, or medical decisions. The design has not undergone the electrical-safety, isolation, risk-management, or regulatory evaluation required for human-connected equipment.

## License

The hardware design files in this repository are released under the [CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)](LICENSE). Firmware is not included yet; its licensing will be stated when it is added. The license does not imply that the design is safe or medically suitable.
