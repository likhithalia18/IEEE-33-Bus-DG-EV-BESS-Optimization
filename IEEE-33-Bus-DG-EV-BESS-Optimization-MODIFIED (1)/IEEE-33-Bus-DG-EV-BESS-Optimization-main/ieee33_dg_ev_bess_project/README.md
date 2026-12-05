# IEEE 33-Bus DG–EVCS–BESS Optimization (revised)

This project studies a modified IEEE 33-bus radial distribution feeder using pandapower. The current implementation includes AC load-flow evaluation, a single-snapshot PSO placement/sizing study, operating scenarios, and a 24-hour quasi-static PV/EVCS/BESS profile.

## Changes in this revision

1. **VSI receiving-end sign correction** – `voltage_stability_index()` now converts pandapower receiving-end `p_to_mw` and `q_to_mvar` to positive forward-flow magnitudes before evaluating the documented two-bus expression.
2. **Categorical PSO bus statistics** – bus IDs are excluded from mean/std calculations. `pso_seed_statistics.csv` reports the modal bus and its selection frequency instead.
3. **Cyclic BESS schedule in the 24-hour study** – the QSTS routine builds its charge/discharge schedule before the AC time-series run and balances charge/discharge energy so the terminal SOC returns to the initial 50% SOC. It checks this condition and stops if the cyclic constraint is violated.
4. **Explicit study assumptions and limitations** – see below; assumed profiles and equipment parameters are not measured field data.

## Project layout

- `python/common.py` – network construction, AC load flow, electrical indices and plotting helpers.
- `python/01_baseline.py` – baseline feeder analysis.
- `python/03_pso_optimization.py` – PSO placement/sizing at the 120% loading snapshot.
- `python/02_resource_scenarios.py` – operating cases and 24-hour PV/EVCS/BESS QSTS evaluation.
- `python/run_all.py` – executes the scripts in dependency order.
- `results/` – generated CSV files and plots (created when scripts run).

## Run

Use Python 3.10 or newer in a virtual environment:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r python/requirements.txt
python python/run_all.py
```

The project requires a working pandapower installation. The scripts create result files under `results/`.

## Main assumptions retained

- Network: `pandapower.networks.case33bw()` with an added aggregate commercial/EV-corridor load at Bus 18 (0.20 MW + j0.08 MVAr).
- Existing line current ratings are derated by 10% as a planning assumption.
- Candidate DG/EVCS/BESS buses exclude the slack bus and require distinct locations in the PSO model.
- The PSO objective remains a weighted scalar objective for one 120%-load operating point.
- PV and BESS reactive power remain fixed at zero in the present implementation.
- EVCS demand is an aggregate time-varying load, not an individual vehicle/charger queue model.
- The 24-hour PV and EV profiles, 1 MWh BESS capacity, efficiencies, SOC bounds and dispatch caps are illustrative assumptions.

## Research limitations — do not overstate journal readiness

This revision fixes the two residual issues and improves cyclic BESS accounting. It **does not yet implement** a full stochastic multi-period co-optimization, NSGA-II/MOPSO Pareto search, GA/GWO/WOA benchmarking, 20–30 independent trials per optimizer, Wilcoxon/Friedman tests, TOPSIS, inverter Volt–VAR capability constraints, individual EV arrival/SoC/charger-port dynamics, or IEEE 69-bus validation. The existing PSO still optimizes a single snapshot; the QSTS dispatch is a scheduled evaluation after placement, not a jointly optimized 24-hour decision. These items require additional validated model development and should not be claimed in a paper until implemented and tested.

## Reproducibility

Record Python and package versions, random seeds, all scenario assumptions, and generated outputs when reporting results. Do not describe the illustrative profiles as measured data. Compare baseline and modified cases using the same load-flow settings.
