# Quickstart

Run from a clone (configs/benchmarks live there). No API keys except optional LLM ablation.

## 1) P0 baseline (DFN, Chen2020, 1C to 2.5 V)
```bash
.venv/bin/python scripts/run_baseline.py --config configs/baseline_dfn.yaml --out results/baseline
.venv/bin/python scripts/plot_baseline.py --results results/baseline --figures results/figures
```
## 2) Synthetic parameter recovery (P2, ecosystem) — *not experimental validation*
```bash
.venv-ecosystem312/bin/python benchmarks/parameter_recovery/run_recovery_benchmark.py \
  --config configs/p2/recovery_single.yaml --out results/p2/recovery_single
```
## 3) Literature extraction benchmark
```bash
.venv-ecosystem312/bin/python benchmarks/p3/run_extraction_benchmark.py --provider offline
# P5 v3 ablation (3 repeats/arm) needs PYCL_LLM_* env vars (never commit)
```
## 4) Tests
```bash
.venv-ecosystem312/bin/python -m pytest -q   # 201 passed in release env
```
Full: [docs/QUICKSTART.md](https://github.com/bruhpika/ParaLLM-PyBaMM/blob/main/docs/QUICKSTART.md).
