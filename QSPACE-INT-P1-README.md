# Q-SPACE-INT-P1 — exact-rational computational companion

Companion v1.0.0 to Atsuo Sadahiro, *Sharp bounded-error certification of calibrated proportionality in symmetric positive pencils* (manuscript v1.0.0, 8 December 2026).

- Preprint: [Hexagon 2612.00811v1](https://hexagonmath.org/2612.00811v1)
- Author: [ORCID 0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426)

## Replay

Download and extract `QSPACE-INT-P1-companion-v1.0.0.zip` from this repository. With Python 3 and SymPy 1.14.0 installed, run the following from the extracted directory:

```sh
python -m pip install -r requirements.txt
python replay.py
```

Expected: `S19 452 exact checks PASS; 6/18 combined gates PASS`. Twelve combined cases return HOLD. The replay checks file hashes and compares the regenerated certificate byte-for-byte with the reference. Run without `-O`.

## Scope and license

Selected finite exact-rational checks on synthetic pencils support the analysis but do not establish the general analytic results. No external human expert peer review or formal proof verification is claimed. Generative AI was extensively used; historical priority is not established. The full internal development archive is not redistributed. See the included `PROVENANCE.json` for source identities and limits.

Software: MIT (see LICENSE). The preprint is separately licensed CC BY 4.0.
