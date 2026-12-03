# AI Usage

## Tool and Dates

OpenAI Codex was used on 25-26 October 2026 as a coding and explanation assistant.

## Assistance Provided

- Read the project brief and instructor examples; inspect existing student EDA
  notebook and HTML; explain the task, labels, fields and time boundaries.
- Download the frozen official snapshot with additional transport compression,
  pagination and retries while reusing instructor conversion and metadata code.
- Write pandas data checks, licence audits, category normalisation and coordinate
  consistency checks; verify official field documentation and source information.
- Consolidate and revise the EDA notebook, eight figure outputs and Markdown
  interpretations; correct invalid-identity linkage, same-day historical leakage
  and the denominator used for historical failure rates.
- Implement Risk-by-inspection-type comparisons and descriptive common-mix
  standardisation; explain association, uncertainty and causal limitations.
- Draft the data-quality and feature-availability tables, chronological baseline
  evaluation plan and disclosure of prior exploration of later-period labels.
- Revise figure captions and explain the common overall-training-rate reference
  lines. Build execution/HTML-export tools, dependency information and README.
- Package the saved raw CSV losslessly as gzip, adapt loading to read it directly,
  verify original bytes by SHA-256, and prepare the A1 repository for upload.
- Simplify the submission to one root-level notebook and its required inputs,
  clarify that no supplementary observation dataset was used, and update GitHub.

## Verification and Limits

Verification uses fresh kernels in the installed environment, blocks external
TCP connections and checks relocation. It does not claim a newly provisioned
environment. Verification helpers and duplicate exports are excluded from the
submission; the notebook contains all code needed for Run All.

Earlier student drafts explored some 2025/2026 labels. Their internal evaluation
period is therefore not described as wholly untouched. The official hidden test
outcomes were never requested or used. No classifier was trained, no model
performance is claimed and no hidden-test predictions were submitted.

This records AI assistance; it does not claim independent student verification.
Every group member remains responsible for reviewing and explaining the
submitted analysis and code.

## Assessment 2

OpenAI Codex used the project brief and the Assessment 1 modelling plan to
prepare the final notebook. Assistance covered chronological model comparison,
frozen-block history, threshold selection, class and subgroup evaluation,
the commissioner brief, and the local prediction-file exporter. The exporter
includes a synthetic input check. The official test input was unavailable
during development. Group members should review the code and interpretations
before submission.

After the teaching team released the test input, OpenAI Codex helped run the
final notebook with external network connections blocked and verify the
654-row export with the teaching team's checker. Codex also helped compare
boosted trees and a logistic regression with additional recent-outcome
features on chronological 2022–2025 validation folds. That round retained the
original model and its 0.60 threshold. The experiments used historical labels
only.

Codex implemented and evaluated a separate peer-history candidate using
strictly earlier labelled inspections. It compared pooled peer rates and a
separate model for inspections without linked history on 2022–2025 development
folds. The pooled candidate was checked on the 2026 internal assessment after
its threshold was set on 2025 validation. Codex ran the candidate notebook
with external connections blocked and verified its separate 654-row prediction
file with the teaching team's checker.

Codex adapted methods from course notebooks 05–09 for a separate Assessment 2
comparison. Assistance covered expanding-window cross-validation, training-only
preprocessing and undersampling, class weights, tree ensembles, soft voting and
training-only K-means. Codex executed the notebook with external connections
blocked and verified the separate prediction file with the teaching team's checker.

Codex compared XGBoost and CatBoost at depths 4 and 6 with the selected logistic
regression in a separate notebook. The comparison used the same historical
features and chronological folds, selected thresholds on 2025 validation,
and reported the January–September 2026 internal results.

Codex extended the historical data analysis to 19 feature dimensions, annual
distribution shifts, paired feature ablations, and later-period error and
calibration checks. The analysis notebook also compares a few logistic
regression variants motivated by these findings. It uses the pinned historical
snapshot for all analyses.

Codex investigated missed failures in re-inspections. It evaluated a separate
threshold, strictly earlier inspection-episode features, and a fixed-budget
ranking comparison using the historical snapshot.

Codex tested individual historical violation-code indicators with training-fold
frequency cutoffs and chronological validation. Assistance also covered the
presentation outline and figures for the re-inspection and fixed-budget results.

The submission notebook uses the selected model from the course-methods
comparison: unweighted logistic regression with smoothed comparable-inspection
failure rates and a threshold of 0.31. Codex consolidated the final notebook,
aligned the export filename with the course template, and verified a fresh
offline execution and the resulting prediction file.
