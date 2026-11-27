\# 4S1P BMS – System Architecture



\## 1. General Architecture



The system consists of a four-cell lithium-ion battery pack connected in series and a Battery Management System (BMS) controller responsible for monitoring and controlling battery operation.



The project is developed using:



\- MATLAB R2026b Update 1

\- Simulink

\- Simscape

\- Simscape Electrical

\- Stateflow



The architecture combines a battery plant, measurement components, passive balancing branches, and a Stateflow-based control unit.



\## 2. Main System Components



\### 2.1 Battery Pack



\- Four Table-Based Battery blocks are connected in series.

\- Each cell has a nominal capacity of 2 Ah.

\- Individual cell voltages are measured separately.

\- Cell SOC values are monitored by the integrated model.



\### 2.2 Passive Balancing Circuit



Each cell has a dedicated passive balancing branch consisting of a controlled switch and a 20 Ω resistor.



The controller evaluates the cell voltages and activates the balancing switch associated with the highest-voltage cell when the configured voltage-difference threshold is exceeded.



\*\*Balancing threshold:\*\* 0.02 V.



\### 2.3 BMS Controller



The control logic is implemented using Stateflow.



The controller receives:



\- Four cell voltage measurements

\- Battery current

\- Four cell SOC measurements

\- Charge request

\- Fault reset



It generates:



\- Four balancing switch commands

\- Charge enable command

\- Fault status signal



\### 2.4 Protection System



The system monitors individual cell voltage limits.



| Protection | Threshold |

|---|---:|

| Overvoltage | 4.2 V |

| Undervoltage | 2.5 V |



When either protection condition is detected, the controller activates the Fault output and disables charging.



\## 3. Signal Flow



The main signal flow is as follows:



1\. The battery plant produces cell voltage, current, and SOC measurements.

2\. Measurement components transfer the physical signals into Simulink-compatible signals where required.

3\. The measurements are supplied to the Stateflow controller.

4\. The controller evaluates voltage differences, SOC values, charging requests, and protection conditions.

5\. Balancing commands are transferred to the corresponding switching branches.

6\. The Charge\_Enable output controls the charging path.

7\. The Fault output indicates whether a protection condition is active.



\## 4. Model Integration



The integrated system is organized around the following main model files:



\- `Plant/Simscape/battery\_plant.slx`: Battery plant model.

\- `Controller/`: BMS control logic and related documentation.

\- `Integration/main\_bms.slx`: Main integrated Simulink model.



The integration model connects the battery plant and controller so that monitoring, balancing, charging control, and protection logic can operate together.



\## 5. Model Scope and Limitations



This architecture represents a simulation-based BMS prototype.



The model has been functionally tested in MATLAB/Simulink under selected operating and fault scenarios.



However:



\- Physical battery hardware validation has not been performed.

\- Real-world thermal behavior and hardware protection performance have not been experimentally verified.

\- The simulation results should not be interpreted as certification for an actual battery management product.
