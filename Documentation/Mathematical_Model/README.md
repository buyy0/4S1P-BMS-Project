\# 4S1P BMS – Mathematical Model



\## 1. Cell Voltage Monitoring



The measured voltages of the four series-connected cells are defined as:



\- V1: Voltage of cell 1

\- V2: Voltage of cell 2

\- V3: Voltage of cell 3

\- V4: Voltage of cell 4



The maximum and minimum cell voltages are calculated as:



\\\[

V\_{\\max} = \\max(V\_1,V\_2,V\_3,V\_4)

\\]



\\\[

V\_{\\min} = \\min(V\_1,V\_2,V\_3,V\_4)

\\]



The voltage difference between the cells is:



\\\[

\\Delta V = V\_{\\max}-V\_{\\min}

\\]



\## 2. Passive Cell Balancing



When the voltage difference exceeds the configured threshold of 0.02 V, the balancing switch corresponding to the highest-voltage cell is activated.



The balancing condition is:



\\\[

\\Delta V > 0.02\\ V

\\]



The balancing circuit uses a 20 Ω resistor.



The approximate balancing current is calculated using Ohm's Law:



\\\[

I\_{\\text{balance}} = \\frac{V\_{\\text{cell}}}{R\_{\\text{balance}}}

\\]



Where:



\- \\(I\_{\\text{balance}}\\): Balancing current

\- \\(V\_{\\text{cell}}\\): Voltage of the balanced cell

\- \\(R\_{\\text{balance}}\\): Balancing resistance (20 Ω)



This is an idealized calculation. Actual current may differ depending on the switching circuit and component characteristics.



\## 3. Voltage Protection Logic



The configured upper and lower cell voltage limits are:



\- Overvoltage limit: 4.2 V

\- Undervoltage limit: 2.5 V



The protection condition is:



\\\[

V\_{\\max} \\geq 4.2\\ V

\\]



or



\\\[

V\_{\\min} \\leq 2.5\\ V

\\]



If either condition is satisfied, the fault signal is activated.



During a protection condition:

\- Balancing outputs are disabled.

\- Charging is disabled through the charge enable control.

\- The fault output indicates the protection state.



\## 4. Controller Outputs



The BMS controller generates the following outputs:



| Output | Description |

|---|---|

| S1 / Switch1 | Balancing switch for cell 1 |

| S2 / Switch2 | Balancing switch for cell 2 |

| S3 / Switch3 | Balancing switch for cell 3 |

| S4 / Switch4 | Balancing switch for cell 4 |

| Charge\_Enable | Charging enable command |

| Fault | Protection status signal |



The balancing outputs control the corresponding passive balancing branches.



\## 5. Battery Pack Configuration



| Parameter | Value |

|---|---:|

| Cell count | 4 |

| Configuration | 4S1P |

| Cell capacity | 2 Ah |

| Balancing resistance | 20 Ω |

| Balancing voltage difference threshold | 0.02 V |

| Overvoltage limit | 4.2 V |

| Undervoltage limit | 2.5 V |



\## 6. Model Scope and Assumptions



The mathematical expressions describe the main monitoring, balancing, and protection logic used in the simulation.



The balancing current equation is an idealized resistive approximation. Detailed electrochemical cell behavior and real-world component characteristics are represented by the Simscape model rather than these simplified control equations.



The model is a simulation-based BMS prototype and has not been validated through physical battery hardware testing.
