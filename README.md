# DSAA1001: Chicago Food Inspections

### Project Group 6

| Member | Student ID | Contribution |
|---|---|---|
| Zhenxing XIE (谢振兴) | 50035586 | Historical data collection and verification, exploratory data analysis (EDA), and revisions to the data-quality checks. Designed pre-inspection features from licence history, past violations, and failure rates for comparable inspections. Conducted chronological cross-validation and Macro-F1 model comparisons, tuned the classification threshold on validation data, and analysed feature contributions and missed failures in re-inspections. Prepared figures for the presentation, consolidated the final notebook, and verified offline execution and the prediction CSV. |
| Ruibo SHEN | | |
| Boren ZHENG | 50025036 | part of modelling and the analysis brief |

**Assessment 2 submission notebook:** [Assessment_2_Final.ipynb](Assessment_2_Final.ipynb).

Predict whether a food inspection will Fail using information available before
the inspection begins. Assessment 2 includes the revised EDA, model comparisons,
the internal evaluation, the commissioner brief and the prediction exporter.

## Final model

The final model is unweighted logistic regression with smoothed historical
failure rates for comparable inspections. It scored 0.6060 mean Macro-F1 on
three chronological development folds (2022–2024) and 0.5882 on the
January–September 2026 internal evaluation. The threshold of 0.31 comes from
2025 validation. The teaching team holds the official test outcomes.

## Reproduce Assessment 2

1. Install the dependencies before going offline with
   `python -m pip install -r requirements.txt`. The verified environment uses
   Python 3.13 and scikit-learn 1.8.0.
2. Save `test_input.csv` from the teaching team's `hidden_test_release.zip` as
   `data/official/hidden_test.csv`. The release contains 654 inspection records
   with pre-inspection fields. The course handoff bundle includes this file at
   the expected path.
3. With the repository root as the working directory, open
   `Assessment_2_Final.ipynb` and choose Restart Kernel / Run All.
   Allow about **3 minutes** on the tested setup, depending on your hardware.
   The last cell writes `predictions.csv` at the repository root.
4. Use the checker from the release to verify the output:

   ```sh
   python path/to/check_predictions.py predictions.csv data/official/hidden_test.csv
   ```

The checker verifies the IDs and binary label format. The teaching team holds
the outcome labels for official scoring.

## Repository contents

| Path / notebook section | Purpose |
| --- | --- |
| `Assessment_2_Final.ipynb` | Revised EDA, feature checks, chronological model comparison, internal evaluation, commissioner brief and prediction export |
| `data/*.csv.gz` | Complete frozen raw snapshot, losslessly compressed |
| `data/download_metadata.json` | Original download source, time, date window, rows and columns |
| `data/documentation/` | Official data dictionary and source-verification record |
| `requirements.txt` | Python dependencies |
| `AI-USAGE.md` | Tools used, assistance scope and limits |

The notebook reads the included `.csv.gz` directly with pandas. No manual
decompression, data download, package installation or Git LFS is needed during
Run All. The original CSV exceeds GitHub's ordinary-file limit; gzip preserves
every CSV byte. The notebook verifies the decompressed original SHA-256 before
analysis. The metadata's `csv_file` refers to that original CSV filename.

All analysis and export code is in the final notebook. Earlier notebooks and
presentation figures are available in the
[experiment checkpoint](https://github.com/xzx0716/DSAA1001/tree/244e987c8819056543568a0cc94949c84b090d68).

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
written interpretation cites them. The notebook reads the compressed snapshot
and its download metadata for analysis, then reads the teaching team's input
for prediction export after choosing the model and threshold.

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
