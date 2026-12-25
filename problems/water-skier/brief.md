# A water skier on a turn

Contributor: Tamara Reid Bush, Mechanical Engineering, Michigan State University
Cartoon: A motorboat seen from above turns left on a lake and pulls a water skier on one ski by a long rope; the skier swings out wide behind the boat.
Run time: about 30 minutes per run
Run cost: about $0.21 per run
Model: GPT-6 Luna, high reasoning effort

## The problem

A boat tows a skier on one ski around a circle at constant speed; in the steady state we model, the skier follows at the same angular rate on a wider circle and so moves faster than the boat. The {{agent team}} writes a Python script that takes boat speed v_b, boat path radius R_b about a fixed center O, rope length L, and skier mass m, and uses rope geometry and Newton's second law with quadratic drag D. It solves for the skier's path radius R_s, lag angle δ behind the boat, speed v_s, normal acceleration a_N, and rope tension T; the skier planes if the ski's lift capacity is at least the skier's weight and sinks otherwise.

![Top view: boat and skier circle the center O at radii R_b and R_s with speeds v_b and v_s. The skier lags by angle δ on a rope of length L; T is rope tension, D drag, and a_N normal acceleration.](sketch.png)

## What we want to find out

- How does boat speed v_b affect skier speed v_s, normal acceleration a_N, rope tension T, and planing?
- How does boat path radius R_b change v_s, a_N, and T?
- How does rope length L change v_s, a_N, and T?
- How does skier mass m change v_s, a_N, T, and the minimum planing speed?
- When does the skier sink?

## What the agent team does

![Each box is an {{agent}}, an AI program with one job; arrows show the order of the work. The {{reviewer}} and {{verifier}} send problems back to the {{implementer}}.](team.png)

You talk to the {{orchestrator}} and approve the {{plan}} from the {{planner}} before the {{implementer}} starts. The {{implementer}} writes the Python script that produces the table, two figures, and an interactive dashboard. The team also writes a short summary, and the {{report writer}} writes a Word report.

## What the formulas assume

- Motion is planar and steady (zero tangential acceleration). The skier is modeled as a particle, and the rope is straight, horizontal, massless, and taut.
- Only rope tension T and quadratic drag D = k v_s² (k = 2.0 N s²/m²) act horizontally, with no sideways edging force.
- The ski's upward force equals the weight m g whenever the lift capacity c_L v_s² is at least m g (dimensional lift constant c_L = 10.0 N s²/m², g = 9.81 m/s²).
- This idealized model illustrates circular-tow dynamics, not real skiing.

## What you need to run it

The Python script runs offline with NumPy, SciPy, Matplotlib, and Plotly. A run stops when it has spent $3.

## What a good answer looks like

- The {{verifier}} recomputes every table and dashboard value independently and compares the zero-drag case (k = 0) with the hand-derived solution. Values must agree within 0.5% relative, or within 0.01 absolute for table and zero-drag reference values below 1, and the planing status must match.
- The figures and dashboard must plot the computed data and answer each question; the dashboard must work offline on a phone in plain words with written-out units.
- The summary must answer each question with table values, state the sinking condition and the model's assumptions, and end by naming the AI model and the data used.

## What the team found

Our sample run passed all of the {{verifier}}'s checks, and our own later check confirmed every answer.

In the baseline case (boat speed 14 m/s, boat path radius 40 m, rope length 18 m, skier mass 80 kg), the skier trails the boat by δ = 20.4° on a circle of radius R_s = 48.9 m, with v_s = 17.1 m/s, a_N = 5.99 m/s², and T = 757 N. Each sweep below varies one input from this case.

- Raising v_b from 4 to 20 m/s increases v_s proportionally (4.9 to 24.4 m/s), while a_N and T grow as v_b² (T from 62 to 1,540 N). Of the tested boat speeds, 4 and 6 m/s leave v_s below the minimum planing speed v_min = 8.9 m/s, so the skier sinks; from 8 m/s up, the skier planes.
- Raising R_b from 25 to 80 m lowers v_s (19.8 to 15.0 m/s): with L fixed at 18 m, R_s/R_b falls toward 1 and v_s approaches the boat's 14 m/s. The lower speed and larger R_s also reduce T (1,190 to 499 N) and a_N.
- Lengthening L from 10 to 22 m slightly raises v_s (16.0 to 17.5 m/s), T (684 to 782 N), and a_N.
- Raising m from 50 to 110 kg increases v_s (15.9 to 17.9 m/s), a_N, T (577 to 944 N), and the minimum planing speed (7.0 to 10.4 m/s). Because drag at fixed speed is mass-independent while heavier skiers need more centripetal force, δ shrinks and R_s grows.
- The skier sinks when lift capacity c_L v_s² is below weight m g, that is, when v_s is below v_min = sqrt(m g / c_L). Every case in the R_b, L, and m sweeps stays above v_min.

![Top views of the baseline case ("Starting case"), the 10 m rope, and the 25 m boat path radius: the short rope gives the lowest skier speed and rope tension, the tight turn the highest.](sample_1.png)

![Normal acceleration ("Acceleration toward the center") and rope tension ("Rope pull") rise with boat speed, rope length, and skier mass and fall with boat path radius; red crosses mark the boat speeds at which the skier sinks.](sample_2.png)

Below is the interactive dashboard from our sample {{run}}.
