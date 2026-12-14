# Historical Batch Results

All three models were fitted from scratch. The run used the archived synthetic candidates and did not contact an LLM API. Each cell below lists overall macro-F1 (all 60 labels) in model order: **n-gram + logistic regression / TextCNN / BiGRU**.

| Condition | Training examples | Original test (5,813) | Mixed test (240) |
|---|---:|---|---|
| Original baseline | 21,454 | 0.786 / 0.578 / 0.603 | 0.782 / 0.444 / 0.381 |
| Frozen representation, + mixed | 23,854 | 0.795 / 0.568 / 0.585 | 0.858 / 0.637 / 0.549 |
| Frozen representation, + mixed and monolingual | 26,254 | 0.800 / 0.558 / 0.590 | 0.894 / 0.720 / 0.627 |
| Rebuilt representation, + mixed | 23,854 | 0.795 / 0.636 / 0.665 | 0.858 / 0.746 / 0.720 |
| Rebuilt representation, + mixed and monolingual | 26,254 | 0.800 / 0.639 / 0.668 | 0.894 / 0.797 / 0.743 |

- With the representation frozen, both augmented sets improve mixed test scores for all three models, but the sequence models lose ground on the original test set.
- Rebuilding the representation improves both sequence models on both test sets relative to freezing it on the same training data. The n-gram results do not change because that model does not use BPE or Word2Vec.
- Adding monolingual examples also increases sample size, so this comparison does not isolate language composition. The mixed test scores apply to this synthetic benchmark rather than real user traffic.

[All metrics](all_metrics.csv) · [Pairwise comparisons](contrasts.csv) · [Performance chart](model_comparison.png)
