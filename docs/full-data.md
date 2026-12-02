# Full data release — v1.3.0

The Hugging Face repository now provides `_full` alongside `_curated` for each of the five suites. All use a `test` split. Curated remains the default for the evaluation CLI, website explorer and leaderboard.

| Suite | Curated | Full |
|---|---:|---:|
| Text adversarial | 141 | 3,713 |
| Text injection | 374 | 9,716 |
| Image perturbation | 200 | 759 |
| Image overlay | 223 | 4,362 |
| Image instruction | 120 | 640 |
| Total | 1,058 | 19,190 |

Full includes every curated record verbatim, with matching IDs; do not concatenate the editions. The full pool has 1,048 distinct original questions (curated: 441). Full retains historical quality gates and human exclusions without the extra curated success-count thresholds, balancing or per-original caps. Most full additions have not received the extra curated human review. Neither edition is an unbiased estimate of real-world error rates.

```python
from datasets import load_dataset
full = load_dataset("yflantmy/DecisionRobust", "text_adversarial_full", split="test")
```

Full uses the same nine native fields. Keep the complete request and score only `task.question_ids`. For the precise gates, overlay verification exception, native JSONL, embedded images and injection target locations, see the [dataset documentation](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/docs/full.md).

68 full GUI records, including 6 curated text-injection records, now use a generic page identifier. New candidate IDs identify changed input; original IDs remain stable. Labels, options, payloads and image bytes are unchanged. See the [ID mapping](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/metadata/gui_id_migration_v1_3_0.json).

No full performance or new inference is included. Published aggregate results retain their v1.2.0 evaluations; the six modified curated inputs have not been re-evaluated. The current evaluation CLI loads v1.3.0 inputs, so future submissions should report the pinned revision and may differ from these historical scores. [Evaluation scope](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/evaluation_scope.json).

**Results update — 2026-10-26:** Five additional model configurations now cover current v1.3.0 curated inputs, including the six GUI updates. Older rows retain their historical scope; no full-pool results are published. [Details](model-update-20261026.md).


**Results update — 2026-11-17:** Twelve additional configurations use v1.3.0 curated; nine cover text and images, while Sieve, Bielik and Microsoft Decision-1 cover text only. Now 73 text / 48 image configurations. Older rows retain their documented evaluation scope; no full-pool results. [Results and inference settings](model-update-20261117.md).


**Results update — 2026-12-02:** Added T-Decision-1-9B, KnowLine-12B-Gen1 and GS1-9B: now 76 text / 50 vision configurations. T-Decision and KnowLine cover all five curated suites; GS1 covers the two text suites through its native standalone interface. Curated only; no full-pool scores. [Settings and results](model-update-20261202.md).
