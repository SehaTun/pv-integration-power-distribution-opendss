# Impact of Photovoltaic Generator Capacity on Power Delivery System Performance

A 24-hour **OpenDSS** power distribution study evaluating **3,000 kW**, **6,000 kW**, and **8,000 kW** photovoltaic (PV) integration under daily load and solar irradiance profiles.

## Simulation Summary

| PV Capacity | Peak Voltage | Peak Current | Line Losses | Transformer Losses | Loss % |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **3,000 kW** | 2,250 V | 400 A | 161.1 kW | 29.4 kvar | **4.67%** |
| **6,000 kW** | 2,300 V | 800 A | 100.6 kW | 18.4 kvar | **2.91%** |
| **8,000 kW** | 2,350 V | 1,100 A | 72.9 kW | 13.3 kvar | **2.11%** |

## Key Findings
- Distribution losses drop from **4.67% to 2.11%** as PV capacity scales to 8 MW.
- High PV penetration introduces a secondary midday voltage peak (`2350 V`) and reverse power flow, underscoring the need for voltage regulation and reactive power control.

## Repository Contents
- `PV_Integration_Power_Distribution_OpenDSS.pdf` — Technical analysis report

## Author
- **Mustafa Seha Tün** — Electrical & Electronics Engineering, Abdullah Gül University
