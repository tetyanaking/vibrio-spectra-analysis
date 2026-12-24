# vibrio-spectra-analysis

R Markdown scripts for the analysis of MALDI-TOF mass spectra of
*Vibrio parahaemolyticus* isolated from oysters, as used in:

> King T et al. (2026). Resolution of MALDI-TOF MS compared to whole
> genome sequencing for the identification of *Vibrio parahaemolyticus*
> strains isolated from oysters. *Archives of Microbiology*.
> https://doi.org/10.1007/s00203-026-05142-8

Authors: Tetyana King and Michael G. LaMontagne

## Scripts

1. `scripts/VibrioSpectraAnalysis.Rmd`: core workflow. Imports Bruker
   flex spectra, optimizes preprocessing and alignment parameters,
   removes low-quality spectra, builds feature matrices, clusters
   isolates into MTUs, compares spectral similarity with ANI and AAI,
   and runs a J48 classifier. Writes `FMsort_250707Vp.csv` to
   `results/`; all other outputs go to the working directory.
2. `scripts/Vp_rarefactionAnalysis_Spectra.Rmd`: rarefaction and
   coverage analysis of MTUs (iNEXT). Requires `FMsort_250707Vp.csv`
   from the core workflow.
3. `scripts/Vp_rarefactionAnalysis_COG.Rmd`: rarefaction analysis of
   gene presence/absence data. Independent of the spectra workflow;
   included so the published figures are reproducible.

Both scripts take `data_dir` and `results_dir` as YAML parameters
(defaults `../data` and `../results`).

## Data

- Spectra and custom MSP library: https://zenodo.org/records/17188941
- Genomes: NCBI BioProjects PRJNA1504415 and PRJNA1313351

Input files are not included in this repository. Place in `data/`:
the `brukerflex/` spectra directory, `ANI_VparaOysters.csv`,
`AAI_VparaOysters.csv`, and `gene_presence_absence.csv` (script 3).

## MTU definition

MALDI-TOF taxonomic units (MTUs) were defined by Ward.D2 hierarchical
clustering of the distance matrix `1 - cosW`, cut at height 0.25,
where `cosW` is the mean of the cosine similarity and the
Jaccard-weighted term `J / (0.2 + J)`.

A Ward.D2 cut height is not a pairwise similarity threshold, so
h = 0.25 does not mean a 0.75 similarity cutoff. Note that the
dendrograms plotted with pvclust use Euclidean distance and are
therefore not the trees that define the MTUs.

## Requirements

R with: MALDIquant, MALDIquantForeign, pvclust, philentropy, coop,
iNEXT, RWeka (requires Java), viridis, vegan, tidyverse

Parameter optimization uses random sampling with a fixed seed
(`set.seed(42)` and `set.seed(123)`) and takes a long time to run.

## Status

v1.0.0 is the archived version used for the paper. It will not be
developed further.
