---
layout: project
title: "Compressible Flow"
project_number: 1
folder: 01_Compressible_Flow
permalink: /01_Compressible_Flow/
summary: "A solver for isentropic flow and shock relations, checked against published tables."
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

- Implement isentropic, normal-shock and oblique-shock relations in code.
- Plot property ratios against Mach number.
- Quantify the error against reference tables.

## Methodology (planned)

1. Write the relations as functions.
2. Add a numerical root finder for inverse problems (e.g. area ratio to Mach number).
3. Compare selected points with the reference.

## Theoretical background

For a calorically perfect gas in isentropic flow:

$$\frac{T_0}{T} = 1 + \frac{\gamma-1}{2}M^2, \qquad \frac{p_0}{p} = \left(\frac{T_0}{T}\right)^{\gamma/(\gamma-1)}$$

Downstream of a normal shock:

$$M_2^2 = \frac{1+\frac{\gamma-1}{2}M_1^2}{\gamma M_1^2-\frac{\gamma-1}{2}}$$

## Code, models and simulation files

Stored in the `code` folder of this project. *Describe how to run them.*

## Results

*No results yet.*

<!-- To show a plot: upload it to the results folder, then remove these comment marks
![Description of the plot](results/my_plot.png)
-->

## Comparison with reference data

**Suggested reference:** NACA Report 1135, *Equations, Tables, and Charts for Compressible Flow*.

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
