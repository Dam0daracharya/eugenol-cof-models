# Periodic GFN2-xTB smoke test for TpPa-1

This directory contains a **72-atom primitive-cell host-only test model**, reduced from the 648-atom 3×3×1 TpPa-1 host structure.

## Contents
- `POSCAR`: primitive TpPa-1 cell, composition C36 H24 N6 O6.
- `dftb_in.hsd`: DFTB+ input for a periodic GFN2-xTB Gamma-point single-point calculation.

## Why this is a smoke test
It checks whether DFTB+ can read a periodic POSCAR and run GFN2-xTB through its tblite interface. It is not an adsorption model, not an optimized structure, and not a binding-energy calculation. The primitive cell repeats the framework at every in-plane lattice vector; it is not a dilute eugenol-loading model.

## Windows 11 installation route
The current conda-forge DFTB+ builds are published for Linux and macOS, not native Windows. On Windows 11, use **WSL2 with Ubuntu** for this test.

1. Open PowerShell as Administrator and install WSL2 if it is not already installed:
   ```powershell
   wsl --install -d Ubuntu
   ```
   Restart if Windows asks, then launch Ubuntu from the Start menu and create its Linux username/password.
2. In the Ubuntu terminal, install Miniforge (or another conda distribution) if needed. Then configure conda-forge and install DFTB+:
   ```bash
   conda config --add channels conda-forge
   conda config --set channel_priority strict
   conda create -n dftbplus
   conda activate dftbplus
   conda install 'dftbplus=*=nompi_*'
   ```
3. Check that the executable is available:
   ```bash
   which dftb+
   dftb+ --version
   ```

The conda-forge DFTB+ package is documented as including the tblite dependency/interface used for xTB methods. Periodic calculations use VASP-format geometry and k-point sampling.

## Run the smoke test
Download this `periodic_test` folder into the WSL filesystem, open a terminal in that folder, and run:

```bash
dftb+ > periodic_test.log 2>&1
```

A successful smoke test should complete the SCC cycle and report a total energy. If it fails, keep the complete `periodic_test.log`; the error will help distinguish installation, input-format, and convergence problems.

## Important limitations
- This is a **single-point test only**. No geometry optimization or energy has been computed yet.
- Do not interpret the host-only total energy as an adsorption or interaction energy.
- Do not proceed to the three eugenol configurations until this small periodic test runs and the model geometry has been checked.
