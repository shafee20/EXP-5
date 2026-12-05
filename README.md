# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:MOHAMEED SHAFEE T** | | **Reg. No.:260162971** | |
|---|---|---|---|
| **Date:03/12/2008** | | **Batch / Section:26ODJ102** | |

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


<img width="1418" height="600" alt="WhatsApp Image 2026-12-03 at 11 19 05 PM" src="https://github.com/user-attachments/assets/450c4e63-eba9-4308-857b-9ab8bca28b21" />



**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation
<img width="1284" height="516" alt="WhatsApp Image 2026-12-03 at 11 19 45 PM" src="https://github.com/user-attachments/assets/ce3ca60e-94c3-42d1-b384-474fab6d0d0d" />




**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation


<img width="850" height="411" alt="Screenshot 2026-11-25 115739" src="https://github.com/user-attachments/assets/fb7da048-9972-4e52-9f40-0af5ad2f4c52" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation



<img width="945" height="428" alt="Screenshot 2026-11-25 122244" src="https://github.com/user-attachments/assets/31882136-6bca-4491-9f92-78090f9ce83b" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = __1ok______ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12v |6.29v |
| 2 | 13v|6.29v |
| 3 |14v |6.30v |
| 4 |15v |6.30v |
| 5 |16v |6.30v |
| 6 |17v |6.31v |


### B. Load regulation (Vin = _12_______ V, constant

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 Ω |6.25v |
| 2 |200 Ω |6.26v |
| 3 |300 Ω |6.27v |
| 4 |400 Ω |6.28v |
| 5 |500 Ω |6.28v |
| 6 |600 Ω |6.28v |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1398" height="612" alt="WhatsApp Image 2026-12-03 at 11 20 24 PM" src="https://github.com/user-attachments/assets/91ebc8dc-4c50-4630-92b3-94e2da2215aa" />
<img width="924" height="1338" alt="WhatsApp Image 2026-12-05 at 10 39 45 PM" src="https://github.com/user-attachments/assets/ce53e4c2-4c71-4e88-b83d-9e0e825802d7" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
<img width="1510" height="752" alt="WhatsApp Image 2026-12-03 at 11 21 05 PM" src="https://github.com/user-attachments/assets/2a6cdbec-1fd0-44ec-9e9b-0291347f71b8" />
<img width="1167" height="1600" alt="WhatsApp Image 2026-12-05 at 10 39 44 PM" src="https://github.com/user-attachments/assets/00b6de00-c9f0-4b17-a0b6-457879ef0c99" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
