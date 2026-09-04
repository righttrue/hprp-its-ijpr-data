# Paper statistics

This directory contains deterministic manuscript-facing artifacts derived from
the completed Gate 0--2D evidence.

From the repository root, rebuild with:

```powershell
& 'C:\Users\korea\anaconda3\envs\groubi\python.exe' `
  '05.Final_Study/analysis/build_paper_artifacts.py'
```

The builder requires Python, NumPy, and Matplotlib, but not Gurobi. It writes a
consolidated JSON summary, paper-ready statistical CSV files, a run inventory,
three 300-dpi PNG figures, and `ARTIFACT_MANIFEST.json`. The manifest records
the SHA-256 hashes of every aggregate input and generated output.

The Uchoa X-set coordinate-derived extension has a separate access layer at
`uchoa_xset_benchmark_v1/`. Its original expanded audit exposed four
disconnected MILP incumbents. The corrected canonical MILP records now pass at
`../results/uchoa_xset_benchmark_connected_v1/`; the final-LNS paper analyser
uses only that corrected root when generating Uchoa comparison tables.

Counts in `experiment_run_inventory.csv` include the 45 Gate 0 validation jobs.
The separately reported performance-experiment total excludes Gate 0 and is
5,001 runs through Gate 2-D.
