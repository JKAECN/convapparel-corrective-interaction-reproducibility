# ConvApparel: Reproducibility materials

**Manuscript:** Beyond Attribute Matching: Corrective Language and Consumer Experience in Generative AI Apparel Recommendations

This repository contains deterministic feature construction, R statistical replication scripts, Python reference analysis, a complete variable dictionary, aggregate numerical results, and figures for the exploratory secondary analysis of ConvApparel (first release). The raw dialogue dataset and row-level derivatives are not redistributed. The files do not contain human-coded semantic labels.

## 1. Data source and version

- Google, [ConvApparel](https://huggingface.co/datasets/google/ConvApparel), first release (`ConvApparel.zip`, containing `ConvApparel.json`). Do **not** substitute the V2 release.
- Direct source file: https://huggingface.co/datasets/google/ConvApparel/resolve/main/ConvApparel.zip
- Source paper: Meshi et al. (2026), *ConvApparel: A Benchmark Dataset and Validation Framework for User Simulators in Conversational Recommenders*, EACL, https://doi.org/10.18653/v1/2026.eacl-long.244.
- The archived ZIP's SHA-256 is recorded in `data/source_sha256.txt`. The preparation script verifies the exact input before processing. The upstream data license is described on the official dataset page; it does not automatically determine the license of this repository's analysis code.

## 2. Reproduce the analysis

Use Python 3.13 (the packaging verification used 3.13.5) with the versions in `requirements.txt`, and R 4.6.1 (the archived R runs used Windows 11). No non-base R packages are required. No API credentials, network access during analysis, Rtools, or human coding are needed. Internet access is needed to acquire the upstream ZIP and install Python dependencies if not already installed.

From the repository root:

```sh
python -m pip install -r requirements.txt
python prepare.py /path/to/ConvApparel.zip
```

Alternatively, place the source ZIP in `data/ConvApparel.zip` and run `python prepare.py`. On Windows, use `py` instead of `python` if that is the installed launcher. The preparation script runs `encode.py`, `extend.py`, `analyze.py`, `robustness.py`, `manuscript_outputs.py` and `verify.py` sequentially. The latter verifies model counts, sample sizes, successful/failed specification status and point estimates/standard errors against the archived references (absolute tolerance 0.0001). The Python reference results are generated in separate directories; archived outputs are not overwritten.

Open `ConvApparel.Rproj` in RStudio and run:

```r
source("START.R", encoding = "UTF-8")
```

Or run `Rscript START.R` from the repository root. This executes the original base-R baseline and robustness scripts with updated reference-file paths, creating `outputs_R/` and `outputs_R02/`. Compare `11_reference_comparison.csv` in each generated directory. Warnings from fitting fractional weights or near separation should be interpreted with the documented diagnostic rules. R01 is retained for reproducibility of the baseline; the legacy A4 coefficient is not reliable and must not be interpreted. R02 supersedes it with the separation checks and alternative specifications.

Generated row-level data live in `derived/`. Generated Python tables are in `generated_python_R01/` and `generated_python_R02/`; `outputs_manuscript/` contains additional descriptive checks and regenerated numerical figures. All of these directories are ignored by Git. The public package includes only aggregate outputs, scripts and documentation.

## 3. Repository map

| File or directory | Contents |
|---|---|
| `encode.py`, `extend.py` | Exact lexical screening, questionnaire coding, deduplicated attribute coverage, cue definitions |
| `analyze.py`, `robustness.py` | Executable Python reference models and diagnostics |
| `START.R`, `START_R01.R`, `START_R02.R` | Base-R reproduction of 17 baseline and 58 extended specifications |
| `prepare.py`, `verify.py` | Local rebuild and numerical verification |
| `manuscript_outputs.py` | Extra descriptive tables and numerical redraws of manuscript Figures 2–6 |
| `docs/variable_dictionary.csv` | All 89 distinct generated fields, their unit, source, coding and missingness |
| `docs/MEASUREMENT.md` | Human-readable rules, analysis samples and inferential boundaries |
| `docs/RESULTS_MAP.md` | Mapping from manuscript tables/figures to the analysis files |
| `docs/VALIDATION.md` | Actual archive reconstruction and cross-software checks |
| `reference/python_R01`, `reference/python_R02` | Frozen Python outputs, including the 58-specification model list and diagnostic tables |
| `reference/R_R01`, `reference/R_R02` | Aggregate outputs from the author's archived R runs; R02 session information included |
| `reference/manuscript_descriptive` | Supplementary aggregate values for manuscript tables and figures |
| `figures/manuscript` | The six exact embedded figures extracted from the latest Chinese manuscript. Figure 1 is a conceptual diagram; numerical redraws reproduce values rather than exact typography. |

## 4. Expected verification targets

| Quantity | Count |
|---|---:|
| Shopping sessions | 4,146 |
| Logged turns | 14,736 |
| Product display entries (including repeated IDs) | 175,751 |
| Rated purchase-likelihood turns | 13,789 |
| Adjacent turn pairs | 10,590 |
| Pairs with purchase scores on both turns | 9,619 |
| First-turn attribute-screen sessions | 395 |
| Broad / strict / direct next-turn cue counts | 159 / 52 / 10 |
| Baseline specifications | 17 |
| Extended specifications | 58 (55 estimable; 3 near-separation diagnostics) |

## 5. Interpretation and reproducibility limits

`good` and `bad` are original composite assistant conditions (prompt and retrieval). The analysis is exploratory, not preregistered. Cue indicators are reproducible linguistic markers, not verified repair events. Attribute-word coverage is a lexical proxy, not factual constraint satisfaction. Purchase likelihood and emotions were collected retrospectively after the task; purchase likelihood is not an actual transaction. Positive and negative preference-understanding checkboxes are separate items, not complements. Sequence estimates are conditional on observed continuation; a final turn does not establish acceptance. Participant IDs are unavailable, so all sandwich inference clusters by session, not participant; hypothetical variance inflation is a sensitivity analysis only. R02 uses Holm correction within model families, including failed specifications in family size. Neither within-session comparison nor adjustment establishes a causal effect of correction.

The public release intentionally excludes verbatim conversations, example text, row-level evaluation files, participant information and unrelated datasets. Reconstruct local inputs from the official source. The source paper and dataset should be cited when using these materials.

## 6. License and contact

The upstream data remain subject to their original terms. The repository owner should select a license for the analysis code and documentation and supply authorship/contact details before publication; no new code license or author identity is asserted by this package.
