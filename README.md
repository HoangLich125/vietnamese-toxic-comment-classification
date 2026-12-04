# Vietnamese Toxic Comment Classification

**XLM-RoBERTa · PyTorch · Hugging Face Trainer · Vietnamese NLP**

A research component for fine-tuning **XLM-RoBERTa-base** to classify Vietnamese comments as Safe or Toxic. The notebook covers dataset inspection, tokenization, stratified splitting, training, validation, and manual prediction examples.

[Explore the notebook](notebooks/xlm_roberta_toxic_classification.ipynb) · [Experiment record](docs/experiment-record.md) · [Data interface](docs/data.md) · [Publication notes](docs/publication-notes.md)

## At a glance

| Component | Implementation |
| --- | --- |
| Task | Binary toxic comment classification |
| Base model | `FacebookAI/xlm-roberta-base` |
| Data size in saved inspection | 7,024 comments |
| Labels | Safe = 0; Toxic = 1 |
| Data split | Stratified 80/20 train-validation split |
| Training | 5 epochs; learning rate 2e-5; batch size 16 |
| Prediction rule | Toxic probability >= 0.6 |
| Evaluation | Toxic precision/recall/F1, classification report, confusion matrix |

## Approach

```mermaid
flowchart TD
    A["CSV comments and binary labels"] --> B["XLM-RoBERTa tokenization"]
    B --> C["Stratified train-validation split"]
    C --> D["Fine-tuning and checkpoint selection"]
    D --> E["Validation report and confusion matrix"]
```

Comments are tokenized with padding and truncation at 128 tokens. A two-label classification head is fine-tuned using the Hugging Face Trainer. Validation runs after each epoch, and the code selects a checkpoint using Toxic-class F1. Classification uses a fixed threshold of 0.6.

This is pretrained-model fine-tuning, not training XLM-RoBERTa from scratch. The notebook does not establish a threshold-tuning study, baseline comparison, or deployment.

## Historical results

The saved epoch-5 validation table records:

| Metric | Value |
| --- | --- |
| Toxic precision | 0.890977 |
| Toxic recall | 0.873464 |
| Toxic F1 | 0.882134 |

**Interpretation:** historical validation measurements, not an independent test benchmark. F1 refers to Toxic (label 1), not macro-F1 or accuracy. Validation is also used for checkpoint selection. The saved final report rounds accuracy and macro-F1 to approximately 0.86 on 1,405 validation examples.

**Checkpoint caveat:** the training log contains unresolved missing/unexpected LayerNorm parameter-key warnings. The checkpoint's integrity and ability to reproduce these metrics have not been verified. The numbers are retained as recorded observations, not an independently reproduced model result.

The [experiment record](docs/experiment-record.md) preserves all five epoch rows, the warning text, and the final classification report. Original saved label-distribution and confusion-matrix PNGs are embedded in the notebook; they have not been regenerated.

## Read without retraining

Open the [notebook](notebooks/xlm_roberta_toxic_classification.ipynb) to inspect code and archived outputs. Reading requires no GPU and does not execute the model.

All **12 source code cells are unchanged**. Markdown documentation was added and selected saved outputs were reconstructed from the original Colab display. This edition has not been rerun. Execution counters are unset and outputs are labeled as historical. Some archived display labels retain the original `XML-RoBERTa` typo; the model ID in code correctly identifies **XLM-RoBERTa**.

## Optional future execution in Colab

To inspect without running, upload the `.ipynb` through Colab's **File > Upload notebook** dialog and review its saved outputs. Only follow these steps if you intend to run a new experiment:

1. Select an appropriate GPU runtime; the original code uses CUDA when available.
2. Supply an authorized CSV with `cmt_col` (text) and `labels` (0 or 1).
3. Place it at `/content/drive/MyDrive/full-data.csv` or edit `file_path` in the loading cell.
4. Execute installation, loading, inspection, model, dataset, metric, and training-configuration cells in order.
5. Run `trainer.train()` only if you intend to train again.
6. Run saving, validation, and manual-prediction cells as needed.

Epoch checkpoints use `./xlm-roberta-toxic`; the final model/tokenizer use `./xlm-roberta-toxic-final`. These are runtime-local paths. Preserve future artifacts in durable storage if running a new experiment. No checkpoint is distributed here.

`requirements.txt` lists imported dependencies without invented version pins. Historical package versions, model revision, and complete random-state information were not recorded; a clean rerun has not been validated. Resolve the checkpoint warning before relying on a saved model for new inference.

## Data and evaluation limits

- The research team collected its own data by crawling Facebook, YouTube, X, Threads, and Instagram, according to the project owner. The CSV is excluded; collection dates, platform-specific counts, annotation protocol, and redistribution rights are not documented here.
- The notebook does not demonstrate a cross-split duplicate check or a separate test set.
- Three manual examples are smoke checks, not evidence of generalization.
- No gain over a baseline, robustness result, or deployed moderation system is claimed.

See [data documentation](docs/data.md) for the input contract and missing provenance details.

## Repository guide

| Path | Purpose |
| --- | --- |
| `notebooks/xlm_roberta_toxic_classification.ipynb` | Annotated notebook with unchanged code and archived outputs |
| `docs/experiment-record.md` | Original results and checkpoint warnings |
| `docs/data.md` | CSV interface, split, and provenance limits |
| `docs/publication-notes.md` | Preparation scope, checks, and contribution guidance |
| `requirements.txt` | Dependency inventory, not a verified lockfile |
| `CONTRIBUTING.md` | Branch, PR, and owner-merge workflow |
| `.github/PULL_REQUEST_TEMPLATE.md` | Review template |

## Research scope and attribution

This repository presents the XLM-RoBERTa component of an earlier student research project using a team-collected social-media dataset. It does not represent all work by the research team. The full research title, collaborators, collection details, and individual contribution details should be confirmed from the original research records before making broader authorship claims.

Base model: [Facebook AI / XLM-RoBERTa](https://huggingface.co/FacebookAI/xlm-roberta-base). Model weights are not redistributed; consult the model card and third-party licenses separately. No additional redistribution license is granted by this publication copy.

Changes are proposed through a separate branch and Pull Request. The initial research PR is intentionally left open for the repository owner to inspect and merge.
