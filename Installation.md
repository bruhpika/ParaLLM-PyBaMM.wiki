# Installation

> `v0.1.0-beta.1` is **not on PyPI**. Package: `parallm-pybamm` (import `pybamm_closed_loop`).

## Quick install (from GitHub)
```bash
# core (Python 3.10–3.15)
pip install "git+https://github.com/bruhpika/ParaLLM-PyBaMM.git"

# + ecosystem extras (PyBOP/PyProBE/SALib/pypdf/polars) — use Python 3.10–3.12
pip install "parallm-pybamm[ecosystem] @ git+https://github.com/bruhpika/ParaLLM-PyBaMM.git"
```

## Reproducible pinned install (recommended for benchmarks)
Lockfiles in [`requirements/`](https://github.com/bruhpika/ParaLLM-PyBaMM/tree/main/requirements): `core.lock` (CPython 3.14.8) and `ecosystem-py312.lock` (CPython 3.12.16, PyBOP/PyProBE — **do not build on 3.14+**).

## Pinned stack (ecosystem-py312)
PyBaMM **26.8.0.0** · PyBOP **26.10** · PyProBE **2.6.1** (`<3.13`) · numpy 2.5.4 · scipy 1.18.1 · pandas 3.1.1 · pydantic 2.12.5.

## LLM credentials (optional, never commit)
```bash
export PYCL_LLM_API_KEY=...   # never commit
export PYCL_LLM_BASE_URL=...
export PYCL_LLM_MODEL=...
```
Full: [docs/INSTALLATION.md](https://github.com/bruhpika/ParaLLM-PyBaMM/blob/main/docs/INSTALLATION.md).
