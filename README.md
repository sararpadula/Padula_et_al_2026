# Body size and pairing in mountain and black-capped chickadees

Run `Padula_2025_response_to_reviewers_final.Rmd` for the November 11 manuscript and supplement. It includes the population and pair analyses, the pairing randomizations, the pooled quadratic models, and the supplemental analyses. Earlier versions of the SSD and wing difference analyses are available in the repository history.

## Run the analysis

1. Download this repository with **Code > Download ZIP** and extract it, or clone the repository. Keep the Rmd, CSVs, and PNGs together in one folder.
2. In RStudio, open the Rmd and choose **Session > Set Working Directory > To Source File Location**. If any R packages are missing, run the following once in the console.

   ```r
   install.packages(c("rmarkdown", "dplyr", "tidyr", "ggplot2", "patchwork", "cowplot",
     "lme4", "lmerTest", "glmmTMB", "DHARMa", "sandwich", "png", "scales"))
   ```

3. Click **Knit**, or run the following in an R console with this folder as the working directory.

   ```r
   rmarkdown::render("Padula_2025_response_to_reviewers_final.Rmd")
   ```

RStudio supplies Pandoc for the HTML report. If running outside RStudio, install Pandoc and make it available to R Markdown. Once R, the packages, and Pandoc are installed, the analysis uses only the files in the folder and runs without downloading data or map tiles.

The workflow was tested in R 4.6.0 with lme4 2.0-6, lmerTest 3.2-1, glmmTMB 1.1.15.2, and DHARMa 0.5.0. The run writes the full session information to `reviewer_response_results/session_info.txt`.

## Input files

| File | Contents |
| --- | --- |
| `paired_corrected.csv` | The 147 corrected breeding attempts used for the paired analyses, with wing lengths, reproductive traits, elevation, year, and parent identities. |
| `population_corrected.csv` | Breeding-season capture records used for population analyses and scaled mass index calibration. The Rmd selects one record per adult for the population models. |
| `inferred_partner_roles.csv` | The four adult IDs used to exclude inferred partner roles in the Table S10 sensitivity analysis. |
| `study_map_points.csv` | Year, species, and coordinates for 124 breeding attempts with resolved locations. |
| `study_map_relief.png` | The cached Esri World Shaded Relief tile mosaic used for Figure 1A. |
| `MOCH.png`, `BCCH.png` | The chickadee illustrations used in the figures. |

Keep the original row order in the analysis CSVs. The models use the corrected, processed inputs supplied here. Figure 1A starts from resolved coordinates and the cached relief image.

## Find the results

The HTML report opens beside the Rmd. CSVs and diagnostic PDFs are written to `reviewer_response_results/`, and the four 600 dpi figures are in its `figures/` folder.

| Manuscript item | Output files or columns |
| --- | --- |
| Table 1 | `Table_1.csv` |
| Table S1 | `annual_sampled_attempts.csv`, `analysis_sample_structure.csv`, `site_year_sample_lineage.csv` |
| Table S2 | `dimorphism_pairing_full_models.csv`, `dimorphism_pairing_variances.csv`, `verified_descriptive_contrasts.csv` |
| Tables S3–S9 | `Table_S3_coefficients.csv` through `Table_S9_coefficients.csv`, with the joint tests in `primary_joint_tests.csv` |
| Table S10 | `Table_S10_identity_and_year_joint_tests.csv` |
| Table S11 | `Table_S11_categorical_joint_tests.csv`, `categorical_derived_species_contrasts.csv` |
| Table S12 | `Table_S12_brood_adjusted_joint_tests.csv`, `brood_adjusted_full_coefficients.csv` |
| Table S13 | `Table_S13_primary_diagnostics.csv`, `full_design_VIF.csv`, `term_GVIF.csv` |
| Table S14 | `Table_S14_conditional_mass_joint_tests.csv` |
| Table S15 | `Table_S15_random_pairing.csv` (multiply the proportion columns by 100 for percentages) |
| Supplemental elevation and Pearson analyses | `elevation_wing_sensitivity.csv`, `pearson_correlations.csv` |
| Figures 1–3 and S1 | `figures/`. The model predictions and confidence intervals for Figure 3 are also saved in `pooled_quadratic_predictions.csv` and `prediction_endpoints.csv`. |
