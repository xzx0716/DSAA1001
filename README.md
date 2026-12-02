# DSAA1001: Chicago Food Inspections

- **Assessment 1:** [Exploratory analysis notebook](Assessment_1_EDA.ipynb)
- **Assessment 2:** [Final modelling and prediction notebook](Assessment_2_Final.ipynb)
- **Assessment 2 course-methods comparison:** [Chronological cross-validation and candidate predictions](Assessment_2_Course_Methods.ipynb). Select Restart Kernel / Run All with the same inputs to produce `predictions_course_methods.csv`.

Predict whether a food inspection will Fail using information available before
the inspection begins. Assessment 2 includes the revised EDA, model comparisons,
the internal evaluation, the commissioner brief and the prediction exporter.

## Latest Assessment 2 results

The course-methods comparison selects logistic regression with historical
failure rates for comparable inspections. It scored 0.6060 mean Macro-F1 on
three chronological development folds (2022–2024) and 0.5882 on the
January–September 2026 internal evaluation. The threshold of 0.31 comes from
2025 validation. The teaching team holds the official test outcomes.

| Notebook | Main result |
| --- | --- |
| [Peer failure rates](Assessment_2_Peer_Rates.ipynb) | Tests historical rates for comparable inspections, including cases with no linked visits. |
| [Course methods](Assessment_2_Course_Methods.ipynb) | Compares model families, class balancing and K-means features using chronological folds. |
| [XGBoost and CatBoost](Assessment_2_Boosting.ipynb) | Compares both libraries with logistic regression on the same feature inputs and time splits. |
| [Data analysis](Assessment_2_Data_Analysis.ipynb) | Examines changes over time and tests how much each feature group adds to the model. |
| [Re-inspection errors](Assessment_2_Reinspection.ipynb) | Tests a separate threshold and prior-visit features. Under the same 2,133-visit preparation budget, model ranking covered 748 historical failures compared with 666 by inspection-type failure rate. |
| [Specific violation codes](Assessment_2_Violation_Codes.ipynb) | Tests whether individual historical codes improve re-inspection ranking. Adding them raised the development average to 0.6066 and scored 0.5856 on the 2026 internal evaluation. |

The figures for [model selection](stage2_figures/04_course_cross_validation.png),
[feature ablation](stage2_figures/12_feature_ablation.png),
[re-inspection ranking](stage2_figures/16_violation_code_ranking.png), and
[fixed-budget preparation](stage2_figures/17_same_budget_findings.png) are in
the repository. The XGBoost and CatBoost experiment uses those libraries in
addition to the standard project requirements. Its first cell lists the
tested versions.

## Reproduce Assessment 2

1. Install the dependencies in `requirements.txt` before going offline.
2. Save `test_input.csv` from the teaching team's `hidden_test_release.zip` as
   `data/official/hidden_test.csv`. The release contains 654 inspection records
   with pre-inspection fields.
3. With the repository root as the working directory, open
   `Assessment_2_Final.ipynb` and choose Restart Kernel / Run All. The last cell
   writes `predictions.csv` at the repository root.
4. Use the checker from the release to verify the output:

   ```sh
   python path/to/check_predictions.py predictions.csv data/official/hidden_test.csv
   ```

The checker verifies the IDs and binary label format. The teaching team holds
the outcome labels for official scoring.

## Contents and A1 Coverage

| Path / notebook section | Purpose |
| --- | --- |
| `Assessment_1_EDA.ipynb` | The single submission notebook at the repository root; executed outputs and Markdown explanations |
| Notebook Section 3 | Eight figure outputs, comparisons, findings, modelling implications and limitations |
| Notebook Section 4 | Evidence-based data-quality table covering 14 issues |
| Notebook Sections 5-6 | Feature availability, establishment overlap, baseline and time-respecting evaluation plan |
| `data/*.csv.gz` | Complete frozen raw snapshot, losslessly compressed |
| `data/download_metadata.json` | Original download source, time, date window, rows and columns |
| `data/documentation/` | Official data dictionary and source-verification record |
| `requirements.txt` | Python dependencies |
| `AI-USAGE.md` | Tools used, assistance scope and limits |

## Run Assessment 1 Offline

Use Python 3.11 or later; the verified environment uses Python 3.13. Prepare
dependencies before disconnecting from the network:

```sh
python -m pip install -r requirements.txt
```

Open `Assessment_1_EDA.ipynb` in a Jupyter-compatible editor, select
the prepared Python environment and choose Restart Kernel / Run All.
Use the repository root as the working directory.

The notebook reads the included `.csv.gz` directly with pandas. No manual
decompression, data download, package installation or Git LFS is needed during
Run All. The original CSV exceeds GitHub's ordinary-file limit; gzip preserves
every CSV byte. The notebook verifies the decompressed original SHA-256 before
analysis. The metadata's `csv_file` refers to that original CSV filename.

