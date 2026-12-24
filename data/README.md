# Input data (not in git)

Place inputs here before knitting the scripts in `../scripts/`:

- `brukerflex/` — raw Bruker MALDI-TOF spectra directory
  (published spectra/MSP library: https://zenodo.org/records/17188941)
- `ANI_VparaOysters.csv`, `AAI_VparaOysters.csv` — pairwise ANI/AAI tables
  with `Label.1`, `Label.2` and `ANI`/`AAI` columns
- `gene_presence_absence.csv` — Roary-style gene presence/absence matrix
  (COG rarefaction companion script)

`FMsort_250707Vp.csv` is written to `../results/` by
`VibrioSpectraAnalysis.Rmd` and read from there by
`Vp_rarefactionAnalysis_Spectra.Rmd`.
