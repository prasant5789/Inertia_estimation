# Inertia Estimation for Stability-Constrained Economic Dispatch of IBR Penetrated Grid

This repository provides a supporting Jupyter notebook for the paper **“Inertia Estimation for Stability-Constrained Economic Dispatch of IBR Penetrated Grid.”**

**Paper:** P. Basnet and X. Fang, “Inertia Estimation for Stability-Constrained Economic Dispatch of IBR Penetrated Grid,” *2026 IEEE PES International Meeting (PES IM)*, 2026. DOI: [10.1109/PESIM67009.2026.11438869](https://doi.org/10.1109/PESIM67009.2026.11438869).

## Overview

The study investigates system identification methods for estimating virtual inertia in power systems with inverter-based resources (IBRs). Inertia estimation is integrated with stability-constrained economic dispatch to assess the inertia provided by IBRs under changing operating conditions. The paper compares least-squares and transfer-function-based estimation approaches using an IEEE 39-bus system.

The supporting notebook couples economic dispatch in AMS with time-domain simulation in ANDES. It updates generation and virtual inertia setpoints, applies load variations, and estimates inertia from simulated electrical power and speed measurements using least squares. See the paper for the mathematical formulations and study assumptions.

## Framework

![Inertia estimation and stability-constrained economic dispatch framework](Framework_inertia.png)

The framework combines stability-constrained economic dispatch, dynamic simulation, and inertia estimation to evaluate virtual inertia provision from IBRs.

## Files and Required Inputs

| File | Purpose |
| --- | --- |
| `VIS_inertia_new.ipynb` | Supporting notebook for dispatch, dynamic simulation, least-squares inertia estimation, and visualization. |
| `Framework_inertia.png` | Framework figure displayed in this README. |
| `ieee39_uced_vispsolar.xlsx` | AMS input model for economic dispatch; required by the notebook. |
| `ieee39_psolar1vsg.xlsx` | ANDES input model for dynamic simulation; required by the notebook. |
| `inertia_limit.csv` | IBR inertia limits used at successive dispatch intervals; requires columns `IBR1`, `IBR2`, and `IBR3`. |

Keep the notebook, figure, and required input files in the same directory, or update the relative paths in the notebook.

## Requirements

| Component | Purpose |
| --- | --- |
| Python and Jupyter Notebook | Executes the notebook. |
| ANDES | Runs power flow and time-domain simulation. |
| AMS | Runs economic dispatch. |
| Clarabel | Solves the dispatch optimization problem. |
| NumPy and pandas | Performs numerical calculations and processes simulation data. |
| Matplotlib and seaborn | Creates plots and heatmaps. |
| openpyxl | Reads Excel input files. |

The notebook calls `RTEDVIS` in AMS and uses `REGCV1` model parameters such as `Mmax` and `M`. Use the study's compatible AMS and ANDES implementations with these routines and parameters available. Installing public releases alone may not provide the required extensions. Exact package versions are not specified in the supplied notebook.

## Installation

In your Python environment, install the notebook and analysis dependencies:

```bash
python -m pip install notebook numpy pandas matplotlib seaborn openpyxl clarabel
```

Install the compatible AMS and ANDES implementations used for the study. For each local source checkout, run the following command from its repository directory:

```bash
python -m pip install -e .
```

After installing ANDES, prepare its generated model code:

```bash
andes prepare
```

## Usage

1. Place the required Excel models and `inertia_limit.csv` beside the notebook.
2. Open a terminal in that directory and start Jupyter:

   ```bash
   jupyter notebook VIS_inertia_new.ipynb
   ```

3. Select the kernel containing the compatible AMS and ANDES installations.
4. Run the setup, function-definition, simulation, and CSV-export cells in order.
5. Inspect the exported results and run the additional analysis cells as needed.

The main simulation loop runs for 1,200 seconds, updates dispatch every 300 seconds, and advances simulation in 0.25-second segments. The least-squares estimator is configured with 30-second windows and assumes a measurement sampling interval of 0.01 seconds. Confirm that the recorded simulation sampling interval matches this assumption before interpreting the estimates.

The later heatmap cells contain manually specified example estimates and reference values. Replace these with your simulation results when preparing new comparisons. Additional analysis cells also specify reference powers directly and should be checked against the operating point being analyzed.

## Outputs

| File | Description |
| --- | --- |
| `inertia_by_time_window.csv` | Estimated inertia grouped by measurement-window start time. |
| `ed_inertia_tracking.csv` | IBR inertia setpoints recorded at economic dispatch intervals. |

Plots are displayed within the notebook. The supplied notebook implements the least-squares workflow; the paper's transfer-function comparison is not implemented in this notebook.

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{Basnet2026Inertia,
  author    = {Basnet, Prasant and Fang, Xin},
  title     = {Inertia Estimation for Stability-Constrained Economic Dispatch of {IBR} Penetrated Grid},
  booktitle = {2026 IEEE PES International Meeting (PES IM)},
  year      = {2026},
  doi       = {10.1109/PESIM67009.2026.11438869}
}
```
