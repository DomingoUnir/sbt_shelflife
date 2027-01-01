# sbt_shelflife
Open-source Python tool to predict the remaining shelf life of structural bonding tapes (SBT) from DSC data and storage temperature history. Checks tests data, fits cure kinetics with classical methods and a Physics-Informed Neural Network (PINN), and compares both with uncertainty bands.

Accompanies Chapters 5 and 6 of the Bachelor's Thesis (TFG) "Development of a Software Tool to Predict the Shelf Life of Structural Adhesives" (UNIR). All calculations are performed using real experimental data.

## Installation

Requires Python 3.10 or higher and NumPy 2 or higher.

```bash
pip install -r requirements.txt
```

PyTorch is only required for the PINN engine (the CPU version is sufficient).

## Step-by-step notebook
```bash
cd notebooks
jupyter notebook 01_ejecucion_paso_a_paso.ipynb
```

The notebook executes the modules one by one, in the order of Chapter 5, and links each step to its corresponding section in the thesis. It is delivered already executed, complete with tables and figures. The folder structure must be maintained, as it reads from ../data, ../src, and ../results.

The EJECUCION_COMPLETA variable controls long computations. When set to False, a single PINN seed is trained and 20 bootstrap replicates are computed, while the 5 seeds and 100 replicates from the thesis are read from results/. When set to True, everything is recalculated.

## Command-line usage

```bash
# verification tests (level 1)
python -m pytest -q

# fast run: preprocessing, kinetics, classical fits, and validation
python scripts/run_pipeline.py --out results --validacion

# full run used in the thesis (about 15 minutes on CPU)
python scripts/run_pipeline.py --out results --validacion --bootstrap 100 --pinn-seeds 0 1 2 3 4
```

Main options: `--delta` (allowable enthalpy loss, 0.10 by default), `--q` (decision quantile, 0.10), `--horizonte` (expected days of use, 180), `--T-alm` (projection temperatures), `--limites equipo|auto` (integration limits).

Outputs in `results/`: CSV tables (`tabla_dinamicos`, `tabla_envejecimiento`, `friedman`, `tabla_calibraciones`, `pinn_semillas`, `validacion`, `bootstrap_percentiles`, `auditoria`), `resultados.json`, `informe.md` (with execution metadata), and figures in `results/figuras/`.

The sensitivity analysis of the PINN to its loss weights is obtained with `python scripts/sensibilidad.py --out results` and generates `sensibilidad_pinn.csv`.

## Structure
```
text
data/raw/                 TXT files exported by TA Instruments Q20 (UTF-16)
data/manifest.csv         campaign description (series, type, aging time and T, usage)
src/dsc_io/               TA file reading, auditing, and dataset handling
src/preprocessing/        normalization, limits and baseline, enthalpy, conversion, Tg
src/kinetics/             n-th order and Kamal-Sourour models (NumPy and PyTorch)
src/solvers/              Kissinger and Friedman, integrators, classical engine, and PINN engine
src/projection/           shelf life, thermal histories, bootstrap, and decision
src/reporting/            figures and report
scripts/run_pipeline.py   full command-line workflow
scripts/sensibilidad.py   PINN sensitivity to loss weights
notebooks/                step-by-step execution notebook
tests/                    15 automated tests (pytest)
```

## Manifest

One row per file:

| column | content |
|---|---|
| fichero	| file name in `data/raw/` |
| serie	| SBT1 or SBT50 |
|tipo	| `dinamico` or `envejecimiento` | 
| t_envejecimiento_h |	hours in oven (aging only) |
| T_envejecimiento_C |	oven temperature (aging only) |
| usar | 1 to include the file, 0 to exclude it (duplicates) |
| nota | free-text comment |

