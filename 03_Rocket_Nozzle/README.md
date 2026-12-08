---
layout: project
title: "Rocket Nozzle"
project_number: 3
folder: 03_Rocket_Nozzle
permalink: /03_Rocket_Nozzle/
summary: "Design and performance analysis of a convergent-divergent nozzle."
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

- Size the throat and exit for given chamber conditions.
- Predict thrust coefficient and specific impulse at several altitudes.

## Methodology (planned)

1. Start with quasi-1D isentropic theory.
2. Define the contour.
3. Compare with an equilibrium chemistry tool.

## Theoretical background

Area-Mach number relation:

$$\frac{A}{A^*} = \frac{1}{M}\left[\frac{2}{\gamma+1}\left(1+\frac{\gamma-1}{2}M^2\right)\right]^{\frac{\gamma+1}{2(\gamma-1)}}$$

Thrust:

$$F = \dot m V_e + (p_e - p_a)A_e$$

## Code, models and simulation files

Stored in the `code` folder of this project. *Describe how to run them.*

## Results

*No results yet.*

<!-- To show a plot: upload it to the results folder, then remove these comment marks
![Description of the plot](results/my_plot.png)
-->

## Comparison with reference data

**Suggested reference:** NASA CEA; Sutton and Biblarz, *Rocket Propulsion Elements*.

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
