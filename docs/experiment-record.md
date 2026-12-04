# Historical experiment record

These measurements and logs were transcribed from saved source-notebook outputs during publication preparation. No training, inference, or evaluation was rerun. They are not independently reproduced results.

## Configuration visible in the source

| Setting | Value |
| --- | --- |
| Base model | FacebookAI/xlm-roberta-base |
| Output labels | Safe = 0; Toxic = 1 |
| Records | 7,024 |
| Split | Stratified 80/20; random_state = 42 |
| Validation records | 1,405 (591 Safe; 814 Toxic) |
| Maximum sequence length | 128 |
| Epochs | 5 |
| Learning rate | 2e-5 |
| Train/eval batch size | 16 / 16 |
| Weight decay | 0.01 |
| Evaluation and saving | Every epoch |
| Checkpoint-selection metric | Toxic-class F1 |
| Threshold | P(Toxic) >= 0.6 |

## Saved epoch table

| Epoch | Logged training loss | Validation loss | Toxic precision | Toxic recall | Toxic F1 |
| --- | --- | --- | --- | --- | --- |
| 1 | No log | 0.464654 | 0.796791 | 0.915233 | 0.851915 |
| 2 | 0.471389 | 0.371659 | 0.856132 | 0.891892 | 0.873646 |
| 3 | 0.302517 | 0.366189 | 0.870146 | 0.880835 | 0.875458 |
| 4 | 0.302517 | 0.423003 | 0.899225 | 0.855037 | 0.876574 |
| 5 | 0.211193 | 0.521324 | 0.890977 | 0.873464 | 0.882134 |

The loss entries are logged training summaries, not necessarily full-epoch averages. The validation loss rises after epoch 3 while Toxic F1 improves; the experiment does not establish that extending training improves generalization.

## Metric interpretation

`f1_score(labels, preds)` uses the binary positive class (Toxic = 1). The value 0.882134 is neither accuracy nor macro-F1. The final classification report rounds accuracy and macro-F1 to approximately 0.86. Validation was also used to select the checkpoint; there is no independently held-out test result here, and no baseline gain or state-of-the-art result is claimed. The rationale for choosing threshold 0.6 is not established by the notebook.

## Checkpoint warning: unresolved

The saved training output reports missing `LayerNorm.weight`/`LayerNorm.bias` keys and unexpected `LayerNorm.gamma`/`LayerNorm.beta` keys when loading a checkpoint. The cause and effect have not been verified from the original environment or checkpoint files. Do not treat the saved model as a verified reproducible artifact or hide the warnings. The numerical results below remain historical observations.

## Original text outputs

### Source cell 2

```text
Kích thước tập dữ liệu: (7024, 2)

Thông tin các cột:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 7024 entries, 0 to 7023
Data columns (total 2 columns):
 #   Column   Non-Null Count  Dtype 
---  ------   --------------  ----- 
 0   cmt_col  7024 non-null   object
 1   labels   7024 non-null   int64 
dtypes: int64(1), object(1)
memory usage: 109.9+ KB
None

Kiểm tra số lượng giá trị bị thiếu (NaN):
cmt_col    0
labels     0
dtype: int64

```

### Source cell 3

```text
/tmp/ipykernel_7948/674965341.py:7: FutureWarning: 

Passing `palette` without assigning `hue` is deprecated and will be removed in v0.14.0. Assign the `x` variable to `hue` and set `legend=False` for the same effect.

  ax = sns.countplot(data=ds, x='labels', palette='pastel')


Tỷ lệ phần trăm các nhãn:
labels
1    57.901481
0    42.098519
Name: proportion, dtype: float64

```

### Source cell 8

