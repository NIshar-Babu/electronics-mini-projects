# Safety Notice

## Scope
This repository documents observational bench prototypes, including mains-connected, high-voltage step-up, and lithium-ion battery experiments.

## Key Hazards
- **Non-Isolated Capacitive Dropper (220VAC Mains):** A transformerless capacitive-dropper power supply is **not isolated from AC mains**. Every node in the circuit can sit at lethal mains potential (220VAC). Never touch or reproduce this circuit without qualified supervision and proper isolation.
- **High-Voltage Inverters & Arc Boosters:** Step-up transformer circuits (such as BD139/MJE3055T inverters and HV boosters) generate high voltages capable of producing electric arcs and severe shock hazards.
- **Lithium-Ion Cells (18650 / 3.7V–4V):** Exposed cells carry short-circuit, overheating, and fire risks. A basic LM317T linear regulator test does not provide automated CC/CV charge termination; always use a dedicated BMS/charge controller for unattended charging.

## Publication Policy
- No build steps, wiring diagrams, or component values are published for mains, non-isolated capacitive dropper, or high-voltage circuits.
