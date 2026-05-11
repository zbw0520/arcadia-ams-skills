# Arcadia Map

This map compresses the Arcadia-1 repos into routing rules.

## Core Skills To Use

| Repo | Use it for | Install target |
|---|---|---|
| `analog-agents` | Multi-agent analog workflow: librarian, architect, designer, verifier | route concept, not a standalone skill |
| `tsmc28n-analog-design` | TSMC28n gm/ID sizing, low-Vov headroom, OTA / comparator / bandgap / PVT | `tsmc28n-analog-design` |
| `sar-adc-skills` | SAR ADC architecture, CDAC, comparator, bootstrap, LDO, Verilog-A SAR models | `sar-adc-skill` |
| `gmoverid-skill` | PTM/ngspice transistor characterization and gm/ID lookup tables | `ngspice`, `gmoverid`, `transistor-models` |
| `analog-circuit-skills` | Comparator, bootstrap switch, LDO block design | `comparator`, `bootstrap_switch`, `ldo` |
| `veriloga-skills` | Verilog-A authoring and local verification paths | `veriloga`, `evas-sim`, `openvaf` |
| `EVAS` | Fast event-driven behavioral verification for voltage-domain Verilog-A | `evas-sim` |
| `virtuoso-bridge-lite` | Remote Virtuoso, Maestro, schematic, layout, and Spectre orchestration | bridge repo + its `virtuoso` / `spectre` / `optimizer` skills |
| `ADCToolbox` | ADC spectra, ENOB/SNDR/SFDR, calibration, error-domain analysis | `adctoolbox` |

## Good Default Stack

1. `arcadia-ams-workflow`
2. one architecture skill (`sar-adc-skill` or `tsmc28n-analog-design`)
3. one implementation skill (`veriloga`, `comparator`, `bootstrap_switch`, `ldo`)
4. one simulation skill (`evas-sim`, `openvaf`, `spectre`, `virtuoso`)
5. one analysis skill (`adctoolbox`)

## When To Reach For The Knowledge Base

- `Analog-Circuit-Knowledge-Base`: topology equations and derivations.
- `awesome-ams-skills`: broad index of reusable AMS skill patterns.
- `Verilog-A-Sculptor`: if you need another behavioral-modeling reference.

Keep this map short. The heavy details belong in the downstream skills, not here.
