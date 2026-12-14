# CERTUS

Code for a quantum search that returns CRISPR-Cas9 guide RNA candidates from a genomic region. A streaming oracle evaluates the design rules in superposition without storing the spacer window, amplitude amplification raises the valid addresses, and a certifying call flags each reported address inside the circuit. The method and its results are described in the accompanying manuscript.

This repository holds the code only. No measurement output is included, and every table and figure of the manuscript is produced by running the notebooks here.

## Data

The three *Sorghum bicolor* genes analyzed in the study are openly available from the National Center for Biotechnology Information under the gene identifiers LOC8078665, LOC8079957 and LOC8070884. Their GenBank records are included so the notebooks run without a download.

## Running it

1. Python 3.12. Install the pinned environment with `pip install -r requirements.txt`.
2. Keep every file in one folder. The notebooks read the GenBank records and the requirements file through relative paths, and the experiment notebooks load their definitions out of `certus_pipeline.ipynb`.
3. Run `certus_pipeline.ipynb` first, then `certus_merge.ipynb`, then any of the `E1` to `E5` experiments.
4. Every measurement is written under `results/`. Run `make_figures.py` from the same folder to redraw the figures.

A full run takes hours on a single machine. The experiment notebooks skip the units they have already finished, so a run can be stopped and resumed.
