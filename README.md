# Electronics Mini-Projects

[![YouTube Short](https://img.shields.io/badge/YouTube%20Short-Video-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/@TinkerVolt/shorts)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](LICENSE)

## Overview
A grouped collection of five additional bench electronics prototypes from [@TinkerVolt](https://www.youtube.com/@TinkerVolt). Mains and high-voltage experiments include safety warnings and omit build instructions and component values.

- **Safety Guidelines:** [SAFETY.md](SAFETY.md)

---

## 1. 3.7V Li-Ion Battery Charger Prototype (LM317T)
- **Video:** [YouTube Short](https://www.youtube.com/shorts/cusgy0uPJQA)
- **Overview:** A point-to-point LM317T linear regulator prototype on an aluminum heatsink with 1000uF filter capacitors, feedback resistors, a 1N5899 diode, and a red LED indicator, tested with a 18650 cell holder and multimeter.
- **Note:** A basic LM317T circuit does not provide automated CC/CV Li-ion charge termination; always use a dedicated BMS/charge controller for unattended battery charging.

### Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="lm317t-charger_setup.jpg" width="220" alt="Full setup" /> | <img src="lm317t-charger_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="lm317t-charger_output.jpg" width="220" alt="Working output" /> |

---

## 2. Mini Inverter Using Salvaged Charger Transformer & BD139
> **Safety Warning:** Salvaged charger transformers and exposed 18650 lithium-ion cells carry electric shock, short-circuit, and fire risks. No build steps, wiring diagram, or component values are published.
- **Video:** [YouTube Short](https://www.youtube.com/shorts/GG-ImaCnupI)
- **Overview:** A compact DC-to-AC step-up demonstration using a 3.7V 18650 cell, a heatsunk BD139 transistor, and a salvaged mobile charger transformer lighting a 220VAC DOB LED disc.

### Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="bd139-inverter_setup.jpg" width="220" alt="Full setup" /> | <img src="bd139-inverter_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="bd139-inverter_output.jpg" width="220" alt="Working output" /> |

---

## 3. 4V-to-High-Voltage Booster Circuit (MJE3055T)
> **Safety Warning:** This circuit steps a 4V battery up to high voltage capable of producing electric arcs and shock hazards. No build steps, wiring diagram, or component values are published.
- **Video:** [YouTube Short](https://www.youtube.com/shorts/7PRWkG9wKE4)
- **Overview:** A hand-soldered high-voltage spark experiment powered by a 4V 1.5Ah battery using an MJE3055T power transistor on a heatsink, a small step-up transformer, diodes, and high-voltage capacitors.

### Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="hv-booster_setup.jpg" width="220" alt="Full setup" /> | <img src="hv-booster_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="hv-booster_output.jpg" width="220" alt="Working output" /> |

---

## 4. Square-Wave Transistor Inverter (Astable Multivibrator)
> **Safety Warning:** Step-up inverter outputs carry high-voltage AC shock hazards. No build steps, wiring diagram, or component values are published.
- **Video:** [YouTube Short](https://www.youtube.com/shorts/sUYsjgJxK5U)
- **Overview:** A cardboard-mounted DC-to-AC square-wave inverter prototype with dual heatsunk switching devices, an oscillator/driver stage, blue indicator LEDs, and a step-up transformer driving a lamp load during bench testing.

### Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="square-wave-inverter_setup.jpg" width="220" alt="Full setup" /> | <img src="square-wave-inverter_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="square-wave-inverter_output.jpg" width="220" alt="Working output" /> |

---

## 5. 5V Transformerless Power Supply (Capacitive Dropper + Bridge)
> **CRITICAL SAFETY WARNING:** A capacitive-dropper transformerless power supply is **NOT isolated from AC mains**. Every node on the circuit can sit at lethal mains potential (220VAC). Never touch or reproduce this circuit without qualified supervision and proper isolation. No build steps, wiring diagram, or component values are published.
- **Video:** [YouTube Short](https://www.youtube.com/shorts/j34ghYc2m1o)
- **Overview:** Observational bench test of a non-isolated capacitive-dropper and bridge rectifier prototype with an indicator LED and multimeter check.

### Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="transformerless-5v_setup.jpg" width="220" alt="Full setup" /> | <img src="transformerless-5v_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="transformerless-5v_output.jpg" width="220" alt="Working output" /> |
