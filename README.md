## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |DHIKSHITHA D R| **Reg. No.:** | 26018840 |
|---|---|---|---|
| **Date:** |15.12.2026 | **Batch / Section:** |260DJ121 |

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

*[ Insert the KVL circuit diagram here ]*
<img width="966" height="731" alt="Screenshot 2026-12-15 185339" src="https://github.com/user-attachments/assets/ba197f8a-1364-48ec-bb8a-0dabdb66e97b" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

*[ Insert the KCL circuit diagram here ]*
<img width="877" height="728" alt="Screenshot 2026-12-15 185413" src="https://github.com/user-attachments/assets/5503adcf-f7c8-48ee-8803-9499836b3116" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

*[ Paste the Proteus KVL simulation screenshot here ]*
<img width="1257" height="703" alt="Screenshot 2026-12-15 174453" src="https://github.com/user-attachments/assets/67390bff-deee-4623-af3b-526a460413b6" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

*[ Paste the Proteus KCL simulation screenshot here ]*
<img width="1035" height="636" alt="Screenshot 2026-12-15 185547" src="https://github.com/user-attachments/assets/8d7a099d-5f47-4c42-af96-99f70bc2e4ed" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

*[ Paste the KVL calculation screenshot here ]*
<img width="1032" height="652" alt="Screenshot 2026-12-15 185626" src="https://github.com/user-attachments/assets/07a7313f-76ca-4091-bf82-36ff5273fee3" />
<img width="816" height="667" alt="Screenshot 2026-12-15 185659" src="https://github.com/user-attachments/assets/f97dedf2-9389-44b7-9c26-8eba26428478" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

*[ Paste the KCL calculation screenshot here ]*
<img width="1033" height="462" alt="Screenshot 2026-12-15 185720" src="https://github.com/user-attachments/assets/c45367ca-1b77-4059-81a7-2243acb14fbf" />
<img width="693" height="865" alt="Screenshot 2026-12-15 185803" src="https://github.com/user-attachments/assets/04fd6497-ebad-48f0-9058-86bccf3457e3" />
**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
