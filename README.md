# chemomer-py

The **Python binding for the [chemomer](https://github.com/chemomer/chemomer)
engine** — a native extension module built with
[PyO3](https://github.com/PyO3/pyo3) + [maturin](https://github.com/PyO3/maturin).

```python
import chemomer

inchi, inchikey = chemomer.from_molfile(molfile_text)
aux = chemomer.aux_from_molfile(molfile_text)
```

A thin wrapper by design: the engine (the byte-exact InChI port, gated
by the shared oracle corpus) lives in the chemomer repo and lands here
as a Cargo git dependency; this repo owns only the pyo3 surface and
the packaging.

## Install

```bash
pip install chemomer
```

Precompiled wheels ship for every supported platform — one
`cp310-abi3` wheel per platform serves every CPython >= 3.10:
manylinux2014 x86_64/i686/aarch64/armv7l/ppc64le/s390x, musllinux_1_2
x86_64/i686/aarch64/armv7l, macOS universal2, and Windows amd64/arm64/x86.
No Rust toolchain is needed.

## Build and test

```bash
pip install maturin
maturin develop --release
python scripts/smoke_py.py
```

## Publishing

`pypi.yml` is dispatch-only and doubly gated (`publish` input + the
PyPI trusted-publisher registration for project `chemomer` with
repository `chemomer/chemomer-py`, workflow `pypi.yml`, no
environment) — the publish credential is the job's OIDC token; no
stored secrets.

## License

MIT, same as the engine.
