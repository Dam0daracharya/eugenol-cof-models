# Periodic GFN2-xTB smoke test for TpPa-1

This directory contains a **72-atom primitive-cell host-only test model**, reduced from the 648-atom 3×3×1 TpPa-1 host structure.

## Contents
- `POSCAR`: primitive TpPa-1 cell, composition C36 H24 N6 O6.
- `dftb_in.hsd`: DFTB+ input for a periodic GFN2-xTB Gamma-point single-point calculation.

## Why this is a smoke test
It checks whether the installed DFTB+ build can read a periodic POSCAR and execute GFN2-xTB through its tblite interface. It is not an adsorption model, not an optimized structure, and not a calculated binding energy. The primitive cell repeats the framework at every lattice vector; it is not a dilute eugenol-loading model.

## Software requirement
A DFTB+ build with the tblite xTB interface enabled is required. The DFTB+ documentation describes periodic GFN2-xTB through a VASP-format geometry and the xTB Hamiltonian with GFN2-xTB selected.

## Run
In this directory, run:

```bash
dftb+ > periodic_test.log 2>&1
```

A successful smoke test should complete the SCC cycle and report a total energy. Keep the full log if it fails; the error message will identify whether the issue is the executable build, input syntax, or SCF convergence.

Do not proceed to adsorption-energy calculations until this test completes and the geometry is independently checked.
