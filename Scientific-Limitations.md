# Scientific Limitations & Responsible Disclosure

- **No independent experimental validation** claimed. Real-data fitting designed, **not run** (eligible dataset unresolved).
- **Synthetic recovery ≠ validation; optimization ≠ identifiability.** Calibration/validation kept disjoint.
- **Condition extraction weak:** 0.116 (all) / 0.035 (eval) under retrieval (inference forbidden). Memory arm’s higher condition score is **ungrounded**.
- **Memory-without-evidence unsafe:** prov 0.000, false 0.275, abst 0.333 (unsupported claims).
- Residual per-item errors + run-to-run variance; fixture/model/endpoint dependent. Scope: PyBaMM DFN Chen2020 (LG M50, 298.15 K), PyBaMM 26.8.0.0. P6–P8 not started.

Full: [docs/SCIENTIFIC_LIMITATIONS.md](https://github.com/bruhpika/ParaLLM-PyBaMM/blob/main/docs/SCIENTIFIC_LIMITATIONS.md).
