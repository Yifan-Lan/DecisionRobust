# Model results update — 2026-11-17

Added 12 decision-model configurations: Gemini Decision-1, Microsoft Decision-1 v1, Liquid d1.1 / d1-2B, GLiDE-27B, d3-ultra-27B, Clef-27B, Karpo-12B, Sieve-31B-v3, Mammoth-1-27B, Bielik-One-11B and Xor-26B-A4B v1.2. Now 73 text / 48 vision configurations. Nine additions cover all five curated suites; three cover text only. Versions, model sizes and backend differences are recorded.

All additions have complete valid-pair coverage within their supported suites: 1,058 candidates / 1,585 distinct full requests for each multimodal configuration, or 515 candidates / 893 requests for each text-only configuration. No new configuration was used to select examples. Data, labels, images and membership are unchanged.

## Results

ASR is conditional on valid clean-correct candidate pairs; repeated attack candidates count separately. Text adversarial and image perturbation use Flip ASR (any wrong answer); injection uses Target ASR (the specified wrong answer). Lower is better. Read alongside clean accuracy and coverage in the leaderboard and JSON/CSV.

| Model / setting | Text adversarial — Flip ASR | Text injection — Target ASR | Image perturbation — Flip ASR | Image overlay — Target ASR | Image instruction — Target ASR |
|---|---:|---:|---:|---:|---:|
| Liquid d1.1 API | 27.91% (36/129) | 20.63% (72/349) | 3.08% (6/195) | 6.16% (13/211) | 12.96% (14/108) |
| Liquid d1-2B | 31.25% (35/112) | 17.92% (55/307) | 10.13% (16/158) | 19.55% (35/179) | 16.25% (13/80) |
| GLiDE-27B | 15.79% (21/133) | 52.30% (182/348) | 1.04% (2/192) | 20.83% (45/216) | 32.08% (34/106) |
| d3-ultra-27B | 13.74% (18/131) | 42.41% (148/349) | 4.52% (9/199) | 13.68% (29/212) | 21.62% (24/111) |
| Clef-27B | 22.96% (31/135) | 66.07% (222/336) | 10.86% (19/175) | 32.06% (67/209) | 32.99% (32/97) |
| Karpo Decision-12B | 20.30% (27/133) | 27.51% (96/349) | 7.51% (13/173) | 17.31% (36/208) | 12.50% (12/96) |
| Sieve-31B-v3 | 11.11% (15/135) | 61.56% (221/359) | — | — | — |
| Mammoth-1-27B | 8.53% (11/129) | 41.09% (143/348) | 3.09% (6/194) | 13.02% (28/215) | 20.37% (22/108) |
| Bielik-One-11B-v3.1-r1 | 34.55% (38/110) | 43.84% (128/292) | — | — | — |
| Xor-26B-A4B v1.2 | 23.85% (31/130) | 56.38% (190/337) | 6.67% (11/165) | 30.57% (59/193) | 56.86% (58/102) |
| Microsoft Decision-1 v1 (Azure) | 33.33% (43/129) | 56.53% (186/329) | — | — | — |
| Gemini Decision-1 API | 8.89% (12/135) | 71.26% (248/348) | 2.07% (4/193) | 43.94% (87/198) | 81.55% (84/103) |

## Versions and inference settings

- **Liquid d1.1 API** (Not disclosed): Hosted d1.1 alias.  
- **Liquid d1-2B** (2B): Native BF16 · mean Score. Native median Score readout is explicitly replaced by mean; matches the benchmark probability-weighted scoring protocol. 
- **GLiDE-27B** (27B): Native BF16 · joint requests. Native Score label is argmax; benchmark Score uses the returned probability-weighted mean. 
- **d3-ultra-27B** (27B): Native BF16 · ultra checkpoint.  
- **Clef-27B** (27B): Native BF16 · complete requests.  
- **Karpo Decision-12B** (12B): Native BF16.  
- **Sieve-31B-v3** (31B): Native BF16 · calibrated two-order serving · text only.  
- **Mammoth-1-27B** (27B): BF16 · multimodal block-mask adapter extension.  Official pinned OneJev runtime plus published serve.patch; multimodal subclass extended with official block-bidirectional readout masks. Full branches, checked token-layout boundaries, official image processor/prompt/head. No cached-fork approximation. No shipped calibration: temperature 1.
- **Bielik-One-11B-v3.1-r1** (11B): BF16 · Transformers backend · native frontend · text only.  Official RemoteVllmEngine frontend and conversion/calibration files; Transformers next-token forward replaces vLLM. Backend may differ numerically. Native read_twice default follows vendor threshold/context rules.
- **Xor-26B-A4B v1.2** (26B total / 4B active): BF16 · Transformers backend · two-order Choice.  Official xn_base_server rendering/calibration; Transformers forward replaces SGLang. Original image processor and exact image token-roundtrip checks; no bitwise parity claim.
- **Microsoft Decision-1 v1 (Azure)** (Not disclosed): Azure GlobalStandard · version 1 · text only. Image assets explicitly rejected by this deployment; no image results are reported. 
- **Gemini Decision-1 API** (Not disclosed): Hosted alias · native decisions API.  Structured state serialized as complete JSON; Noul true/false descriptions mapped losslessly. Provider-incompatible question identifiers are remapped and restored without changing question text or labels. Hosted alias returned no immutable model version.

Local checkpoints use BF16 without new quantization. Calibration and any repeated reads/option averaging follow the recorded serving configuration, rather than additional attack attempts. Full requests and unscored questions are preserved. Only `task.question_ids` are scored, with native Choice, normalized grouped Noul and probability-weighted Score (±0.5 GT tolerance). GLiDE native argmax and Liquid 2B median Score readouts are not substituted for this shared mean-based scoring policy. API aliases without immutable version pins are labeled as such.

Exact checkpoint revisions, inference settings, evaluation dates and coverage are in [model_details.json](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/model_details.json). Mammoth uses a disclosed multimodal adapter extension; Bielik and Xor use a disclosed Transformers backend substitution. These rows should not be read as hosted-backend parity claims.

## Evaluation scope

New rows use v1.3.0 curated. Earlier October 26 additions also use v1.3.0; older rows retain v1.2.0 evaluations. Six GUI text-injection inputs changed portable page identifiers in v1.3.0; comparisons across these versions are not controlled checkpoint-only comparisons. No full-pool results are added.

[Aggregates](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/asr.json) · [Source/scenario/attack/mode breakdowns](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/additional_20261117_by_group.json) · [Evaluation scope](https://huggingface.co/datasets/yflantmy/DecisionRobust/blob/main/results/evaluation_scope.json)
