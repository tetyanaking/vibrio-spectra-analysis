# vibrio-spectra-analysis

R Markdown workflows for MALDI-TOF mass spectra analysis of
*Vibrio parahaemolyticus* isolates from oysters, as used in the
associated Archives of Microbiology paper comparing MALDI-TOF MS
resolution with whole genome sequencing. MTU dereplication is one
part of the analysis, not the whole workflow.

Authors: Tetyana King and Michael G. LaMontagne.

## Scripts

- `scripts/VibrioSpectraAnalysis.Rmd` — core workflow: mass spectra
  processing, cosine-similarity clustering with AU/BP support
  (pvclust), comparison with ANI/AAI, and related analyses.
- `scripts/Vp_rarefactionAnalysis_Spectra.Rmd` — figure script:
  rarefaction / completeness analysis of mass spectra (iNEXT),
  downstream of the feature-matrix file produced by the core workflow.
- `scripts/Vp_rarefactionAnalysis_COG.Rmd` — companion script:
  rarefaction analysis of COG / gene presence-absence data. This is
  genomic, not part of the MALDI workflow, and is included in v1.0.0
  only to keep the published figures reproducible.

## MTU definition

An MTU is defined per dataset, not by a fixed universal similarity
threshold. After parameter optimization, the distribution of pairwise
cosine similarities is expected to be bimodal; the user selects the
cutoff at the trough between the within-unit and between-unit modes,
and clusters cut at that value are the MTUs. The selected cutoff and
the histogram it was chosen from should be reported with any results.

In the *V. parahaemolyticus* analysis frozen in v1.0.0, MTUs were
obtained by Ward.D2 hierarchical clustering of the cosine-distance
matrix, cut at height 0.25 (`cutree(h = 0.25)` in
`VibrioSpectraAnalysis.Rmd`). A Ward cut height is not a pairwise
cosine-similarity threshold, so h = 0.25 should not be reported as a
0.75 similarity cutoff. The scripts as used do not automate trough
selection from the histogram; that choice is made by the user.

## Inputs

Input files are not in this repository. Place them in `data/` as
described in `data/README.md`: the spectra directory,
`ANI_VparaOysters.csv`, `AAI_VparaOysters.csv`, and
`gene_presence_absence.csv` (companion script only).
`FMsort_250707Vp.csv` is produced by the core workflow in `results/`.
The scripts read `data_dir` and `results_dir` from their YAML
parameters (defaults `../data` and `../results`).

## Data

Raw MALDI-TOF spectra and the custom MSP library for the
*V. parahaemolyticus* study are on Zenodo:
https://zenodo.org/records/17188941
Genomic sequences and assemblies: BioProjects PRJNA1504415 and
PRJNA1313351.

## Requirements

R with: MALDIquant, MALDIquantForeign, pvclust, philentropy, ggplot2,
iNEXT, RWeka, coop, viridis, vegan, tidyverse, dplyr.

## Status

v1.0.0 is the final archival release of the scripts as used for the
published and resubmitted analyses. These scripts will not be
developed further in this repository; any future pipeline work will
live in a separate repository.

## Citation

King T, LaMontagne MG. vibrio-spectra-analysis. Please also cite the associated
paper: King T et al., Resolution of MALDI-TOF MS compared to whole
genome sequencing for the identification of *Vibrio parahaemolyticus*
strains isolated from oysters, Archives of Microbiology 2026.
https://doi.org/10.1007/s00203-026-05142-8
