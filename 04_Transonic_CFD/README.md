---
layout: project
title: "Transonic CFD"
project_number: 4
folder: 04_Transonic_CFD
permalink: /04_Transonic_CFD/
summary: "CFD study of a transonic airfoil with shock capture and validation."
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

- Simulate the RAE 2822 airfoil in transonic flow.
- Compare pressure distribution and shock position with experiment.
- Show mesh independence.

## Methodology (planned)

1. Build the geometry and at least three mesh levels.
2. Select solver and turbulence model.
3. Check residuals, force convergence and y+.

## Theoretical background

The flow is modelled with the compressible Reynolds-averaged Navier-Stokes equations and a turbulence model. The pressure coefficient is

$$C_p = \frac{p - p_\infty}{\tfrac{1}{2}\rho_\infty V_\infty^2}$$

## Code, models and simulation files

Stored in the `code` folder of this project. *Describe how to run them.*

## Results

*No results yet.*

<!-- To show a plot: upload it to the results folder, then remove these comment marks
![Description of the plot](results/my_plot.png)
-->

## Comparison with reference data

**Suggested reference:** AGARD AR-138 experimental data for the RAE 2822; NASA NPARC validation archive.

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
