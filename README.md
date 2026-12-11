# anarci-pyhmmer

[ANARCI](https://github.com/oxpig/ANARCI) – Antibody Numbering and Antigen Receptor
ClassIfication – running on [pyhmmer](https://github.com/althonos/pyhmmer) instead of an
external HMMER binary.

**This is an unofficial distribution.** It is not released or endorsed by OPIG. For the
official package, see [`anarci` on PyPI](https://pypi.org/project/ANARCI/) and
[oxpig/ANARCI](https://github.com/oxpig/ANARCI).

## Why this package

The official `anarci` package calls `hmmscan` as a subprocess, so HMMER has to be installed
separately – awkward inside a pip-only dependency chain. This package runs the same HMMs
through pyhmmer, which installs as a wheel, so `pip install anarci-pyhmmer` needs nothing
else. That is the only difference in scope: numbering results are unchanged, and the
official package also ships the prebuilt IMGT HMMs.

Compatible with pyhmmer 0.10.15 – 0.12 (bytes / str return types).

## Install and use

The package imports as `anarci_pyhmmer` and installs a command called `ANARCI-pyhmmer`, so
it can be installed alongside the official `anarci` without either breaking.

```bash
pip install anarci-pyhmmer
ANARCI-pyhmmer -i EVQLQQSGAEVVRSGASVKLSCTASGFNIKDYYIHWVKQRPEKGLEWIGWIDPEIGDTEYVPKFQGKATMTADTSSNTAYLQLSSLTSEDTAVYYCNAGHDYDRGRFPYWGQGTLVTVSA
```

```python
from anarci_pyhmmer import anarci, number
numbering, chain_type = number("QVQLQQSGAELARPGASVKMSCKASGYTF...", scheme="imgt")
```

The API is otherwise identical to ANARCI's, so existing code needs only its import changed.
To keep code written against `anarci` working unmodified, alias it:

```python
import anarci_pyhmmer as anarci
```

## Credits

* **ANARCI**: James Dunbar and Charlotte Deane, Oxford Protein Informatics Group.
  J. Dunbar and C. M. Deane, *ANARCI: antigen receptor numbering and receptor
  classification*, Bioinformatics 32, 298–300 (2016). Please cite this paper.
* **pyhmmer port**: David Prihoda (https://github.com/prihoda/ANARCI); this package is his
  master branch (commit `4995e15`) with packaging changes, published to PyPI with his
  agreement.
* **pyhmmer**: M. Larralde and G. Zeller, Bioinformatics 39, btad214 (2023).
* The HMMs are built from IMGT® germline sequences (https://www.imgt.org).

Changes in this fork (X-lab-3D): the package and command are renamed to `anarci_pyhmmer`
and `ANARCI-pyhmmer` so that this package and the official `anarci` can be installed
together; `pyproject.toml` packaging with the HMMs as package data (replaces `setup.py`,
which built the HMMs only for `python setup.py install`); str/bytes compatibility with newer
pyhmmer; the licence headers in `anarci.py`, `schemes.py` and the command-line script
corrected from GPLv3 to BSD-3-Clause, matching the `LICENCE` file and upstream's own
correction; CI on current Python versions. The numbering code and the HMM build pipeline in
`build_pipeline/` are otherwise unchanged.

Licence: BSD-3-Clause (LICENCE); MUSCLE (bin/, used only by the build pipeline) is public
domain (LICENCE_MUSCLE).
