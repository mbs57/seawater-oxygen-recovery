# Seawater oxygen recovery: companion code

Model code for the manuscript *Specific energy of dissolved oxygen recovery from
seawater: inert gas rejection and hydraulic limits on membrane
contactor design* by M. Basak Shuvo, B. Basak, B. R. Das, A. Habib and Md. A. Ali.

The main notebook regenerates every figure, table and quoted number in the
paper, then checks each against the value printed in the manuscript.

## Contents

| Path | What it does |
|---|---|
| `gill-node.ipynb` | The model, all main-text figures and tables, the graphical abstract and the regression check |
| `addition/Oxygen-lumen-simulation.ipynb` | Pressure inside a hollow fibre (manuscript Fig. 8) and the proposed bench circuit (manuscript Appendix A, Fig. A.1) |
| `requirements.txt` | NumPy and Matplotlib, minimum versions |
| `CITATION.cff` | How to cite this code |
| `LICENSE` | MIT |

## Running it

```bash
python -m pip install -r requirements.txt
jupyter lab gill-node.ipynb        # Run All, top to bottom
```

Run the main notebook from the repository root. It writes the figures to
`figs/` as PDF, plus the graphical abstract as PDF and PNG. Runtime is a few
minutes, dominated by the 2 × 10⁵-draw uncertainty propagation. The random seed
is fixed, so results repeat exactly from run to run.

Run the supplementary notebook with `addition/` as the working directory. It
writes `Oxygen-lumen-and-bench.pdf`. Its inputs are the rounded area, length,
fibre diameter, gas load, temperature and pressure of the main design point;
update them if you change the main model.

Nothing is read from disk. All inputs are constants defined in the first code
cell of each notebook.

To execute headlessly:

```bash
jupyter execute --inplace gill-node.ipynb
```

On Windows, set `PYTHONUTF8=1` first (PowerShell: `$env:PYTHONUTF8 = "1"`).
Without it, `jupyter execute --inplace` reads the notebook in the system code
page and corrupts non-ASCII characters such as µ and ³ in the saved file.
Running the notebook interactively in JupyterLab is not affected.

## Notebook sections and the manuscript

| Notebook section | Manuscript |
|---|---|
| 1 Feed, duty and contactor model | Section 2: duty, radial and axial models, nominal transfer prefactor, loss budget |
| 2 Permeate composition | Section 3: recovered-gas composition, permeate pressure, the two nitrogen architectures, finite-purity separator |
| 3 Membrane coupling | Section 4: transfer sensitivity from compact to skid geometry, crossover velocity, flow arrangement |
| 4 Design point, uncertainty and robustness | Section 5: design point and plateau, break-even, uncertainty propagation, recovery sweep, fixed-module capacity, comparison with electrolysis |
| 4.5 Ancillary efficiencies and dense bundles | Sections 3.1, 4.7 and 5.4: vacuum and separator efficiency, dense-bundle extrapolation, seawater vapour pressure |
| 5 Figures | Figures 1 to 7 and the graphical abstract |
| 6 Freshwater predictions and lumen pressure | Section 6: bench predictions, lumen-pressure check of the redesigns |
| 7 Verification | Every number above, against the manuscript |

Some printed headings inside the notebook use an earlier table numbering. Match
results by their descriptive headings.

## Regression check

The last cell recomputes 117 values that appear in the manuscript and compares
each with the printed figure. Tolerance is 1% or 0.05, whichever is larger.
Values printed as whole numbers are compared after rounding, and values the text
gives as approximate are allowed 5%. A clean run ends with:

```
ALL 117 MANUSCRIPT CHECKS PASS
```

A `DIFF` line means the code and the paper have diverged and one of them needs
fixing.

## Scope

This is a modelling study and no experiment was performed. The transfer
prefactor is anchored to a commercial module rating obtained under different
conditions and is treated as uncertain throughout. The water-side hardware loss
is budgeted from lumped loss coefficients rather than resolved, and the vacuum
and separator efficiencies are scenario values; the manuscript tabulates the
effect of each. The supplementary notebook records predictions for a bench test
before any measurement, so that a later comparison is a test rather than a fit.

## Environment

The archived outputs were produced with Python 3.12.10, NumPy 2.5.2 and
Matplotlib 3.11.1. The model uses no version-sensitive behaviour, so
`requirements.txt` gives minimum versions. Figures from other Matplotlib
versions can differ slightly in layout but not in content.

## Citation

If you use this code, please cite the paper and this repository (see
`CITATION.cff`).

## License

MIT. See `LICENSE`.
