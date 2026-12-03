# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:Supriya R** | | **Reg. No.:26018334** | |
|---|---|---|---|
| **Date:3.12.26** | | **Batch / Section:2026-2027** | |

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

<img width="1600" height="727" alt="image" src="https://github.com/user-attachments/assets/c2585335-29e7-4176-8e5d-de6da0defb24" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/d1775a95-fe6f-42b7-a6e7-dd2401518cf9" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
INPUT:

<img width="1252" height="717" alt="WhatsApp Image 2026-12-03 at 10 03 25 PM" src="https://github.com/user-attachments/assets/6a9c5e00-4405-4c07-9b07-c8d94803d3ee" />

OUTPUT:

<img width="977" height="613" alt="WhatsApp Image 2026-12-03 at 10 04 16 PM" src="https://github.com/user-attachments/assets/9b28c99c-2c66-4979-abca-cce3b12cda69" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="845" height="583" alt="WhatsApp Image 2026-12-03 at 10 04 50 PM" src="https://github.com/user-attachments/assets/80abb3cb-6fd5-4506-bdcb-fd9e39c89caa" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

<img width="1600" height="842" alt="image" src="https://github.com/user-attachments/assets/cb9dd50c-f796-4ded-a812-95cf91124d83" />


### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)

<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/365727f5-4e23-42cc-b573-3b3bac27abb9" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/06516dd1-34e8-4747-95e2-678c0ebdec8b" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1599" height="794" alt="image" src="https://github.com/user-attachments/assets/4c138d7a-9e19-4bba-844d-dd065288d09c" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
