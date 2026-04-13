# Pairwise-ComBat

Pairwise-ComBat is an extention of ComBat, an harmonization method often used in MRI imaging.  The main caracteristic of Pairwise-ComBat is that is harmonizes together a pair of sites, i.e. a "moving site" that is aligned onto a "target site".  Please refer to Figure 1 a) and j) for an illustration.  

This is different from ComBat which harmonizes of a group of $N\geq 2$ sites all together.  Pairwise-ComBat is particularly relevent for normative modeling applications in which a well populated reference site is a "target" on which each other "moving" site is harmonized on to.


<img src="images/pairwise-combat-steps.png" alt="drawing" width="800"/>

<br>For more details on Pairwise-ComBat, please refer **and cite** the following paper

|       | Paper to cite    | Paper Link
| -------------  | -------------  | -------------  |
| Pairwise-ComBat | M. Edde, G.Girard, Y. David, M. Descoteaux, P-M Jodoin.  **Challenges and best practices when using ComBAT to harmonize diffusion MRI data**. Nature Scientific Reports:15, Article number:41508, 2025. | [Nature SR Link](https://www.nature.com/articles/s41598-025-25400-x)  [arxiv link](https://arxiv.org/abs/2505.14722) |

<br>Please note that the code on this repo is a revisited version of Jean-Philippe Fortin's [original work](https://github.com/Jfortin1/ComBatHarmonization).
The original version of ComBAT is described in the following seminal papers


|       | Papers     | Paper Link
| -------------  | -------------  | -------------  |
| ComBat for multi-site DTI data    | Jean-Philippe Fortin, Drew Parker, Birkan Tunc, Takanori Watanabe, Mark A Elliott, Kosha Ruparel, David R Roalf, Theodore D Satterthwaite, Ruben C Gur, Raquel E Gur, Robert T Schultz, Ragini Verma, Russell T Shinohara. **Harmonization Of Multi-Site Diffusion Tensor Imaging Data**. NeuroImage, 161, 149-170, 2017  |[Link](https://www.sciencedirect.com/science/article/pii/S1053811917306948?via%3Dihub#!)| 
| ComBat for multi-site cortical thickness measurements    | Jean-Philippe Fortin, Nicholas Cullen, Yvette I. Sheline, Warren D. Taylor, Irem Aselcioglu, Philip A. Cook, Phil Adams, Crystal Cooper, Maurizio Fava, Patrick J. McGrath, Melvin McInnis, Mary L. Phillips, Madhukar H. Trivedi, Myrna M. Weissman, Russell T. Shinohara. **Harmonization of cortical thickness measurements across scanners and sites**. NeuroImage, 167, 104-120, 2018  |[Link](https://www.sciencedirect.com/science/article/pii/S105381191730931X)| 
| Original ComBat paper for gene expression array    |  W. Evan Johnson and Cheng Li, **Adjusting batch effects in microarray expression data using empirical Bayes methods**. Biostatistics, 8(1):118-127, 2007.      | [Link](https://academic.oup.com/biostatistics/article/8/1/118/252073/Adjusting-batch-effects-in-microarray-expression) |



## Quick installation


:warning: We highly suggest to install uv to speedup pairwise_combat installation: https://docs.astral.sh/uv/getting-started/installation/

:point_up: BUT, if you don't want to use uv, pairwise_combat can still be installed by omitting the uv from all the installation command lines below.

Make sure your pip is up-to-date before trying to install:
```
uv pip install --upgrade pip
```

Then

```bash
# 1) create a Python >= 3.9 environment
python -m venv .venv
source .venv/bin/activate

# 2) install pairwise_combat
uv pip install -e .
```

The toolbox mainly depends on `numpy`, `pandas`, `matplotlib`, and `seaborn`.
All scripts accept compressed or uncompressed CSV files.

## Project layout

| Folder / file | Description |
| --- | --- |
| `src/` | Python package (harmonization, utilities, visualization). |
| `src/pairwise_combat/cli/` | Production-ready scripts to fit, apply, and visualize ComBAT. |
| `src/pairwise_combat/cli/tests/` | Automated checks (for example `pytest scripts/tests/test_combat_pipeline.py`). |
| `src/pairwise_combat/cli_dev/` | Research helpers and additional plotting utilities (optional for end-users). |
| `src/pairwise_combat/data/` | Example datasets and sample figures. Real diffusion MRI data are available at : https://zenodo.org/records/15693521|
| `pyproject.toml` | Package configuration file. |

## Expected data format

Scripts expect CSV files containing at least the columns below:

```
sid,site,bundle,metric,mean,age,sex,handedness,disease
```

- `sid`: subject identifier
- `site`: site name (string)
- `bundle`: bundle or region name
- `metric`: diffusion metric (for example `md`, `fa`)
- `mean`: numeric value per bundle (mean, median, etc.)
- `age`, `sex`, `handedness`: covariates
  - use integer values (1 or 2) for `sex` and `handedness`; when a covariate is unknown, add the column filled with `1`and the scripts will disable that effect automatically
- `disease` acts as a flag; any row whose value is not `HC` is dropped before fitting the model

`src/pairwise_combat/data/` contains fully fledged examples (`CamCAN.md.raw.csv.gz` and
`ModifiedCamCAN.md.raw.csv.gz`) illustrating the column layout
distribution. Diffusion MRI data from real patients are available at : https://zenodo.org/records/15693521

## Easy start

Run the bundled example once to check your setup:

```bash
# From the project root
combat_pipeline \
    src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
    src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
    --out_dir quickstart_demo/
```

This produces:
- a fitted model (`quickstart_demo/ModifiedCamCAN-CamCAN.md.model.csv`)
- harmonized data (`quickstart_demo/ModifiedCamCAN.md.csv.gz`)
- QC metrics and figures inside `quickstart_demo/`


<p align="center">
  <img src="images/AgeCurve_CamCAN-ModifiedCamCAN_raw_md_mniIITmaskskeletonFA.png" width="49%" />
  <img src="images/AgeCurve_CamCAN-ModifiedCamCAN_pairwise_harmonized_md_mniIITmaskskeletonFA.png" width="49%" />
</p>


## Main scripts

### Combined workflow

`combat_pipeline` runs the full pipeline in sequence (fit → apply → QC → figures) and logs
each spawned command.

- `ref_data` *(required)*: reference-site CSV (`*.raw.csv[.gz]`).
- `mov_data` *(required)*: moving-site CSV to harmonize.
- `--limit_age_range` (default disabled): drop reference subjects outside the moving age range.
- `--ignore_sex` (default disabled): remove sex from the covariate model.
- `--ignore_handedness` (default disabled): remove handedness from the model.
- `--no_empirical_bayes` (default disabled): skip empirical Bayes estimation.
hyperparameter for the moving site.
- `--bundles` (default `mni_IIT_mask_skeletonFA` in plots): bundle subset for figures (`all` for every bundle).
- `--out_dir` (default `./`): root directory for models, results, and figures.
- `--output_model_filename` (default auto-generated): custom name for the saved model.
- `--output_results_filename` (default auto-generated): custom name for the harmonized CSV.
- `--verbose/-v` (default `WARNING`): logging verbosity (`INFO` with `-v`, `DEBUG` with `-v DEBUG`).
- `--overwrite/-f` (default disabled): allow overwriting existing files.

Example:

```bash
combat_pipeline src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
    src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
    --out_dir results/pairwise_pipeline/
```

### Model fitting

`combat_fit` estimates harmonization parameters and writes a `*.model.csv`.

- `ref_data` *(required)*: reference-site CSV.
- `mov_data` *(required)*: moving-site CSV.
- `--limit_age_range` (default disabled): match reference ages to the moving-site range.
- `--ignore_sex` (default disabled): drop sex from the design matrix.
- `--ignore_handedness` (default disabled): drop handedness from the design matrix.
- `--no_empirical_bayes` (default disabled): rely on classical estimates for alpha/sigma.
- `--ignore_bundles` (default `left_ventricle right_ventricle`): bundles removed prior to fitting.
- `--out_dir` (default `./`): directory for the generated model.
- `--output_model_filename` (default auto-generated): custom model filename.
- `--verbose/-v` (default `WARNING`): logging verbosity.
- `--overwrite/-f` (default disabled): authorize overwriting existing files.

Example:

```bash
combat_fit src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
    src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
    --out_dir models/pairwise/
```

### Model application

`combat_apply` consumes a moving-site CSV and a saved `*.model.csv`, then produces
harmonized measurements (`site.metric.csv.gz` by default).

- `mov_data` *(required)*: moving-site CSV to transform.
- `model` *(required)*: harmonization model generated by `combat_fit` or `combat_pipeline`.
- `--out_dir` (default `./`): directory for the harmonized output.
- `--output_results_filename` (default auto-generated): custom output filename.
- `--verbose/-v` (default `WARNING`): logging level.
- `--overwrite/-f` (default disabled): allow overwriting.

Example:

```bash
combat_apply src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
    models/pairwise/ModifiedCamCAN-CamCAN.md.model.csv \
    --out_dir harmonized/pairwise/
```

### Evaluation and quality control (QC) to assess the alignment of the harmonized population.

- `combat_QC`: reports Bhattacharyya distances between reference and moving datasets.
  - `ref_data` *(required)*: reference-site CSV (HC subjects only are used).
  - `mov_data` *(required)*: moving-site CSV.
  - `model` *(required)*: harmonization model (`*.model.csv`).
  - `--ignore_bundles` (default `left_ventricle right_ventricle`): bundles to drop.
  - `--print_only` (default disabled): skip writing the distance file.
  - `--out_dir` (default `./`): directory for QC outputs.
  - `--output_results_filename` (default auto-generated): custom QC filename.
  - `--verbose/-v` (default `WARNING`), `--overwrite/-f` (default disabled).
  - Example:
    ```bash
    combat_QC src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
        src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
        models/pairwise/ModifiedCamCAN-CamCAN.md.model.csv \
        --out_dir qc_reports/
    ```

### Visualization

Common helper flags: each script accepts `-v/--verbose` (default `WARNING`) and `-f/--overwrite`
(default disabled).

- `combat_visualize_data`: scatterplots for raw or harmonized datasets.
  - `in_files` *(required, one or more)*: CSV files to display (reference first for legend clarity).
  - `--bundles` (default `mni_IIT_mask_skeletonFA`; use `all` for everything): bundles drawn.
  - `--display_marginal_hist` (default disabled): add marginal histograms.
  - `--hide_disease` (default disabled): remove non-HC subjects.
  - `--out_dir` (default `./`), `--outname` (default none), `--add_suffix` (default none): figure export controls.
  - `--fixed_ylim` (default auto): clamp Y axis to provided `[min max]`.
  - `--xlim` (default `20 90`): X-axis age range.
  - `--no_background` (default disabled): export without background styling.
  - Example:
    ```bash
    combat_visualize_data src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
        src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
        harmonized/pairwise/ModifiedCamCAN.md.harmonized.csv.gz \
        --bundles mni_AF_L mni_AF_R \
        --out_dir figures/data/
    ```

- `combat_visualize_model`: overlays regression models with data.
  - `in_reference` *(required)*: reference raw CSV.
  - `in_moving` *(required)*: moving raw CSV.
  - `in_model` *(required)*: harmonization model CSV.
  - `--bundles` (default `mni_IIT_mask_skeletonFA`; `all` for everything).
  - `--hide_disease` (default disabled): remove non-HC rows.
  - `--display_marginal_hist` (default disabled): add marginal histograms.
  - `--out_dir` (default `./`), `--outname` (default none), `--add_suffix` (default none).
  - `--fixed_color` (default palette-driven): manually set reference/moving colors.
  - `--lightness` (default 1.0): scale palette brightness.
  - `--only_models` (default disabled): hide scatter data and show regression lines only.
  - `--line_width` (default 2.5): width of regression lines.
  - `--fixed_ylim` (default auto) and `--xlim` (default `20 90`): axis limits.
  - `--no_background` (default disabled): export without background styling.
  - Example:
    ```bash
    combat_visualize_model src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
        src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
        models/pairwise/ModifiedCamCAN-CamCAN.md.model.csv \
        --out_dir figures/model/ \
        --only_models
    ```

- `combat_visualize_harmonization`: age curves before/after harmonization.
  - `in_reference` *(required)*: reference raw CSV.
  - `in_movings` *(required, two or more)*: moving raw CSV plus harmonized CSV (order matters).
  - `--out_dir` (default `./`), `--outname` (default none), `--add_suffix` (default none).
  - `--bundles` (default `mni_IIT_mask_skeletonFA`; `all` allowed), `--ages` (default `20 90`).
  - `--sexes`, `--handednesses`, `--diseases` (default all values present): cohort filters.
  - `--hide_disease` (default disabled): remove disease rows entirely.
  - `--display_point` (default disabled): scatter representation for moving site.
  - `--display_marginal_hist` (default disabled): add marginal histograms.
  - `--hide_percentiles` (default disabled): swap percentile bands for SD bands.
  - `--window_size` (default 20), `--window_count` (default 10), `--no_dynamic_window` (default disabled): sliding window controls.
  - `--min_subject_per_site` (default 10): minimum subjects per site retained.
  - `--randomize_line` (default disabled) or `--line_style` (default dashed): adjust moving-line style.
  - `--increase_ylim` (default 5): percentage padding on the Y axis when not fixed.
  - `--fixed_ylim` (default auto): clamp Y axis to specified bounds.
  - `--y_axis_percentile` (default `1 99`): percentile range used for automatic Y limits.
  - `--percentiles` (default `5 25 50 75 95`): percentile bands drawn.
  - `--line_widths` (default `0.25 1 2 1 0.25`): line widths for percentile envelopes.
  - `--display_errors` (default disabled) & `--error_metric {uncertainty,bounds}` (default `uncertainty`): plot error bars for single-subject harmonization outputs.
  - Example:
    ```bash
    combat_visualize_harmonization src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
        src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
        harmonized/pairwise/ModifiedCamCAN.md.harmonized.csv.gz \
        --bundles all \
        --out_dir figures/harmonization/
    ```

### Dataset inspection

- `combat_info`: prints population statistics for a single CSV.
  - `in_file` *(required)*: dataset summarised. No optional switches.
  - Example:
    ```bash
    combat_info src/pairwise_combat/data/CamCAN.md.raw.csv.gz
    ```

## Typical pipeline

1. **Inspect the datasets**
   ```bash
   combat_info src/pairwise_combat/data/CamCAN.md.raw.csv.gz
   ```
2. **Fit a harmonization model**
   ```bash
   combat_fit \
       src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
       src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
       --out_dir out/models/
   ```
3. **Apply the harmonization**
   ```bash
   combat_apply \
       src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
       out/models/ModifiedCamCAN-CamCAN.md.model.csv \
       --out_dir out/harmonized/
   ```
4. **Quality control**
   ```bash
   combat_QC \
       src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
       src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
       out/models/ModifiedCamCAN-CamCAN.md.model.csv
   ```
5. **Visualize the results**
   ```bash
   combat_visualize_harmonization \
       src/pairwise_combat/data/CamCAN.md.raw.csv.gz \
       src/pairwise_combat/data/ModifiedCamCAN.md.raw.csv.gz \
       out/harmonized/ModifiedCamCAN.md.harmonized.csv.gz \
       --out_dir out/figures/
   ```

`combat_pipeline` can execute steps 2 through 5 in sequence and logs each
invoked command.
