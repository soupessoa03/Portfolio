---
layout: project
title: "Spacecraft Thermal Management"
project_number: 5
folder: 05_Spacecraft_Thermal_Management
permalink: /05_Spacecraft_Thermal_Management/
summary: "Thermal analysis of a small spacecraft in orbit."
# Change false to true when a milestone is finished
tasks:
  - name: "Objectives and methodology defined"
    done: false
  - name: "Theoretical background written"
    done: false
  - name: "Code or model implemented"
    done: false
  - name: "Results and plots produced"
    done: false
  - name: "Compared with reference data"
    done: false
  - name: "Conclusions and limitations written"
    done: false
---

## Objectives

- Predict hot-case and cold-case temperatures.
- Size radiator area and heater power.

## Methodology (planned)

1. Define orbit, geometry and surface properties.
2. Build a lumped-node model.
3. Verify against analytical steady-state cases.

## Theoretical background

Energy balance for a single node:

$$m c_p \frac{dT}{dt} = Q_{solar} + Q_{albedo} + Q_{IR} + Q_{internal} - \varepsilon \sigma A T^4$$

## Code, models and simulation files

Stored in the `code` folder of this project. *Describe how to run them.*

## Results

*No results yet.*

<!-- To show a plot: upload it to the results folder, then remove these comment marks
![Description of the plot](results/my_plot.png)
-->

## Comparison with reference data

**Suggested reference:** Analytical steady-state solutions; Gilmore, *Spacecraft Thermal Control Handbook*.

| Quantity | This work | Reference | Error (%) |
|---|---|---|---|
| – | – | – | – |

## Conclusions

*To be written.*

## Limitations

*To be written.*

## Progress log

| Date | What I did | Next step |
|---|---|---|
| YYYY-MM-DD | – | – |
