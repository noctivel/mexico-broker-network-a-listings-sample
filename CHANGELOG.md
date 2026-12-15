# Changelog

## v2026.12.2 (2026-12-15)

- Sample enlarged to 2,674 rows of 29,719 (9.00 %), drawn by stratum with fixed seed 2612147 (first release: 450 rows). Each channel keeps its own 90 % of the group and its own row identifiers.
- New: `sample.parquet` with the same rows, and aggregates with price statistics computed on all 29,719 rows (cells under 10 rows are left out). The earlier counts and the data dictionary are unchanged.

## v2026.12 (2026-12-08)

- First release: a 450-row sample, counts computed on the 29,719 records and the data dictionary.
- 2026-12-08: corrected the sentence of the README that says where to get the full file. Sample rows, counts and data dictionary are unchanged.
