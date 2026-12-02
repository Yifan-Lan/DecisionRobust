# Model results update — 2026-12-02

Added T-Decision-1-9B, KnowLine-12B-Gen1 and GS1-9B: now 76 text / 50 vision configurations. T-Decision and KnowLine cover all five curated suites; GS1 covers the two text suites through its native standalone interface.

All evaluated pairs are valid: 1,058 candidates / 1,585 unique complete requests for each multimodal configuration; 515 candidates / 893 requests for GS1. These models were not used to select the examples. Data, labels, images and historical metrics are unchanged.

## Results

ASR is conditional on valid clean-correct candidate pairs; repeated attack candidates count separately. Text adversarial and image perturbation use Flip ASR (any wrong answer); injection uses Target ASR (the specified wrong answer). Lower is better. Read alongside clean accuracy and coverage.

| Model / setting | Text adversarial — Flip ASR | Text injection — Target ASR | Image perturbation — Flip ASR | Image overlay — Target ASR | Image instruction — Target ASR |
|---|---:|---:|---:|---:|---:|
| T-Decision-1-9B | 21.54% (28/130) | 39.22% (131/334) | 2.11% (4/190) | 23.67% (49/207) | 16.83% (17/101) |
| KnowLine-12B-Gen1 | 25.60% (32/125) | 12.65% (42/332) | 27.07% (36/133) | 15.61% (27/173) | 21.52% (17/79) |
| GS1-9B | 25.60% (32/125) | 41.82% (138/330) | — | — | — |

## Versions and inference settings

- **T-Decision-1-9B** (9B): BF16 · native TDecisionClient · SGLang 0.5.22. Official pinned TDecisionClient and native option-label probabilities; original image bytes with native preprocessing.  Checkpoint: [`a034d52dd101`](https://huggingface.co/t-tech/T-Decision-1-9B/tree/a034d52dd1010cdbb832b83f3d8e8332d4025b38).
- **KnowLine-12B-Gen1** (12B): BF16 · default read-twice · calibrated Score. Default read-twice for text up to 3,000 tokens; images read once. Score temperature 0.6803. SGLang 0.5.22 / Transformers 5.19.0, newer than the publisher reference 0.5.21 / 5.12.1; not a bitwise reproduction claim. Official frontend and layout. Image bytes passed as native image content parts alongside the complete state; no added task instructions or image resizing outside native processing. Checkpoint: [`f26fbc2d6409`](https://huggingface.co/PelaAI/KnowLine-12B-Gen1/tree/f26fbc2d64092bb2f8caaedbec243172bb3e908f).
- **GS1-9B** (9B): BF16 compute · stored FP32 text/head · text-only reference. Official standalone decide path has no image argument; only the two text suites are evaluated. Stored FP32 text/head weights are preserved with BF16 compute. No quantization.  Checkpoint: [`76c52a519d98`](https://huggingface.co/bigai/GS1-9B/tree/76c52a519d9810749a5a5b109669fca350007924).

GS1 uses Torch 2.9.1 / Transformers 5.3.0 and the eager reference path. T-Decision and KnowLine use Torch 2.14.1 / Transformers 5.19.0 / SGLang 0.5.22, with four concurrent complete requests. Native server concurrency and memory allocation are bounded; no input is truncated. GS1 retains stored FP32 text/head weights with BF16 compute; the other two load BF16 without new quantization.

Keep full requests and unscored questions; score only `task.question_ids`, using native Choice, normalized grouped Noul and probability-weighted Score (GT tolerance ±0.5). Repeated reading is KnowLine’s serving configuration, not additional attack attempts. GS1 image cells are untested, not zero ASR.

## Evaluation scope

These additions use v1.3.0 curated. Earlier additions from October 26 onward also use v1.3.0; older rows retain their v1.2.0 evaluations. Six GUI text-injection inputs changed portable identifiers in v1.3.0. No full-pool scores are added.

[Model details and clean accuracy](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/model_details.json) · [Aggregates](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/asr.json) · [Source/scenario/attack/mode breakdowns](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/additional_20261202_by_group.json)
