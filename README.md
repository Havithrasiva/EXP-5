# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:Havithra S** | | **Reg. No.:26011976** | |
|---|---|---|---|
| **Date:3.12.2026** | | **Batch:2026-2027 / Section:** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="753" height="1600" alt="WhatsApp Image 2026-12-03 at 10 13 38 PM" src="https://github.com/user-attachments/assets/ca8025ab-30c0-452d-add9-6327fb2ceab2" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="830" height="1536" alt="WhatsApp Image 2026-12-03 at 10 15 16 PM" src="https://github.com/user-attachments/assets/28998cff-2e98-4fa1-81de-cf63f866b428" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

input:

<img width="1252" height="717" alt="WhatsApp Image 2026-12-03 at 10 03 28 PM" src="https://github.com/user-attachments/assets/9c31e50f-b5dc-471b-bfdf-2a2cd628d129" />


output:

<img width="977" height="613" alt="WhatsApp Image 2026-12-03 at 10 04 18 PM" src="https://github.com/user-attachments/assets/a972fce7-ecf4-4c56-b0e0-87d8568dee64" />



**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="845" height="583" alt="WhatsApp Image 2026-12-03 at 10 04 53 PM" src="https://github.com/user-attachments/assets/991f9d0b-76a6-45a0-ba9c-ffede1aa50c7" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation

<img width="703" height="1600" alt="WhatsApp Image 2026-12-03 at 10 14 00 PM" src="https://github.com/user-attachments/assets/3e5b8777-d6bf-477f-9903-c5db510fc47a" />


### B. Load regulation 

<img width="717" height="1480" alt="WhatsApp Image 2026-12-03 at 10 15 29 PM" src="https://github.com/user-attachments/assets/6bff08f1-e89f-4860-9176-df00cdd4d3eb" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="691" height="1500" alt="WhatsApp Image 2026-12-03 at 10 14 46 PM" src="https://github.com/user-attachments/assets/7b66078b-750a-4a9c-9088-5f64f9846d5a" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="591" height="1441" alt="WhatsApp Image 2026-12-03 at 10 16 01 PM" src="https://github.com/user-attachments/assets/bcc87bcc-ecb0-484b-b640-5d9303e3232d" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
