\# Controller – BMS Control System



\## Overview



This directory contains the control logic of the 4S1P Battery Management System (BMS).



The controller monitors individual cell voltages and generates control signals for passive cell balancing, charging control, and voltage protection.



The control logic is implemented using MATLAB Stateflow and integrated with the Simscape battery model.



\## Main Responsibilities



\- Monitoring the voltage of all four battery cells.

\- Comparing individual cell voltages.

\- Evaluating cell balancing conditions.

\- Generating individual balancing switch control signals.

\- Detecting overvoltage conditions.

\- Detecting undervoltage conditions.

\- Managing charging enable and protection signals.



\## Control Logic



\### 1. Passive Cell Balancing



The controller evaluates the voltage difference between the battery cells.



When the voltage difference exceeds the defined balancing threshold of 0.02 V, the balancing logic determines which cell balancing switches should be activated.



The balancing process is implemented using 20 Ω resistors in the Battery Plant model.



\### 2. Overvoltage Protection



The overvoltage protection threshold is set to 4.2 V.



If any cell voltage reaches or exceeds this threshold, the controller activates the protection condition and disables the charging command.



\### 3. Undervoltage Protection



The undervoltage protection threshold is set to 2.5 V.



If any cell voltage reaches or falls below this threshold, the protection condition is activated.



\### 4. Charging Control



The controller manages the charging enable signal according to the charging request, battery state, and protection conditions.



Charging is disabled when a protection condition is detected or the battery reaches the defined full-charge condition.



\## Technologies Used



\- MATLAB

\- Simulink

\- Stateflow

\- Simscape Electrical



\## Model File



\*\*Stateflow Controller:\*\* `Controller/Stateflow/bms\_controller.slx`



The controller is integrated into the main system model:



`Integration/main\_bms.slx`



\## Verification



The controller logic has been evaluated through simulation scenarios, including:



\- Normal charging operation.

\- Overvoltage protection.

\- Undervoltage protection.

\- Passive balancing activation.

\- Individual balancing switch operation.

\- Charging stop and restart behavior.



Both standalone controller tests and integrated simulation tests were performed.



\## Notes



The controller is part of a simulation-based BMS prototype. Its behavior has been evaluated in MATLAB/Simulink and has not been validated on physical battery hardware.
