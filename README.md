# 4S1P Battery Management System (BMS)

## Project Overview

This project focuses on the development of a prototype Battery Management System (BMS) for a 4S1P lithium-ion battery pack consisting of four series-connected cells.

The system is developed using MATLAB, Simulink, Simscape, Simscape Electrical, and Stateflow. Its main objectives are to monitor individual cell voltages and State of Charge (SOC), implement passive cell balancing, and provide overvoltage and undervoltage protection.

Battery management is a core safety function in electric vehicles. It helps keep individual cells within safe operating voltage limits and manages differences in their charge levels.

This project is intended for educational and simulation purposes.

## Key Features

- Four-cell series-connected lithium-ion battery model.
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
4S1P-BMS-Project/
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
│   ├── main_bms_integrated.slx
│   └── README.md
│
├── Plant/
│   ├── Parameters/
│   │   └── init_params.m
│   ├── Simscape/
│   │   ├── battery_plant.slx
│   │   └── battery_plant_backup.slx
│   └── README.md
│
├── Results/
│   ├── Screenshots/
│   │   ├── 01_Normal_Calisma.png
│   │   ├── 02_Dengeleme_300s_battery_plant_model.png
│   │   ├── 02_Dengeleme_300s_main.png
│   │   ├── 03_Ust_Gerilim_Koruma.png
│   │   ├── 04_Alt_Gerilim_Koruma.png
│   │   ├── cell_voltages.png
│   │   ├── controller_chart.png
│   │   ├── main_system.png
│   │   └── plant_model.png
│   │
│   ├── Simulation_Results/
│   └── test_results.txt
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

- Monitoring individual cell voltage conditions.
- Evaluating cell voltage differences.
- Generating balancing control signals.
- Detecting overvoltage and undervoltage conditions.
- Managing protection and charging control logic.

### 3. Integration

**Main integrated model:** `Integration/main_bms_integrated.slx`

The integration model brings together the Battery Plant and Controller components.

It provides a system-level simulation environment in which battery behavior, cell measurements, balancing signals, and protection conditions can be examined.

The repository also contains `Integration/main_bms.slx`. The integrated model identified above is the model used in the current simulation workflow.

## Control and Protection Logic

The implemented protection thresholds are:

| Condition | Threshold | Action |
|---|---:|---|
| Overvoltage | ≥ 4.2 V | Charging disabled |
| Undervoltage | ≤ 2.5 V | Charging disabled |
| Cell voltage difference | > 0.02 V | Balancing condition evaluated |

When an overvoltage or undervoltage protection condition is detected, the charging command is disabled.

The balancing logic controls the individual cell balancing switches according to cell voltage conditions.

## Testing and Simulation Results

The project includes simulation scenarios covering:

- Normal battery operation.
- Passive balancing simulation.
- Cell voltage difference and balancing behavior.
- Overvoltage protection.
- Undervoltage protection.
- Individual balancing switch operation.
- Charging control and SOC-related behavior.

### Verified Results

| Test | Input | Expected Result | Status |
|---|---|---|---|
| Normal operation | Initial SOC: 95/90/85/80% | Normal battery operation | Passed |
| Overvoltage protection | Overvoltage test condition | Charging disabled | Passed |
| Undervoltage protection | Undervoltage test condition | Charging disabled | Passed |
| Balancing branch operation | Individual balancing switches | Branch activation | Passed |
| Cell selection | Cell with highest voltage | Appropriate balancing switch activation | Passed |
| Balancing over time | 95/90/85/80% initial SOC | Reduction in cell imbalance | Gradual reduction |

### Passive Balancing Simulation

A 400-second passive balancing simulation was performed using the following initial SOC values:

| Cell | Initial SOC | Final SOC | SOC Change |
|---|---:|---:|---:|
| Cell 1 | 95.0% | 99.4% | +4.4% |
| Cell 2 | 90.0% | 95.6% | +5.6% |
| Cell 3 | 85.0% | 90.6% | +5.6% |
| Cell 4 | 80.0% | 85.6% | +5.6% |

The maximum cell voltage difference during the simulation was:

| Simulation Point | Maximum Voltage Difference |
|---|---:|
| Beginning | 0.1532 V |
| Middle | 0.1429 V |
| End (400 s) | 0.1340 V |

The most charged cell (Cell 1) gained approximately 1.2 percentage points less SOC than the other cells. This is consistent with the expected effect of passive balancing, which dissipates energy from higher-voltage cells through balancing resistors.

The recorded maximum cell voltage difference decreased from 0.1532 V to 0.1340 V. However, the recorded cell voltages did not consistently follow the SOC trend in all tests. Therefore, the voltage-based results are considered preliminary and require further investigation.

The highest recorded cell voltage reached 4.1264 V, remaining below the 4.2 V overvoltage protection threshold.

At this current level, passive balancing is relatively slow, and the cell SOC values do not converge within the simulated duration.

### Simulation Screenshots

**Integrated BMS Model**

![Integrated BMS Model](Results/Screenshots/main_system.png)

**Battery Plant Model**

![Battery Plant Model](Results/Screenshots/plant_model.png)

**Stateflow Controller**

![Stateflow Controller](Results/Screenshots/controller_chart.png)

**Individual Cell Voltages**

![Individual Cell Voltages](Results/Screenshots/cell_voltages.png)

Additional test screenshots are available in `Results/Screenshots/`:

- `01_Normal_Calisma.png`
- `02_Dengeleme_300s_battery_plant_model.png`
- `02_Dengeleme_300s_main.png`
- `03_Ust_Gerilim_Koruma.png`
- `04_Alt_Gerilim_Koruma.png`

Additional simulation result files are available in:

- `Results/Simulation_Results/`
- `Tests/Simulation_Results/`

## Running the Simulation

1. Open the project folder in MATLAB.
2. Make sure the required project folders are available in the MATLAB path.
3. Run `Plant/Parameters/init_params.m` to load the battery parameters into the workspace.
4. Open `Integration/main_bms_integrated.slx`.
5. Run the Simulink simulation.
6. Monitor cell voltages, SOC values, balancing signals, and protection status through the available Display and Scope blocks.

The default initial SOC values are defined in `init_params.m`:

- Cell 1: 0.95
- Cell 2: 0.90
- Cell 3: 0.85
- Cell 4: 0.80

The project uses Simscape and Simscape Electrical components. Make sure the required MATLAB toolboxes are installed.

## Limitations

This project is a simulation-based BMS prototype.

- It has not been validated on physical battery hardware.
- It does not claim compliance with automotive functional safety standards.
- Simulation results do not guarantee real-world battery performance.
- Additional hardware testing, fault analysis, and validation would be required before practical deployment.
- In simulations longer than approximately 460 seconds, the highest cell exceeds 100% SOC and Simulink reports an assertion warning. Therefore, the simulation duration for the reported balancing results was limited to 400 seconds.
- The recorded cell voltage signals show behavior that is not fully consistent with the SOC trend (voltage decreases while SOC increases). This behavior is under investigation.

## Project Contributions

**Yunus Emre:**
- Battery Plant / Simscape model.
- Passive balancing circuit.
- Voltage and current sensing.
- Parameter configuration.

**Halil Mert:**
- Stateflow controller.
- Protection logic.
- Balancing control.

**Shared Contributions:**
- System integration.
- Simulation testing.
- Project documentation.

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