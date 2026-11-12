# Benchmark Results (P5 v3)

**37 items, 3 repeated runs per LLM arm, mean ± std, v3 only** (8 dev / 29 eval, 6 abstention). `mimo-v2.6-flash` temp 0. Raw outputs preserved. **No independent experimental validation claimed.**

## All (37) — mean ± std
| metric | retrieval + strict (n=3) | no retrieval, memory (n=3) | no retrieval, strict (n=3) | offline |
|---|---:|---:|---:|---:|
| parameter identification | **0.718 ± 0.009** | 0.378 ± 0.086 | 0.000 | 0.500 |
| value extraction | **0.946 ± 0.022** | 0.272 ± 0.083 | n/a | 0.500 |
| provenance | **0.928 ± 0.026** | 0.000 | n/a | 1.000 |
| **condition completeness (weak)** | **0.116 ± 0.011** | 0.483 (ungrounded) | n/a | 0.000 |
| qualifier accuracy | **0.741 ± 0.033** | 0.497 | n/a | 0.115 |
| false extraction | **0.000** | 0.275 | n/a | 0.000 |
| abstention accuracy | **1.000** | 0.333 | **1.000** | 1.000 |

**Eval (29), retrieval_strict:** id 0.708±0.012 · value 0.953±0.017 · prov 0.929±0.001 · **condition 0.035±0.001 (weak)** · qual 0.776±0.019 · false 0.000 · abst 1.000.

Retrieval required; memory-without-evidence emits **unsupported claims** (not a parameter source). Condition extraction is weak (inference forbidden). Synthetic/benchmark only — **not experimental validation**.

Artifacts: [`results/p5/benchmark_v3/`](https://github.com/bruhpika/ParaLLM-PyBaMM/tree/main/results/p5/benchmark_v3) · Full: [docs/BENCHMARK_RESULTS.md](https://github.com/bruhpika/ParaLLM-PyBaMM/blob/main/docs/BENCHMARK_RESULTS.md).
