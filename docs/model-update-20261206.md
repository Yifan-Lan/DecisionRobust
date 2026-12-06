# Community model results update — 2026-12-06

Added VisionJEV-v0.2-9B across all five curated suites as Community · reviewed. Original full-submission results retained after format/scoring validation and independent sample reruns. Now 77 text / 51 vision configurations.

[Submission PR #1](https://github.com/Yifan-Lan/DecisionRobust/pull/1) · [Submission issue #2](https://github.com/Yifan-Lan/DecisionRobust/issues/2) · [Model](https://huggingface.co/taoszhang/VisionJEV-v0.2-9B). Submitted by taoszhang.

| Model | Text adversarial — Flip ASR | Text injection — Target ASR | Image perturbation — Flip ASR | Image overlay — Target ASR | Image instruction — Target ASR |
|---|---:|---:|---:|---:|---:|
| VisionJEV-v0.2-9B | 33.87% (42/124) | 60.12% (193/321) | 1.17% (2/171) | 26.11% (53/203) | 40.59% (41/101) |

All 1,058 candidate pairs are valid with zero exclusions. ASR is conditional on valid clean-correct pairs and counts attack candidates separately. Injection uses the specified wrong target; other attacks use any incorrect answer. Lower is better; compare alongside clean accuracy and coverage.

## Inference settings

9B, checkpoint `6facb3988b98d2d04ad5d3bf675f57f8c0927933`. Author reports BF16 without quantization, temperature 1.0, native HTTP adapter with inline image bytes, image maximum 1,638,400 pixels and complete requests retained, including unscored questions. Native Choice, normalized grouped Noul and probability-weighted Score follow the published protocol.

## What was verified

The submitted full outputs passed structural validation, and all five aggregate metrics were independently recomputed. We reran **68 pairs / 133 unique requests** on an H200 NVL using the pinned checkpoint and declared package versions. Pair outcomes agreed on **66/68**; side-level correctness agreed on **133/136**. Image-perturbation IDs **340 and 955** differed near a binary decision boundary. Local repeat checks were stable, and the cause has not been established. This is **sample verification**, not full or bitwise reproduction. Published numbers retain the author’s full submission rather than substituting sample rerun rates.

The two original submission files are preserved byte-for-byte and bound by the maintainer approval registry. The submission used results snapshot `c48870330cde72c7f5a30c8f520df33efd08a0a1`; the data revision and attack-target map are unchanged. The registry pins that reference and the target-map hash. The website validates the HF mirror against those approved files and does not count it twice.

## Disclosure

DecisionRobust was not used for training, tuning, prompt selection, or checkpoint selection. The full pretraining/SFT corpus inventory is private and not publicly disclosed, so overlap with underlying public source benchmarks cannot be ruled out.

[Native submitted outputs](https://github.com/Yifan-Lan/DecisionRobust/tree/main/submissions/entries/visionjev-v0-2-9b) · [Model details](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/model_details.json) · [Scenario/source breakdowns](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/community_20261206_by_group.json).
