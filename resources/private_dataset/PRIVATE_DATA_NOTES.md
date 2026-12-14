# Combined private dataset

The folder contains pseudonymised combined records for five contributors covering 26 October–13 November 2026.

- 95 daily rows and 1,194 app-level rows are retained across participant IDs P01–P05.
- P05 has 19 daily rows and 114 app rows whose source is explicitly marked `simulated_from_self_reported_average`. These remain in the combined files but are excluded from the primary model results.
- The primary model uses 76 daily rows and 1,080 app rows from four non-simulated contributors.
- `ee_daily_metrics.csv` was byte-identical to `ee_daily_metrics (1).csv`; the daily records were included once.
- Original contributor files are kept in `source_files/` with neutral filenames. Their field layout and source labels are preserved there.
- The combined files standardise dates and column names and add participant IDs, source-file IDs, and simulation flags. Both phone-hour source fields are retained; `phone_hours` uses `Phone Hours` where supplied and `Total Phone Hours` only for P05.
- App durations are summed by participant and date for app-log and social-media features. The model uses the daily phone-hour summary, app-derived social-media hours, sleep, and stress to predict the productivity score.

This dataset includes individual app use and self-reported wellbeing information. Keep it within the project group. Do not publish the row-level files to Kaggle or GitHub unless every contributor has given informed permission and the course rules allow it. Participant IDs reduce direct identification but do not make the records anonymous.
