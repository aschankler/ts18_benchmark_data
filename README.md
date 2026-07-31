# Data archive for TS benchmark paper

This repository contains data for the paper "Performance of Tkatchenko-Scheffler Dispersion Method with Updated van der Waals Radii: Importance for Alkali-Containing Systems"

The data is organized into directories following the three sections of the paper.

## Alkali dimers

Data is organized into three directories:

- `dft_dimers`: dimer data calculated with DFT and vdW methods. Used in Figure 3
- `dft_cc_dimers`: dimer binding with DFT using counterpoise corrections. Includes calculations with several different basis sets. Used for convergence tests in Appendix A
- `RPA_dimers`: dimer binding with RPA. Includes calculations with several basis sets. Used in Figures 2 and 3, and Appendix A

Each directory contains a compressed folder of all calculation output and whitespace delimited files containing extracted energies.
Files named `atm_*_energy.dat` contain free atom data, files named `dimer_*_energy.dat` contain both dimer data and free atom data with bases functions around a second center for counterpoise corrections.

## Periodic solids

The data includes unit cell optimizations in `vc_relax` and data for fitting equations of state in `eos_fits`.
The `vc_relax` data was not used directly in the manuscript, but was used to set the $c/a$ parameter for materials in the with the wurtzite structure.
Each directory is divided into `alkali_halides` (used in Figure 5) and `semiconductors` that do not contain alkali elements (used in Figure 4).

The `vc_relax` directories contain:

- `raw_output`: all FHI-aims input and output files
- `final_geometries`: the relaxed geometry for each calculation
- `volume.csv`: the unit cell lattice parameters and volume for each relaxed geometry

The `eos_fit` directories contain:

- `raw_output`: all FHI-aims input and output calculations of strained structures
- `results`: structures and energies for each strained structure
- `fits`: coefficients for equation-of-state fits

## Perovskites

This directory contains experimental starting structures, a compressed folder of all calculation outputs, and the geometries relaxed using each method.

