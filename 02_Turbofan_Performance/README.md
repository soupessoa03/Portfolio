---
layout: project
title: "Turbofan Performance"
project_number: 2
folder: 02_Turbofan_Performance
permalink: /02_Turbofan_Performance/
summary: "A thermodynamic cycle model of a two-spool turbofan."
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

- Estimate thrust and specific fuel consumption.
- Study the effect of bypass ratio, pressure ratio and turbine inlet temperature.

## Methodology (planned)

1. Define stations, assumptions and component efficiencies.
2. Solve the cycle station by station.
3. Run parametric sweeps.

## Theoretical background

Thrust of a separate-exhaust turbofan, neglecting fuel mass flow and pressure thrust:

$$F = \dot m_c (V_{9} - V_0) + \dot m_b (V_{19} - V_0)$$

where $$\dot m_c$$ is the core mass flow and $$\dot m_b$$ the bypass mass flow. Thrust specific fuel consumption is $$TSFC = \dot m_f / F$$.

## Code, models and simulation files

Stored in the `code` folder of this project. *Describe how to run them.*

## Results

*No results yet.*

<!-- To show a plot: upload it to the results folder, then remove these comment marks
![Description of the plot](results/my_plot.png)
-->

## Comparison with reference data

**Suggested reference:** ICAO Aircraft Engine Emissions Databank (sea-level static data); Mattingly, *Elements of Propulsion*.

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
