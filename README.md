# High-Reliability Microcontroller-Free Touch Control System

**ECE 2200: Electronic Circuits Design Laboratory | Open-Ended Project**
Department of Electronics and Communication Engineering
Khulna University of Engineering & Technology (KUET)

A resistive touch ON/OFF switch built only from analog and CMOS logic ICs. No microcontroller, no firmware, no moving parts. Touching a pad pair with a finger sets or resets a latch, and the latch drives a MOSFET that switches the load.

---

## Team (Group 10)

| Name | Roll |
|------|------|
| Debroop Ghosh Dostider | 2309034 |
| Tamim Hossain | 2309037 |
| Amir Mahmud Sami | 2309052 |

**Supervised by:** Asst. Prof. Shafrin Sultana and Asst. Prof. Nawaz Talukder Sanglap

---

## Overview

Mechanical switches wear out through contact wear, arcing, dust and fatigue. Microcontroller-based touch switches add firmware, boot delay and software faults. This project replaces both with a pure hardware design:

- Finger resistance bridges a touch-pad pair
- Two LM358N comparators detect the touch
- A CD4013 flip-flop latches the ON/OFF state
- An IRF510 MOSFET drives the output (a red LED in this prototype)

## Block Diagram

```mermaid
flowchart LR
    A[Touch pads<br/>SET + RESET] --> B[LM358N<br/>dual comparator]
    B --> C[CD4013<br/>SET/RESET latch]
    C --> D[IRF510<br/>MOSFET driver]
    D --> E[Red LED load]
```

## How It Works

Three 10 kΩ resistors form a divider that gives two references: 1/3 VCC (3.33 V) and 2/3 VCC (6.67 V). Each touch-pad pair is biased with a 1 MΩ resistor.

| Touch input | Node voltage | Comparator output | Latch Q | LED |
|-------------|--------------|-------------------|---------|-----|
| SET pads bridged | Pin 2 < 3.33 V | U1:A HIGH | HIGH | ON |
| RESET pads bridged | Pin 5 > 6.67 V | U1:B HIGH | LOW | OFF |
| No touch | Rest state | Both LOW | Holds | Holds |

## Key Results (Proteus simulation)

| Parameter | Value |
|-----------|-------|
| SET / RESET thresholds | 3.33 V / 6.67 V (1/3 and 2/3 VCC) |
| Skin-resistance trip point | 500 kΩ (both channels) |
| LED current | about 8 mA |
| Power, LED ON | about 80 mW |
| Power, LED OFF | about 10 mW |
| Behaviour | SET turns LED ON, RESET turns it OFF, state is held after release |

## Components and Budget

| Component | Qty | Total (Tk) |
|-----------|-----|-----------|
| LM358N dual op-amp | 1 | 20 |
| CD4013B dual D flip-flop | 1 | 20 |
| IRF510 power MOSFET | 1 | 50 |
| Resistors (10 kΩ x3, 1 MΩ x2, 100 kΩ x1, 1 kΩ x2) | 8 | 16 |
| 0.01 µF capacitor | 1 | 5 |
| Red LED | 1 | 3 |
| 9 V battery + clip | 1 | 80 |
| IC sockets (8-pin, 14-pin) | 2 | 20 |
| Breadboard | 1 | 120 |
| Jumper wires | 1 set | 40 |
| Touch electrodes | 1 set | 30 |
| **Total** | | **about Tk 404** |

**Software:** Proteus (circuit design and simulation)

## Repository Contents

| File | Description |
|------|-------------|
| [Open-Ended2Project-report.pdf](Open-Ended2Project-report.pdf) | Full project report |
| [Touch_Control_Poster (1).pdf](Touch_Control_Poster%20%281%29.pdf) | Project poster (24 x 36 in) |
| [RESISTIVE TOUCH SENSOR pdsprj.PDF](RESISTIVE%20TOUCH%20SENSOR%20pdsprj.PDF) | Circuit schematic (PDF) |
| `RESISTIVE TOUCH SENSOR pdsprj.pdsprj` | Proteus project file |

## How to Run the Simulation

1. Download the `.pdsprj` file from this repository.
2. Open it in Proteus.
3. Run the simulation. The push buttons model the touch-pad pairs: press the SET button and the LED turns ON, press the RESET button and it turns OFF.

## Future Improvements

- Power-on reset so the circuit always starts OFF
- Hysteresis resistor for cleaner switching
- 10 to 100 nF on the touch nodes for noise immunity
- Flyback diode for relay or motor loads
- Tune sensitivity with R1 and R2

## Reference

[1] Noorain P. and Sanjeev Kumar R. A., "Capacitive Touch Controlled Switch," *Research and Applications: Emerging Technologies*, vol. 8, no. 2, pp. 1-7, 2026. doi:10.5281/zenodo.18346469
