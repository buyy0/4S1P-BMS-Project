# Tests – BMS Test Scenarios

## Overview

This directory contains test scenarios and verification records for the 4S1P Battery Management System (BMS).

The tests evaluate the functional behavior of the Stateflow controller and its integration with the battery plant.

## Test Scenarios

### 1. Normal Operation Test

The system is operated under normal cell voltage conditions.

**Expected results:**
- No fault signal is activated.
- Charging remains enabled when requested and permitted.
- Balancing is not activated unless the voltage-difference condition is met.

### 2. Overvoltage Protection Test

The overvoltage protection logic is tested by applying a cell voltage above the configured 4.2 V threshold.

**Test condition:** Cell voltage set to 4.25 V.

**Expected result:** The fault signal is activated and charging is disabled.

### 3. Undervoltage Protection Test

The undervoltage protection logic is tested by applying a cell voltage below the configured 2.5 V threshold.

**Test condition:** Cell voltage set to 2.4 V.

**Expected result:** The fault signal is activated and charging is disabled.

### 4. Passive Cell Balancing Test

The controller evaluates the voltage difference between the four cells.

**Configured balancing threshold:** 0.02 V.

**Expected result:** The balancing switch corresponding to the selected cell is activated.

In the integrated balancing test, the observed maximum switch outputs were:

- Switch1: 1
- Switch2: 1
- Switch3: 1
- Switch4: 0

### 5. Charging Control Test

The charging control logic is evaluated under different SOC and operating conditions.

The controller disables charging when a protection condition is detected. Charging behavior is also checked during the restart cycle.

### 6. Integrated Model Test

The battery plant and BMS controller are tested together in the main Simulink model.

The test checks:
- Measurement signal transfer
- Controller operation
- Balancing switch outputs
- Fault signal behavior
- Charging enable control

## Additional Simulation Results

A 300-second balancing simulation was performed.

The maximum cell voltage difference decreased approximately from 0.151 V to 0.137 V during the simulation.

## Verification Notes

- The overvoltage and undervoltage tests were performed using modified test conditions.
- The normal operating test did not activate the fault signal.
- Balancing switch outputs were observed during the integrated balancing test.
- These results demonstrate simulation-level functional behavior, not physical battery hardware validation.

## Results Directory

Simulation data, plots, and recorded test outputs are stored in:

`Results/Simulation_Results/`

Refer to that directory for the available simulation result files.