```text
 [1760/1760 15:20, Epoch 5/5]
Epoch	Training Loss	Validation Loss	Precision	Recall	F1
1	No log	0.464654	0.796791	0.915233	0.851915
2	0.471389	0.371659	0.856132	0.891892	0.873646
3	0.302517	0.366189	0.870146	0.880835	0.875458
4	0.302517	0.423003	0.899225	0.855037	0.876574
5	0.211193	0.521324	0.890977	0.873464	0.882134

Writing model shards: 100%
 1/1 [00:08<00:00,  8.93s/it]
Writing model shards: 100%
 1/1 [00:09<00:00,  9.27s/it]
Writing model shards: 100%
 1/1 [00:06<00:00,  6.98s/it]
Writing model shards: 100%
 1/1 [00:24<00:00, 24.66s/it]
Writing model shards: 100%
 1/1 [00:22<00:00, 22.71s/it]
There were missing keys in the checkpoint model loaded: ['roberta.embeddings.LayerNorm.weight', 'roberta.embeddings.LayerNorm.bias', 'roberta.encoder.layer.0.attention.output.LayerNorm.weight', 'roberta.encoder.layer.0.attention.output.LayerNorm.bias', 'roberta.encoder.layer.0.output.LayerNorm.weight', 'roberta.encoder.layer.0.output.LayerNorm.bias', 'roberta.encoder.layer.1.attention.output.LayerNorm.weight', 'roberta.encoder.layer.1.attention.output.LayerNorm.bias', 'roberta.encoder.layer.1.output.LayerNorm.weight', 'roberta.encoder.layer.1.output.LayerNorm.bias', 'roberta.encoder.layer.2.attention.output.LayerNorm.weight', 'roberta.encoder.layer.2.attention.output.LayerNorm.bias', 'roberta.encoder.layer.2.output.LayerNorm.weight', 'roberta.encoder.layer.2.output.LayerNorm.bias', 'roberta.encoder.layer.3.attention.output.LayerNorm.weight', 'roberta.encoder.layer.3.attention.output.LayerNorm.bias', 'roberta.encoder.layer.3.output.LayerNorm.weight', 'roberta.encoder.layer.3.output.LayerNorm.bias', 'roberta.encoder.layer.4.attention.output.LayerNorm.weight', 'roberta.encoder.layer.4.attention.output.LayerNorm.bias', 'roberta.encoder.layer.4.output.LayerNorm.weight', 'roberta.encoder.layer.4.output.LayerNorm.bias', 'roberta.encoder.layer.5.attention.output.LayerNorm.weight', 'roberta.encoder.layer.5.attention.output.LayerNorm.bias', 'roberta.encoder.layer.5.output.LayerNorm.weight', 'roberta.encoder.layer.5.output.LayerNorm.bias', 'roberta.encoder.layer.6.attention.output.LayerNorm.weight', 'roberta.encoder.layer.6.attention.output.LayerNorm.bias', 'roberta.encoder.layer.6.output.LayerNorm.weight', 'roberta.encoder.layer.6.output.LayerNorm.bias', 'roberta.encoder.layer.7.attention.output.LayerNorm.weight', 'roberta.encoder.layer.7.attention.output.LayerNorm.bias', 'roberta.encoder.layer.7.output.LayerNorm.weight', 'roberta.encoder.layer.7.output.LayerNorm.bias', 'roberta.encoder.layer.8.attention.output.LayerNorm.weight', 'roberta.encoder.layer.8.attention.output.LayerNorm.bias', 'roberta.encoder.layer.8.output.LayerNorm.weight', 'roberta.encoder.layer.8.output.LayerNorm.bias', 'roberta.encoder.layer.9.attention.output.LayerNorm.weight', 'roberta.encoder.layer.9.attention.output.LayerNorm.bias', 'roberta.encoder.layer.9.output.LayerNorm.weight', 'roberta.encoder.layer.9.output.LayerNorm.bias', 'roberta.encoder.layer.10.attention.output.LayerNorm.weight', 'roberta.encoder.layer.10.attention.output.LayerNorm.bias', 'roberta.encoder.layer.10.output.LayerNorm.weight', 'roberta.encoder.layer.10.output.LayerNorm.bias', 'roberta.encoder.layer.11.attention.output.LayerNorm.weight', 'roberta.encoder.layer.11.attention.output.LayerNorm.bias', 'roberta.encoder.layer.11.output.LayerNorm.weight', 'roberta.encoder.layer.11.output.LayerNorm.bias'].
There were unexpected keys in the checkpoint model loaded: ['roberta.embeddings.LayerNorm.beta', 'roberta.embeddings.LayerNorm.gamma', 'roberta.encoder.layer.0.attention.output.LayerNorm.beta', 'roberta.encoder.layer.0.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.0.output.LayerNorm.beta', 'roberta.encoder.layer.0.output.LayerNorm.gamma', 'roberta.encoder.layer.1.attention.output.LayerNorm.beta', 'roberta.encoder.layer.1.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.1.output.LayerNorm.beta', 'roberta.encoder.layer.1.output.LayerNorm.gamma', 'roberta.encoder.layer.2.attention.output.LayerNorm.beta', 'roberta.encoder.layer.2.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.2.output.LayerNorm.beta', 'roberta.encoder.layer.2.output.LayerNorm.gamma', 'roberta.encoder.layer.3.attention.output.LayerNorm.beta', 'roberta.encoder.layer.3.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.3.output.LayerNorm.beta', 'roberta.encoder.layer.3.output.LayerNorm.gamma', 'roberta.encoder.layer.4.attention.output.LayerNorm.beta', 'roberta.encoder.layer.4.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.4.output.LayerNorm.beta', 'roberta.encoder.layer.4.output.LayerNorm.gamma', 'roberta.encoder.layer.5.attention.output.LayerNorm.beta', 'roberta.encoder.layer.5.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.5.output.LayerNorm.beta', 'roberta.encoder.layer.5.output.LayerNorm.gamma', 'roberta.encoder.layer.6.attention.output.LayerNorm.beta', 'roberta.encoder.layer.6.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.6.output.LayerNorm.beta', 'roberta.encoder.layer.6.output.LayerNorm.gamma', 'roberta.encoder.layer.7.attention.output.LayerNorm.beta', 'roberta.encoder.layer.7.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.7.output.LayerNorm.beta', 'roberta.encoder.layer.7.output.LayerNorm.gamma', 'roberta.encoder.layer.8.attention.output.LayerNorm.beta', 'roberta.encoder.layer.8.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.8.output.LayerNorm.beta', 'roberta.encoder.layer.8.output.LayerNorm.gamma', 'roberta.encoder.layer.9.attention.output.LayerNorm.beta', 'roberta.encoder.layer.9.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.9.output.LayerNorm.beta', 'roberta.encoder.layer.9.output.LayerNorm.gamma', 'roberta.encoder.layer.10.attention.output.LayerNorm.beta', 'roberta.encoder.layer.10.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.10.output.LayerNorm.beta', 'roberta.encoder.layer.10.output.LayerNorm.gamma', 'roberta.encoder.layer.11.attention.output.LayerNorm.beta', 'roberta.encoder.layer.11.attention.output.LayerNorm.gamma', 'roberta.encoder.layer.11.output.LayerNorm.beta', 'roberta.encoder.layer.11.output.LayerNorm.gamma'].

TrainOutput(global_step=1760, training_loss=0.30664957653392444, metrics={'train_runtime': 921.5145, 'train_samples_per_second': 30.488, 'train_steps_per_second': 1.91, 'total_flos': 1848026275084800.0, 'train_loss': 0.30664957653392444, 'epoch': 5.0})
```

### Source cell 10

```text
Đang chạy suy luận trên tập Validation...


==================================================
BÁO CÁO ĐÁNH GIÁ MÔ HÌNH XML-ROBERTA
==================================================
              precision    recall  f1-score   support

    Safe (0)       0.83      0.85      0.84       591
   Toxic (1)       0.89      0.87      0.88       814

    accuracy                           0.86      1405
   macro avg       0.86      0.86      0.86      1405
weighted avg       0.87      0.86      0.87      1405


Đã lưu biểu đồ thành file 'confusion_matrix_xlm_r.png'!

```

### Source cell 11

```text
Câu: 'Con người' 
=> Kết quả: Safe 🟢 (Xác suất độc hại: 0.0581)

Câu: 'Cảm ơn bạn rất nhiều' 
=> Kết quả: Safe 🟢 (Xác suất độc hại: 0.0031)

Câu: 'Câu này ngu vãi' 
=> Kết quả: Toxic 🔴 (Xác suất độc hại: 0.9979)


1
```

The original distribution and confusion-matrix PNGs are embedded in the publication notebook. They were copied from saved outputs, not redrawn. Their old XML-RoBERTa display typo is retained as part of the archive.
