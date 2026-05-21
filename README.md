# fossil-crystal-size-analyzer

Statistical analysis code for the crystal-size and crystal-shape fabrics of the
Permian calcified microproblematica *Tubiphytes* and *Archaeolithoporella*.

This repository accompanies:

> Simonet Roda, M., Kim, D., Lee, H., Forjanes, P., Park, S. Y. & Lee, J.-H. (2026).
> Crystallographic fingerprinting of biomineralisation pathways in Permian
> calcified microproblematica *Tubiphytes* and *Archaeolithoporella*.
> *Palaeontology*. (DOI to be added on acceptance.)

It contains the code used for the statistical analysis described in
**Section 2.4 (Statistical Analysis)** and reported in **Section 3.1** and
**Table S1** of that paper. The input datasets are not bundled here; they are
archived in the Dryad Digital Repository (see *Data provenance* below).

## Contents

| Path | Description |
|------|-------------|
| `Size analyzer - Tubiphytes Final v4.ipynb` | Analysis notebook (Google Colab). Panel 1 uploads the input file(s); Panel 2 runs the full analysis and exports figures, a per-grain CSV, a summary CSV, and a ZIP bundle. |
| `requirements.txt` | Python dependencies. |
| `LICENSE` | MIT License. |
| `CITATION.cff`, `.zenodo.json` | Citation / archive metadata. |

## What the code does

For each input file (one organism per file):

1. Reads the first worksheet and auto-detects the equivalent circle diameter
   (ECD) and fitted-ellipse aspect ratio (AR) columns by name.
2. Fits one- and two-component Gaussian mixture models to ECD
   (`sklearn.mixture.GaussianMixture`, full covariance, EM, `n_init = 50`,
   `random_state = 42`) and compares them by AIC and BIC.
3. Defines the small/large size-population boundary as the intersection of the
   two weighted Gaussian components (the "mixture-intersection") and assigns
   each grain to a group.
4. To avoid circularity (size defines the groups), tests **aspect ratio** only,
   between the small and large groups: Welch unequal-variance *t*-test,
   Mann–Whitney *U* test, two-sample Kolmogorov–Smirnov test, plus Hedges' *g*.
5. Writes dual-axis figures (histogram + KDE/mixture), a per-grain CSV
   (`*__source_data.csv`: ECD, AR, component posteriors, group label) and a
   `_summary.csv` (component means/SD/weights, separator, ΔAIC, ΔBIC, Ashman's
   *D*, group *n*, aspect-ratio test statistics).

## Environment

- Python 3.11 (originally run on Google Colab)
- scikit-learn 1.6 — `GaussianMixture`
- SciPy 1.15 — `ttest_ind` (Welch), `mannwhitneyu`, `ks_2samp`, `gaussian_kde`
- numpy, pandas, matplotlib, openpyxl

```
pip install -r requirements.txt
```

## How to run

**Google Colab (as used for the paper):**

1. Open `Size analyzer - Tubiphytes Final v4.ipynb` in Colab.
2. Run Panel 1 and upload the EBSD input dataset(s). The per-grain datasets are
   archived in the Dryad repository (see *Data provenance* below); they are not
   bundled in this code repository.
3. Run Panel 2. Outputs are written to `/content/ebsd_upload/_outputs/` and
   downloaded as `ebsd_outputs.zip`.

**Locally (Jupyter):** install the requirements, obtain the input `.xlsx` from
the Dryad deposit, place them in the upload directory the notebook expects (or
adapt the path in Panel 2), and skip the two `google.colab` upload/download
cells.

## Reference values (as reported in the paper)

| Organism | n | Component means (µm) | Mixture-intersection (µm) | ΔAIC | ΔBIC |
|----------|---|----------------------|---------------------------|------|------|
| *Tubiphytes* | 142,975 | 2.893 ± 0.770 / 5.422 ± 1.838 | 4.16 | ≈ 53,487 | ≈ 53,457 |
| *Archaeolithoporella* | 106,223 | 2.590 ± 0.561 / 4.292 ± 1.290 | 3.44 | ≈ 36,277 | ≈ 36,248 |

Aspect-ratio contrast (small vs large group), all *p* < 0.001 (Welch *t*,
Mann–Whitney *U*, K–S):

- *Tubiphytes*: small 1.660 (95% CI 1.657–1.663), large 2.035 (2.028–2.042)
- *Archaeolithoporella*: small 1.526 (1.523–1.529), large 1.677 (1.671–1.683)

The two-component model is favoured for both organisms (Table S1).

## Data provenance

- The notebook's inputs are per-grain EBSD grain segmentations exported from
  Oxford AztecCrystal 3.0 (columns: equivalent circle diameter; fitted-ellipse
  aspect ratio). The upstream EBSD acquisition and segmentation are described in
  Section 2.2 of the paper and are not reproduced by this code.
- The raw EBSD, Raman, and EDS datasets are archived in the Dryad Digital
  Repository (see the paper's Data Availability statement). They are **not**
  duplicated in this repository.

## License

MIT License — see [`LICENSE`](LICENSE).

## Citation

See [`CITATION.cff`](CITATION.cff) (GitHub "Cite this repository"). Please cite
both the software (this repository / its Zenodo DOI) and the associated paper.
