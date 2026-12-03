# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:Havithra S** | | **Reg. No.:26011976** | |
|---|---|---|---|
| **Date:3.12.2026** | | **Batch:2026-2027/ Section:** | |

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

<img width="753" height="1600" alt="WhatsApp Image 2026-12-03 at 10 13 38 PM" src="https://github.com/user-attachments/assets/81b4f739-0725-443a-9786-43ba124c9cea" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="830" height="1536" alt="WhatsApp Image 2026-12-03 at 10 15 16 PM" src="https://github.com/user-attachments/assets/a330d863-1d49-49d5-9b6f-f44856520f9f" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
input:

<img width="1252" height="717" alt="WhatsApp Image 2026-12-03 at 10 03 28 PM" src="https://github.com/user-attachments/assets/9b5490b9-51c4-45ee-9709-4aac1d4b2cf4" />

output:

<img width="977" height="613" alt="WhatsApp Image 2026-12-03 at 10 04 18 PM" src="https://github.com/user-attachments/assets/ce64c831-da3a-4aef-8606-17413bc42388" />







**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="845" height="583" alt="WhatsApp Image 2026-12-03 at 10 04 53 PM" src="https://github.com/user-attachments/assets/83ef0fef-a3b0-4c31-a499-a753c7fce278" />




**Figure 4:** Proteus simulation – load regulation

## TABULATION

<img width="703" height="1600" alt="WhatsApp Image 2026-12-03 at 10 14 00 PM" src="https://github.com/user-attachments/assets/3ac0b8bb-902e-4b50-8a68-a3271c10c712" />


### B. Load regulation 

<img width="717" height="1480" alt="WhatsApp Image 2026-12-03 at 10 15 29 PM" src="https://github.com/user-attachments/assets/671ddcf4-6cb0-4244-9832-21ff52c22cf2" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)


<img width="691" height="1500" alt="WhatsApp Image 2026-12-03 at 10 14 46 PM" src="https://github.com/user-attachments/assets/0c965766-5a25-41b3-926e-48edc80adb80" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="591" height="1441" alt="WhatsApp Image 2026-12-03 at 10 16 01 PM" src="https://github.com/user-attachments/assets/85df2dcd-448b-4eb5-890e-5d092e70ed90" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
