## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| Nethaji Samaran J |  | 26015547 |  |
|---|---|---|---|
| 5-12-26 | | 260DJ121 | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram
<img width="1228" height="1531" alt="image" src="https://github.com/user-attachments/assets/8d043268-89a0-4f04-a557-3564478c13d4" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1214" height="1463" alt="image" src="https://github.com/user-attachments/assets/a310b79b-11b9-465a-939d-775e24119e8f" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1920" height="1080" alt="Screenshot 2026-10-02 154622" src="https://github.com/user-attachments/assets/58374777-dda1-449d-93da-89f4dc6feab4" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/49f257ea-6069-4720-9d0a-6b822b004547" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1407" height="730" alt="image" src="https://github.com/user-attachments/assets/ea0cccd1-e03f-41a2-9114-f4d81d423f93" />



### B. KCL – Current measurements
<img width="1533" height="1078" alt="WhatsApp Image 2026-12-04 at 11 54 54 PM" src="https://github.com/user-attachments/assets/e55102e3-691f-4176-b8cb-f12ef5c1c93e" />



## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1304" height="1223" alt="image" src="https://github.com/user-attachments/assets/65908820-5c20-4ae3-ba9a-51abca2796b4" />
<img width="1532" height="1332" alt="image" src="https://github.com/user-attachments/assets/bf43dc7d-effc-454e-b7b9-7f1f0de04fea" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1442" height="1372" alt="image" src="https://github.com/user-attachments/assets/94d2577f-d933-4476-aeeb-e9b79d0a4b48" />

<img width="1529" height="1526" alt="WhatsApp Image 2026-12-04 at 11 54 46 PM" src="https://github.com/user-attachments/assets/edce48ec-5cfe-410a-9f51-41d5934a2df2" />




**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
