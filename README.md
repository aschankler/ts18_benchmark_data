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

## Perovskites

This directory contains experimental starting structures, a compressed folder of all calculation outputs, and the geometries relaxed using each method.

