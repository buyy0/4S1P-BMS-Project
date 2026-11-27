\# Simulation Results



\## Overview



This directory contains simulation data and plots generated during the development and verification of the 4S1P Battery Management System (BMS).



The results are obtained from MATLAB/Simulink simulations of the integrated battery plant and BMS controller.



\## Result Files



\### 10-Second Simulation



\- `BMS\_10s\_All\_Results.mat`: Combined simulation results.

\- `BMS\_10s\_All\_Signals.mat`: Recorded simulation signals.

\- `BMS\_10s\_Test\_Results.mat`: Test output data.

\- `BMS\_10s\_SOC\_Graph.png`: Cell State of Charge (SOC) plot.

\- `BMS\_10s\_V1\_Graph.png`: Cell voltage plot.

\- `BMS\_10s\_Voltage\_Graph.png`: Battery voltage results.



\### 600-Second Simulation



\- `BMS\_600s\_Test\_Results.mat`: Test output data.

\- `BMS\_600s\_SOC\_Graph.png`: Cell SOC plot.

\- `BMS\_600s\_Voltage\_Graph.png`: Cell voltage results.



\## Key Observations



\- Cell voltage and SOC signals were recorded during simulation.

\- The integrated model operated without activating the fault signal under the tested normal conditions.

\- Balancing behavior was observed in dedicated balancing tests.

\- During a 300-second balancing simulation, the maximum cell voltage difference decreased approximately from 0.151 V to 0.137 V.



\## File Formats



\- `.mat`: MATLAB simulation data and recorded signals.

\- `.png`: Plots generated from simulation results.



\## Notes



These files represent simulation outputs and do not constitute physical battery hardware test results.