Offline execution is verified using a fresh kernel with external TCP connections
blocked, including execution from a relocated project directory. This uses the
installed dependency environment rather than a newly provisioned environment.
All analysis code is contained in the notebook; no helper scripts are needed.

## Data Source and Version

- Official source: https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5/about_data
- Dataset ID: `4ijn-s7e5`.
- API: https://data.cityofchicago.org/resource/4ijn-s7e5.json
- Downloaded: **2026-10-25 03:44:36 UTC** / **2026-10-25 11:44:36 Asia/Shanghai**.
- Portal update recorded at download: 2026-10-24 09:08:34 UTC.
- Requested inspection window: 2016-01-01 through 2026-10-25 inclusive.
- Actual inspection dates: **2016-01-04 through 2026-10-23**.
- Raw records: **198,576 rows, 17 columns**.
- Original CSV size: **216,614,489 bytes**.
- Original CSV SHA-256: `6ebba026f5b8f6c21c2b87efac548b14d0dff764175b706482b46e71e0b436ca`.
- Compression changes storage only; no rows, columns or values were removed.

This pre-cutoff snapshot is fixed. The analysis does not download a newer
version. The filename's end date is a requested date, not actual coverage.
Downloading later and filtering inspection dates cannot reproduce which rows
were published at an earlier time. The saved dictionary and verification record
contain source URLs, verification time and the dictionary checksum.

## Supplementary Data and Documentation

**No supplementary dataset was used.** All calculations and figures use only the
saved City of Chicago Food Inspections snapshot. No census, weather, community
boundaries, external licence records or geocoding data were joined or used as
additional features. Historical features are derived from earlier rows of the
same snapshot; the Risk standardisation also uses only that snapshot.

The files in `data/documentation/` are supporting source documentation, not
additional observation datasets. The official dictionary explains field meanings;
`source_verification.json` records a later read-only count/date-range check and
source URLs. Neither adds rows or model features. Both are included because the
written interpretation cites them. Raw inputs read by the notebook are only the
compressed snapshot and its download metadata.

Acquisition reused the instructor's column mapping, CSV conversion and metadata
writer. Temporary download code added gzip transport, 5,000-row pagination,
retries and six concurrent requests after uncompressed requests timed out.
The final row count matched the official API count and inspection IDs were
unique. Neither download code nor network access is needed to reproduce the EDA.

## Labels and Analysis Boundaries

Fail = 1; Pass / Pass w/ Conditions = 0. Other operational outcomes are not
supervised labels, but eligible earlier visits may contribute historical counts.
There are 168,128 labelled visits in the full snapshot, including 37,987 Fail
visits (22.5941%). Duplicate IDs, exact duplicate rows and invalid dates are zero.

Outcome-based EDA uses 2016-2024: 140,762 labelled visits and 32,189 Fail visits
(22.87%). Raw coverage and quality checks use the full frozen snapshot. Prior
drafts explored some later outcomes; the modelling plan discloses this limitation
rather than claiming an untouched internal test. No official hidden-period
outcomes (2026-10-31 through 2026-11-27) were requested or used.

There are 7 NA licences and 464 literal zero licences. The dictionary does not
define zero as a missing code. Unknown identities retain their visits and valid
labels but do not share history. Histories exclude all current-day visits;
historical failure rates use prior labelled visits as their denominator.
Current Results, Violations and their post-start derivatives are not predictors.

## Raw Missing-Value Rates

The denominator is all 198,576 raw rows. Literal licence zero is a separate
identity issue and is not included in `isna()` missing counts.

| Field | Missing count | Missing rate |
| --- | ---: | ---: |
| Inspection ID | 0 | 0.0000% |
| DBA Name | 0 | 0.0000% |
| AKA Name | 498 | 0.2508% |
| License # | 7 | 0.0035% |
| Facility Type | 1,029 | 0.5182% |
| Risk | 39 | 0.0196% |
| Address | 0 | 0.0000% |
| City | 127 | 0.0640% |
| State | 73 | 0.0368% |
| Zip | 12 | 0.0060% |
| Inspection Date | 0 | 0.0000% |
| Inspection Type | 1 | 0.0005% |
| Results | 0 | 0.0000% |
| Violations | 56,661 | 28.5337% |
| Latitude | 690 | 0.3475% |
| Longitude | 690 | 0.3475% |
| Location | 690 | 0.3475% |


## Assessment 2 Deliverables

Submit the final notebook and `predictions.csv` on the course platform by
**4 December 2026, 23:59**. The commissioner brief is in the final notebook.
Complete the presentation by either meeting the TA in the final lab or
submitting a video, as specified in the project brief.
