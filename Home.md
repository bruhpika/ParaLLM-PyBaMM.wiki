# ParaLLM Wiki

**ParaLLM** — *Parameters, not a problem anymore (for [PyBaMM](https://pybamm.org)).*  
Public beta `v0.1.0-beta.1` (research prototype) · [Repository](https://github.com/bruhpika/ParaLLM-PyBaMM)

ParaLLM is an LLM-assisted, **provenance-grounded** framework for parameterization and inverse estimation of physics-based lithium-ion battery models on PyBaMM. The LLM is an evidence interpreter/orchestrator — **not** an oracle for electrochemical constants; numerics, unit conversion, physical checks, and simulation are deterministic.

> **Responsible disclosure:** no independent experimental validation is claimed. Synthetic parameter recovery ≠ experimental validation; optimization ≠ identifiability. Experimental-condition extraction is weak (P5 condition completeness 0.116 all / 0.035 eval under retrieval) and an eligible Chen2020-aligned validation dataset is unresolved. See [Scientific-Limitations](Scientific-Limitations).

## Pages
- [Installation](Installation) — `pip install` from GitHub + reproducible lockfiles
- [Quickstart](Quickstart) — baseline, synthetic recovery, benchmarks, tests
- [Architecture](Architecture) — modules and the single PyBaMM boundary
- [Benchmark-Results](Benchmark-Results) — P5 v3 (37 items, 3 repeats/arm, mean±std)
- [Data-Provenance](Data-Provenance) — licenses, redistributed vs not-redistributed sources
- [Scientific-Limitations](Scientific-Limitations) — what this beta does *not* establish
- [Citing-and-Acknowledgements](Citing-and-Acknowledgements) — citation, credits, AI disclosure

## Status
P0–P5 complete; P6–P8 (closed loop, fine-tuning, further validation) not started. Software: **MIT** (code only; third-party data/docs retain their own terms).
