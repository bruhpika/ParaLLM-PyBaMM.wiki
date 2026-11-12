# Architecture

One PyBaMM boundary; deterministic numerics; provenance-first registry; optional env-configured LLM client.

```
literature/ + datasets/  -> ingest & retrieve evidence
eval/ + extraction/      -> extract (deterministic or retrieval-grounded LLM) + score + provenance checks
validation/ + registry/  -> deterministic checks, provenance-tracked parameter store
pybamm_engine/           -> pinned PyBaMM build/solve/extract (ONLY PyBaMM boundary)
calibration/             -> PyBOP fitting, synthetic data, identifiability
reporting/               -> manifests & figures
```

The LLM is an evidence interpreter/orchestrator, **not** an oracle for electrochemical constants. Extraction carries provenance and never silently invents values; LLM output never overwrites parameters without deterministic validation and explicit approval.

Full: [docs/ARCHITECTURE.md](https://github.com/bruhpika/ParaLLM-PyBaMM/blob/main/docs/ARCHITECTURE.md) · [repo structure](https://github.com/bruhpika/ParaLLM-PyBaMM#repository-structure).
