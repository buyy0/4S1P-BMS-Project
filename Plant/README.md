# Plant – Battery Model

## Overview

This directory contains the battery plant model and simulation parameters for the 4S1P lithium-ion Battery Management System (BMS).

The battery plant represents four series-connected battery cells and their associated electrical behavior. It is designed to work with the BMS control system in the Simulink integration model.

## Directory Structure

```text
Plant/
├── Parameters/
│   └── init_params.m
├── Simscape/
│   ├── battery_plant.slx
│   └── battery_plant_backup.slx
└── README.md
```

## Model Files

### Battery Plant

**File:** `Simscape/battery_plant.slx`

The Simscape model represents the battery plant used in the BMS project.

Its main functions include:

- Representing four series-connected battery cells.
- Providing individual cell voltage measurements.
- Monitoring individual cell State of Charge (SOC) values.
- Supporting passive cell balancing.
- Interfacing with the charging control signals.

### Backup Model

**File:** `Simscape/battery_plant_backup.slx`

This file is a backup copy maintained for model recovery and comparison purposes.

### Simulation Parameters

**File:** `Parameters/init_params.m`

This MATLAB script contains parameter definitions used in the battery simulation environment.

## Battery Parameters

| Parameter | Value |
|---|---:|
| Number of cells | 4 |
| Configuration | 4S1P |
| Cell capacity | 2 Ah |
| Passive balancing resistance | 20 Ω |
| Overvoltage threshold | 4.2 V |
| Undervoltage threshold | 2.5 V |
| Balancing voltage difference | 0.02 V |

## System Integration

The battery plant is used together with the BMS controller in the main integration model:

`Integration/main_bms.slx`

The integrated system enables simulation of battery behavior, cell voltage monitoring, SOC tracking, passive balancing, and protection logic.

## Notes

This battery model is part of a simulation-based BMS prototype developed using MATLAB Simulink and Simscape.

The model has been evaluated through simulation scenarios. Its behavior has not been validated using physical battery hardware.