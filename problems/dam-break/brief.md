# How fast does water run when a dam breaks?

Contributor: Phanikumar Mantha, Civil and Environmental Engineering, Michigan State University
Cartoon: A dam seen from straight above holds a lake on the left; below it a river runs right through a forested valley to a village and a bridge.
Video: Yellow water falls and spreads right beneath purple air in our side-view calculation. x/a is distance along the floor and y/a is height, both in starting block widths; T is time in units of about 0.076 seconds.
Run time: about 25 minutes per run
Run cost: about $0.20 per run
Model: GPT-6 Luna, high reasoning effort

## The problem

Towns below a dam need flood arrival times, so engineers test their solvers against laboratory experiments. One is Martin and Moyce's (1952) collapse of a square water column (side a) onto a dry floor. The {{agent team}} simulates this 2D collapse in Python and compares the results with the 1952 data and shallow-water theory.

![Side view of the initial column (side a, dashed) and collapsing water (blue): front position z from the back wall, back-wall height η, and gravity g.](sketch.png)

## What we want to find out

- Does front position Z = z/a at time T = t sqrt(g/a) match the 1952 data for 0.05715 m and 0.1143 m columns?
- Does back-wall height H = η/a match the 1952 data?
- How sensitive are Z and H to grid refinement?
- Why does shallow-water theory overpredict the measured front speed?

## What the agent team does

![The {{planner}} writes a {{plan}} you approve before the {{implementer}} starts, and the {{orchestrator}} assigns the work. The {{reviewer}} and {{verifier}} send problems back to the {{implementer}}. The {{report writer}} writes your report.](team.png)

Once you approve the {{plan}}, the {{implementer}} writes a solver that runs the cases, and the {{verifier}} checks the method, reruns the solver, and compares the results with the 1952 data and the hydrostatic still-water solution. You receive the code, tables, plots, animation, summary, and Word report.

## How we set up the calculation

We solve the 2D incompressible two-fluid Navier-Stokes equations with volume-of-fluid (VOF) tracking, explicit Euler stepping, and first-order upwind differencing of momentum convection in a closed free-slip box. The smaller column runs on 8, 12, and 16 square cells per a and the larger column on 16 only; with length scaled by a and velocity by sqrt(g a), they differ only in Reynolds number. The solver uses no turbulence model, omits surface tension and viscosity-gradient terms, and stops at T = 3.5, before two later height measurements.

## What you need to run it

The solver needs Python 3 (NumPy, SciPy, Matplotlib, imageio, imageio-ffmpeg). A {{run}} stops when it has spent $3.

## What a good answer looks like

- On the finest grid, Z matches 1952 data within 0.5 or 20% (whichever is larger) and H within 0.05, with relative volume error within 1e-3 on every grid. The {{verifier}} checks the method, tests VOF advection, and reruns the solver to reproduce the results.
- Through T = 3.0, successive grids for the smaller column agree within 0.3 in Z and 0.02 in H; on the finest grid, the two columns agree within 0.05 in Z and 0.01 in H.
- Still water of depth 0.5 a stays at rest and conserves volume to T = 1, and the pressure difference between the bottom and top cells at the back wall is within 0.01% of the hydrostatic value.
- Plots and a full-domain animation use computed outputs; the summary answers all questions, states the limitations, and ends with an AI and data disclosure.

## What the team found

Our sample {{run}} passed all of the {{verifier}}'s checks. On the finest grid, the results are within tolerance at all 36 measurements from 1952.

- The computed front position Z is within tolerance at all 29 measurements, ahead of the data early and behind the data later; the largest shortfalls are about 0.25 (smaller column) and about 0.76 (larger column). Because the tolerance allows at least a 20% error, passing shows coarse agreement, not high accuracy. On the finest grid, the two columns' computed Z differs by at most about 0.0014 through T = 3.0, so Reynolds number matters little at this resolution.
- Back-wall height H of the smaller column is within about 0.022 of all 7 measurements. The largest difference is at T = 3.08, with about 0.352 computed and 0.33 measured; the uncertain 1952 release time could shift the measurements in time.
- Back-wall height H is grid-converged within the prescribed tolerance, changing by less than 0.005 between grids. Through T = 3.0, front position Z changes by up to about 0.23 (8 to 12 cells per a) and about 0.09 (12 to 16), within the 0.3 tolerance but still grid-dependent.
- Shallow-water theory overpredicts the front speed partly because it assumes hydrostatic pressure: early in the collapse, downward acceleration near the released face and column top lowers local pressure below hydrostatic and weakens the driving pressure gradient. Vertical motion, which also takes up some released energy, shows at the back wall: on the finest grid, H is already about 0.84 at T = 1, where the theory still has H = 1. The front speed dZ/dT fitted over T = 2 to 3 rises with grid refinement from about 1.10 to 1.28, below the theory's 2 and the measured maxima (1.62, 1.66). This rise is consistent with numerical diffusion from first-order upwinding also slowing the front, so the fit cannot isolate the physical effect or directly test the measured maxima.

![Front position Z against time T for the smaller column ("Small block") on three grids and the larger column ("Large block") on the finest. The two finest-grid curves overlap and later fall behind the 1952 data (crosses); shallow-water theory (dotted) runs far ahead.](sample_1.png)

![Back-wall height H against time T for the smaller column ("Small block"): three nearly overlapping grid curves follow the 1952 data (crosses); shallow-water theory (dotted) stays at H = 1 until T = 1.](sample_2.png)
