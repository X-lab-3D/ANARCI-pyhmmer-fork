# anarci-pyhmmer

[ANARCI](https://github.com/oxpig/ANARCI) – Antibody Numbering and Antigen Receptor
ClassIfication – running on [pyhmmer](https://github.com/althonos/pyhmmer):

* no HMMER binaries needed: `pip install anarci-pyhmmer` is all;
* the IMGT germline HMMs are included in the package (nothing is downloaded or built at
  install time);
* works with pyhmmer 0.10.15 – 0.12 (bytes / str return types).

The Python package is still imported as `anarci`, and the `ANARCI` command-line tool is the
same, so it is a drop-in replacement. Do not install it next to another `anarci` package.

```bash
pip install anarci-pyhmmer
ANARCI -i EVQLQQSGAEVVRSGASVKLSCTASGFNIKDYYIHWVKQRPEKGLEWIGWIDPEIGDTEYVPKFQGKATMTADTSSNTAYLQLSSLTSEDTAVYYCNAGHDYDRGRFPYWGQGTLVTVSA
```

```python
from anarci import anarci, number
numbering, chain_type = number("QVQLQQSGAELARPGASVKMSCKASGYTF...", scheme="imgt")
```

## Credits

* **ANARCI**: James Dunbar and Charlotte Deane, Oxford Protein Informatics Group.
  J. Dunbar and C. M. Deane, *ANARCI: antigen receptor numbering and receptor
  classification*, Bioinformatics 32, 298–300 (2016). Please cite this paper.
* **pyhmmer port**: David Prihoda (https://github.com/prihoda/ANARCI); this package is his
  master branch (commit `4995e15`) with packaging changes.
* **pyhmmer**: M. Larralde and G. Zeller, Bioinformatics 39, btad214 (2023).
* The HMMs are built from IMGT® germline sequences (https://www.imgt.org).

Changes in this fork (X-lab-3D): `pyproject.toml` packaging with the HMMs as package data
(replaces `setup.py`, which built the HMMs only for `python setup.py install`), str/bytes
compatibility with newer pyhmmer, CI on current Python versions. The HMM build pipeline is
unchanged in `build_pipeline/`.

Licence: BSD-3-Clause (LICENCE); MUSCLE (bin/, used only by the build pipeline) is public
domain (LICENCE_MUSCLE).
