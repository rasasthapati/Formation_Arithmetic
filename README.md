# Formation_Arithmetic
A formalization of Formation Arithmetic in Lean 4, including mathematical definitions, theorems, proofs, and supporting research materials.


# Formation Arithmetic on Unordered Binary Trees

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25204139.svg)](https://doi.org/10.5281/zenodo.25204139)

## Research Publication

**Zenodo DOI:** https://doi.org/10.5281/zenodo.25204139

## Formal Verification and Reproducibility

- Lean version: 4.19.0
- 26 Lean modules
- 448 named Lean results
- 42,939 computational pair/split checks
- 37,440 nonsibling cycle checks
- No Mathlib dependency

The accompanying ZIP archive contains the formalization and computational reproduction materials.

Reproduction guide

Use Python 3.10 or later with its standard library. Run from this directory.
The independent construction check needs only Python.

    python3 check_construction.py

Expect 42,939 pair/split checks, 37,440 nonsibling cycles and 22 two-copy
constructions. Counts two through seven are inclusive for each factor.
This check uses fixed retained prefixes and explicit enumeration of possible
quotient shapes. It does not enumerate all placements within each copy.

For the formal and computational suite use an unpacked Lean 4.19.0
distribution on a Unix-like system supporting directory symlinks.

    python3 verify.py --lean /absolute/path/to/lean-4.19.0/bin/lean

Use the actual distribution executable, not a toolchain-manager proxy.
The driver makes a disposable working copy, recompiles the 26 modules,
compares named dependencies with the archive and runs the four checks.
The temporary link only adapts the original test drivers' local path.
The Lean compiler and compiled objects are excluded from this archive.
No Mathlib dependency or network download is required by the scripts.

The archived Lean report covers 448 named results including helpers and
some background results outside the paper. Permitted named dependencies
are propext and Quot.sound. The Lean kernel and standard library remain
trusted. See the verification section of the paper for scope. In particular,
the uniform nonsibling proof and the placement count are written proofs.
The Python implementations have not been formally verified.

The data directory preserves the original audit and bounded test reports.
The reference planner checks 12 inputs, the recovery suite 8 inputs and
the guarded planner 17 inputs. Millisecond timings are machine dependent.
The archived scripts use assertions, so leave Python optimization disabled.
