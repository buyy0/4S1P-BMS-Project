# 4S1P Battery Management System (BMS)

## Project Overview

This project focuses on the development of a prototype Battery Management System (BMS) for a 4S1P lithium-ion battery pack consisting of four series-connected cells.

The system is developed using MATLAB, Simulink, Simscape, Simscape Electrical, and Stateflow. Its main objectives are to monitor individual cell voltages and State of Charge (SOC), implement passive cell balancing, and provide overvoltage and undervoltage protection.

This project is intended for simulation and educational purposes.

## Key Features

- Four-cell series-connected battery model.
- Individual cell voltage and SOC monitoring.
- Stateflow-based battery management logic.
- Passive cell balancing using 20 Ω resistors.
- Cell balancing activation based on cell voltage differences.
- Overvoltage protection at 4.2 V.
- Undervoltage protection at 2.5 V.
- Charging control through a charge enable signal.
- Fault status monitoring.
- Simulation-based verification of normal operation, balancing, and protection scenarios.

## Technologies Used

- MATLAB R2026b Update 1
- Simulink
- Simscape
- Simscape Electrical
- Stateflow
- Git
- GitHub

## Project Structure

```text
4S1P_BMS_Projesi/
│
├── Controller/
│   ├── Algorithms/
│   ├── Stateflow/
│   │   └── bms_controller.slx
│   └── README.md
│
├── Documentation/
│   ├── Mathematical_Model/
│   ├── System_Architecture/
│   └── Technical_Report/
│
├── Integration/
│   ├── Interfaces/
│   ├── main_bms.slx
│   └── README.md
│
├── Plant/
│   ├── Parameters/
│   │   └── init_params.m
│   ├── Simscape/
│   │   └── battery_plant.slx
│   └── README.md
│
├── Results/
│   ├── Screenshots/
│   ├── Simulation_Results/
│   └── test_sonuclari.txt
│
├── Tests/
│   ├── Simulation_Results/
│   ├── Test_Scenarios/
│   └── README.md
│
├── .gitignore
└── README.md
```

## System Architecture

The project consists of three main components: Battery Plant, Controller, and Integration.

### 1. Battery Plant

**File:** `Plant/Simscape/battery_plant.slx`

The Battery Plant represents the physical battery pack and its passive balancing circuits in the Simscape environment.

Main components:

- Four series-connected battery cells.
- Individual cell voltage and SOC measurements.
- Passive balancing circuits.
- Controlled switching elements.
- Charging current interface.

### 2. Controller

**File:** `Controller/Stateflow/bms_controller.slx`

The controller implements the battery management logic using Stateflow.

Its responsibilities include:

- Monitoring cell voltage conditions.
- Evaluating cell voltage differences.
- Generating balancing control signals.
- Detecting overvoltage and undervoltage conditions.
- Managing protection and charging control logic.

### 3. Integration

**File:** `Integration/main_bms.slx`

The integration model brings together the Battery Plant and Controller components.

It provides a system-level simulation environment in which battery behavior, cell measurements, balancing signals, and protection conditions can be examined.

## Control and Protection Logic

The implemented protection thresholds are:

| Condition | Threshold | Action |
|---|---:|---|
| Overvoltage | ≥ 4.2 V | Protection activated |
| Undervoltage | ≤ 2.5 V | Protection activated |
| Cell voltage difference | > 0.02 V | Balancing condition evaluated |

When a protection condition is detected, the charging command is disabled.

The balancing logic controls the individual cell balancing switches according to the cell voltage conditions.

## Testing and Simulation Results

The project includes simulation scenarios covering:

1. Normal battery operation.
2. 300-second passive balancing simulation.
3. Cell voltage difference and balancing behavior.
4. Overvoltage protection.
5. Undervoltage protection.
6. Individual balancing switch operation.
7. Charging control and SOC-related behavior.

### Verified Results

- Normal operation was simulated without triggering a fault.
- Overvoltage protection was verified using a 4.25 V test input.
- Undervoltage protection was verified using a 2.4 V test input.
- Balancing operation was verified by monitoring the individual switch outputs.
- The 300-second balancing simulation showed a reduction in the maximum cell voltage difference from approximately 0.151 V to 0.137 V.

The protection tests used temporary test conditions to verify the controller response. The nominal protection thresholds were restored afterward.

Simulation result files are available in:

- `Results/Simulation_Results/`
- `Results/Screenshots/`

## Running the Simulation

1. Open the project folder in MATLAB.
2. Make sure the required project folders are available in the MATLAB path.
3. Open `Integration/main_bms.slx`.
4. Run the Simulink simulation.
5. Monitor cell voltages, SOC values, balancing signals, and protection status through the available Display and Scope blocks.

The project uses Simscape and Simscape Electrical components. Make sure the required MATLAB toolboxes are installed.

## Limitations

This project is a simulation-based BMS prototype.

- It has not been validated on physical battery hardware.
- It does not claim compliance with automotive functional safety standards.
- Simulation results do not guarantee real-world battery performance.
- Additional hardware testing, fault analysis, and validation would be required before practical deployment.

## Project Purpose

This project demonstrates practical experience in:

- Battery management system architecture.
- MATLAB/Simulink-based system modeling.
- Simscape battery modeling.
- Stateflow-based control logic.
- Passive cell balancing.
- Battery protection mechanisms.
- Simulation-based testing and verification.
- Version control and collaborative development using GitHub.