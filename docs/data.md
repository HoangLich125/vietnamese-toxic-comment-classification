# Data interface and provenance

The source notebook reads a local `full-data.csv` with two columns:

| Column | Type | Meaning |
| --- | --- | --- |
| `cmt_col` | text | Comment to classify |
| `labels` | integer | 0 = Safe; 1 = Toxic |

The archived inspection reports 7,024 records, no missing values in these two columns, and approximately 57.90% Toxic versus 42.10% Safe. An 80/20 stratified split is created using `random_state=42`. The recorded validation report contains 591 Safe and 814 Toxic examples (1,405 total).

## Collection source

According to the project owner's description, the research team crawled its own dataset from social platforms commonly used in Vietnam: Facebook, YouTube, X, Threads, and Instagram. This is a team-collected research dataset, not a named public benchmark.

Collection dates, platform-specific counts, sampling criteria, annotation protocol, deduplication procedure, redistribution rights, and cross-split overlap checks have not been supplied or verified from research records. No leakage-free evaluation or platform coverage claim beyond the owner's description is made here.

The CSV is not redistributed. To run a future experiment, supply data you are authorized to use and change `file_path` in the loading cell. Do not use the notebook's historical results to describe a different CSV or split.

The three short texts in the final notebook cell are historical manual smoke examples, not an independent test set.
