# Fan Efficiency Test Bench with ZES LMG450 Power Analyzer (LabVIEW)

A LabVIEW interface for a university fan test rig. It reads electrical power from a **ZES ZIMMER LMG450** power analyzer, shows the rig as a live schematic, and plots fan efficiency against volume flow for three flow-control strategies:

- **Throttle valve:** the motor runs at fixed speed and a valve throttles the flow
- **U/f linear:** speed control with a linear voltage/frequency characteristic
- **U/f quadratic:** speed control with a quadratic characteristic

![Front panel](docs/images/front-panel.png)

## Features

- **Tab 1, Initialization:** connect and configure the LMG450 (ranges, coupling, cycle time, averaging, continuous measurement).
- **Tab 2, Schematic and control:** a schematic of the rig with live values at each symbol: electrical power, pressure (Pa) and volume flow. Select the control mode, record a measurement point, and save to file. Efficiency (pneumatic power / electrical power) is plotted against volume flow for all three curves.
- **Tab 3, Results:** recorded points plotted against volume flow for each control mode.
- **Data export:** measurement points saved to file for the lab report.

## Hardware

- ZES ZIMMER LMG450 precision power analyzer (GPIB or RS-232 through VISA)
- Fan rig with frequency inverter, throttle valve, and pressure and flow sensors

## Files

```
Hauptprogramm.vi          main VI (German: "main program")
Devoir/Close.vi           helper
docs/images/              screenshots
```

## Requirements

- LabVIEW 2021 or newer
- NI-VISA
- **ZES LMG Series instrument driver**: not included in this repository. Install it from the [NI Instrument Driver Network](https://www.ni.com/en/support/downloads/instrument-drivers.html) (search "ZES LMG") into `<LabVIEW>\instr.lib`.

## How to run

1. Install the ZES LMG driver.
2. Open `Hauptprogramm.vi` and select the VISA resource of the analyzer on the first tab.
3. Run the VI. Initialize the instrument, choose a control mode, and record points as you change the operating point.

![Block diagram](docs/images/block-diagram.png)

---
Developed by **Saad Khan**, Certified LabVIEW Developer. This is client work shared with permission.
