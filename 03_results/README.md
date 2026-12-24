# 03_results: what the model scored

Copied from the notebook outputs. Test set = 600 reviews the model never saw.

| Metric | Negative | Positive |
|---|---|---|
| Precision | 0.81 | 0.82 |
| Recall | 0.83 | 0.81 |
| F1 | 0.82 | 0.82 |

Accuracy: **0.818**

LLM comparison on 20 test sentences: my model 0.80, Claude Haiku 0.90.

## Figures
| File | Shows |
|---|---|
| [confusion_matrix.png](figures/confusion_matrix.png) | right and wrong guesses per class |
