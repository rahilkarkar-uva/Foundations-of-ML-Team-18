# Project data

All data needed to reproduce the analysis in `notebook.ipynb` are included in this folder. The files are small (60 plain-text time series and two small tables), public, anonymized, and licensed for non-commercial research, so they can be committed to the repository. The sections below document where they came from and how to recreate them.

## Contents

| File | Description |
|---|---|
| `participants.csv` | The 60 participants in the analysis, one row each: `subject_id`, `diagnosis` (ASD or TDC), `age` (years), `sex` (M or F), `site` (NYU, UCLA_1 or UM_1) and `mean_fd` (mean framewise displacement, a head-motion measure in mm). Rows are ordered in matched pairs: each ASD participant is followed by the TDC participant matched to them. |
| `timeseries/` | One file per participant, `<subject_id>_rois_cc200.1D`. Each file is a resting-state fMRI time series with one row per time point (brain image) and 200 columns, one per CC200 brain region. NYU files have 176 time points, UCLA_1 files 116 and UM_1 files 296. |
| `SHA256SUMS.txt` | SHA-256 checksums for `participants.csv` and all 60 time-series files. The notebook checks every file against these before running. |

## Original provider and source

- **Dataset:** Autism Brain Imaging Data Exchange I (ABIDE-I), shared through the 1000 Functional Connectomes Project / International Neuroimaging Data-sharing Initiative (INDI): https://fcon_1000.projects.nitrc.org/indi/abide/abide_I.html
- **Preprocessed files:** ABIDE Preprocessed release of the Preprocessed Connectomes Project (PCP): https://preprocessed-connectomes-project.github.io/abide/
- **Preprocessing:** C-PAC pipeline, `filt_noglobal` strategy (band-pass filtered at 0.01–0.1 Hz, no global signal regression), derivative `rois_cc200` (mean time series for the 200 regions of the Craddock 200-region atlas).
- **Phenotypic data:** ABIDE-I phenotypic file `Phenotypic_V1_0b_preprocessed1.csv`: https://s3.amazonaws.com/fcp-indi/data/Projects/ABIDE_Initiative/Phenotypic_V1_0b_preprocessed1.csv

## Date and method of access

- **Date accessed:** October 15, 2026
- **Method:** public download of the ABIDE Preprocessed files from the PCP's Amazon S3 bucket. No account, registration or data-use agreement is required.

## Exact files and records used

- **Participants:** the 60 subjects listed in `participants.csv`. `subject_id` is the ABIDE `FILE_ID` (for example `NYU_0050956`).
- **Columns taken from the phenotypic file:** `FILE_ID` → `subject_id`, `DX_GROUP` (1 = ASD, 2 = TDC) → `diagnosis`, `AGE_AT_SCAN` → `age`, `SEX` (1 = male, 2 = female) → `sex`, `SITE_ID` → `site`, `func_mean_fd` → `mean_fd`.
- **Time series:** one `rois_cc200` file per participant, from
  `https://s3.amazonaws.com/fcp-indi/data/Projects/ABIDE_Initiative/Outputs/cpac/filt_noglobal/rois_cc200/<FILE_ID>_rois_cc200.1D`

## Steps to recreate the analytic data

1. Download the phenotypic file listed above.
2. Keep participants from the three sites `NYU`, `UCLA_1` and `UM_1` (184, 82 and 110 participants).
3. Exclude participants with missing or unusable data: no preprocessed scan (`FILE_ID` = `no_filename`) or missing values in the variables above (ABIDE codes missing values as -9999). All retained participants have mean FD below 0.2 mm.
4. At each site, select 10 ASD participants and match each to a TDC participant from the same site, of the same sex and of nearly the same age (every pair is within 0.3 years). [Describe how the 10 ASD participants per site were chosen, for example at random or in ID order.]
5. Save the six columns above to `participants.csv`, one row per participant, in matched-pair order.
6. Download each participant's time-series file using the URL pattern above into `timeseries/`. The same files can also be downloaded with nilearn:

   ```python
   from nilearn.datasets import fetch_abide_pcp

   fetch_abide_pcp(
       derivatives=["rois_cc200"],
       pipeline="cpac",
       band_pass_filtering=True,
       global_signal_regression=False,
       SITE_ID=["NYU", "UCLA_1", "UM_1"],
   )
   ```

   nilearn saves the files in its own folder structure, so copy the 60 files listed in `participants.csv` into `timeseries/`.
7. Check the files against the checksums from inside this folder:

   ```bash
   sha256sum -c SHA256SUMS.txt          # macOS: shasum -a 256 -c SHA256SUMS.txt
   ```

## License and privacy

ABIDE-I data are anonymized in accordance with HIPAA and the 1000 Functional Connectomes Project / INDI protocols, and contain no protected health information. Under the same policies, the data may be used without restriction for non-commercial research. No private, restricted or confidential data are included in this repository. If you use these data, cite Di Martino et al. (2014) for ABIDE and Craddock et al. (2013) for the Preprocessed Connectomes Project.
