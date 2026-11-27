# Integration – BMS Main Model

## Overview

This directory contains the main integrated Simulink model of the 4S1P Battery Management System (BMS). It brings together the battery plant, Stateflow-based BMS controller, measurement signals, passive balancing circuit, and protection logic.

## Files and Directories

- `main_bms.slx`: Main integrated BMS model.
- `Interfaces/`: Directory reserved for interface-related documentation and subsystem connection information.

## System Architecture

The integrated model consists of the following main components:

### 1. Battery Plant

The battery plant represents the four series-connected lithium-ion cells. It provides cell voltage, current, and State of Charge (SOC) measurements to the BMS controller.

### 2. BMS Controller

The Stateflow-based controller evaluates battery measurements and user commands.

**Controller inputs:**
- Cell voltages (V1–V4)
- Battery current
- Cell SOC values (SOC1–SOC4)
- Charge request
- Fault reset

**Controller outputs:**
- Balancing switch commands (Switch1–Switch4)
- Charge enable command
- Fault signal

### 3. Passive Balancing

The controller compares cell voltages and activates the appropriate balancing switches when the voltage difference exceeds the configured balancing threshold.

The balancing circuit uses 20 Ω resistors.

### 4. Protection Logic

The controller monitors cell voltage limits:

- Overvoltage threshold: 4.2 V
- Undervoltage threshold: 2.5 V

When a protection condition is detected, the fault signal is activated and charging is disabled.

## System Operation

1. The battery plant generates cell voltage, current, and SOC signals.
2. Measurement signals are transferred to the Stateflow controller.
3. The controller evaluates cell conditions and charging requests.
4. Passive balancing is activated when the configured voltage-difference condition is met.
5. Overvoltage and undervoltage conditions are monitored continuously.
6. When a fault occurs, charging is disabled through the charge enable signal.
7. Controller outputs are transferred to the corresponding balancing and protection elements.

## Simulation and Verification

The integrated model is simulated in MATLAB/Simulink.

The following scenarios have been tested:

- Normal operating condition
- Overvoltage protection
- Undervoltage protection
- Passive cell balancing
- Individual balancing switch operation

Simulation signals can be monitored using Scope and Display blocks. Additional simulation outputs and plots are available in the `Results/Simulation_Results/` directory.

## Notes