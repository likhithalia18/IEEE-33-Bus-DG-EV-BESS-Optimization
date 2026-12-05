# Modification log

## Applied
- Corrected receiving-end branch-flow sign handling in `python/common.py` for the VSI calculation.
- Changed PSO seed summary generation in `python/03_pso_optimization.py`: continuous quantities receive mean/std; discrete bus choices receive modal value and frequency.
- Reworked the 24-hour BESS dispatch schedule in `python/02_resource_scenarios.py` to plan PV-limited charging and EV-support-limited discharge as a cyclic schedule, with terminal SOC validation against the 50% initial SOC.
- Expanded the project README with run instructions, assumptions, outputs and research limitations.

## Not claimed as complete
The uploaded specification also asks for full stochastic co-optimization, multiple metaheuristics and statistical testing, true multi-objective Pareto optimization/TOPSIS, smart-inverter reactive power control, individual EV travel/charging dynamics, and IEEE 69-bus validation. Those are not implemented in this revision. The present PSO is still a single-snapshot weighted-sum optimizer and the 24-hour routine evaluates a scheduled dispatch afterward. Further implementation and numerical validation are required before claiming Q1-journal readiness.
