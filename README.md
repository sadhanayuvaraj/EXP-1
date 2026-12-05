## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** Sadhana.Y | **Reg. No.:** 26018825  |
|---|---|---|---|
| **Date:** 5.12.2026 | **Batch / Section:**26ODJO84  |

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
<img width="1600" height="1306" alt="WhatsApp Image 2026-12-05 at 8 04 55 AM" src="https://github.com/user-attachments/assets/7eb0336c-34b3-46b6-aa9e-46a39be1efb2" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1200" alt="WhatsApp Image 2026-12-05 at 8 08 33 AM" src="https://github.com/user-attachments/assets/6a2d71f6-e995-4d13-8d00-0b6fc5743df4" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1920" height="1080" alt="Screenshot 2026-11-26 152224" src="https://github.com/user-attachments/assets/63f32fd2-dc1b-4921-a9af-ad6e570ece86" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1920" height="1080" alt="Screenshot 2026-11-26 154723" src="https://github.com/user-attachments/assets/8b18a9a8-71da-4f68-a9d7-6b2fca4b3870" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1600" height="680" alt="WhatsApp Image 2026-12-05 at 8 56 19 AM" src="https://github.com/user-attachments/assets/b95e377b-4b70-4795-8b86-a6ae8868fc8f" />


### B. KCL – Current measurements
<img width="1600" height="524" alt="WhatsApp Image 2026-12-05 at 8 59 38 AM" src="https://github.com/user-attachments/assets/54349cc3-4550-4f05-be88-75ec53c15434" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1485" height="1120" alt="WhatsApp Image 2026-12-05 at 8 19 44 AM" src="https://github.com/user-attachments/assets/40ea1152-a21c-48aa-9403-435e5208c1e0" />

<img width="1600" height="565" alt="WhatsApp Image 2026-12-05 at 8 20 26 AM" src="https://github.com/user-attachments/assets/fe0d439e-dd0d-43c6-85d4-777fe2a21767" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1442" height="1376" alt="WhatsApp Image 2026-12-05 at 8 23 48 AM" src="https://github.com/user-attachments/assets/f8fd7029-16eb-4059-afa5-4c879ca4907e" />

<img width="1536" height="1163" alt="WhatsApp Image 2026-12-05 at 8 23 30 AM" src="https://github.com/user-attachments/assets/da7eb8ad-0db2-48f7-ae84-9bdbf4e81e25" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
