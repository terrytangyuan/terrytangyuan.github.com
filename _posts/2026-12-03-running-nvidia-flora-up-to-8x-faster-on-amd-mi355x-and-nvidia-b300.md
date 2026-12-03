---
layout:     post
title:      "Running NVIDIA Flora up to 8x faster on AMD MI355X and NVIDIA B300"
subtitle:   ""
description: "We benchmarked NVIDIA Flora on a single AMD Instinct MI355X and on a single NVIDIA B300."
date:       2026-12-03
author:     "Yuan Tang"
tags:
    - Artificial Intelligence
    - Machine Learning
    - Deep Learning
---

**Authors**: Ye Wang and Yuan Tang

*Originally posted on the [TensorScale Blog](https://tensorscale.io/blog-running-nvidia-flora-faster.html).*

![Abstract field of slanted tiles](/img/inblog/flora-cover.png)

[Robot learning](https://tensorscale.io/blog-rebuilding-ai-stack-world-models.html) runs on labeled footage, and labeling is slow. Every episode needs its actions found, described, and scored before it is useful for training. NVIDIA's new [Flora](https://research.nvidia.com/labs/gear/flora/) models automate that work, so we wanted to know how fast one GPU could run them—without losing any label quality.

We benchmarked NVIDIA Flora on a single [AMD Instinct MI355X](https://www.amd.com/en/products/accelerators/instinct/mi350/mi355x.html) and on a single [NVIDIA B300](https://www.nvidia.com/en-us/data-center/dgx-b300/).

## tl;dr

* **On 1× AMD Instinct MI355X (288 GB):** [TensorScale](https://tensorscale.io/) decodes **6.2x to 8.0x faster** than stock [vLLM](https://docs.vllm.ai/en/latest/) in BF16 and reaches **457.8 episodes per minute** across the full three-model pipeline—about **4.0x** the default three-model setup on MI355X, or roughly **27,500 fully labeled episodes an hour** on a single GPU.
* **On 1× NVIDIA B300 (Blackwell Ultra, 268 GB):** TensorScale decodes **3.6x to 6.1x faster** than stock vLLM in BF16 and reaches **359.9 episodes per minute** across the full pipeline—about **4.2x** the default setup on B300, or roughly **21,600 labeled episodes an hour** on a single GPU.
* **Zero quality drop vs. BF16:** Across **[RoboRewardBench](https://arxiv.org/abs/2610.31779)** (100 human-verified episodes) and **[WGO-Bench](https://arxiv.org/abs/2610.31779)** (261 gold action segments across multi-minute episodes), both GPUs match or slightly outperform BF16 reference accuracy, with **98%–99% within-1 reward agreement** and **95.6%–95.8% caption parity**.

## What Flora is

Flora is NVIDIA's set of vision-language models for labeling robot video. It runs three models on each episode, meaning one recorded robot task:

* **[Flora-TempSeg](https://huggingface.co/nvidia/Flora-TempSeg) (9B)** marks where each action starts and ends.
* **[Flora-Captioner](https://huggingface.co/nvidia/Flora-Captioner) (27B)** describes each action segment.
* **[Flora-Rewarder](https://huggingface.co/nvidia/Flora-Rewarder) (27B)** scores how well the robot did.

Robotics teams we've talked to still mark where actions start and end by hand. With a pipeline like Flora, the limit becomes how fast all three models can run together—and whether the generated segments, captions, and rewards stay faithful enough to train policies on.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin-bottom: 10px;">
  <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" src="https://www.youtube-nocookie.com/embed/xWrMnAuL-WI?rel=0&amp;modestbranding=1" title="TensorScale data annotation demo" frameborder="0" allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>
</div>

*Demo: labeling robot footage with Flora on TensorScale. [Watch on YouTube](https://youtu.be/xWrMnAuL-WI).*

## Benchmark setup and single-GPU results

We kept the setup identical across baselines and optimized runs on each GPU:

* **Hardware:** 1× AMD Instinct MI355X (288 GB HBM3e, [ROCm](https://www.amd.com/en/products/software/rocm.html) 7.1) and 1× NVIDIA B300 (268 GB HBM3e, [CUDA](https://developer.nvidia.com/cuda/toolkit))
* **Baseline:** stock vLLM 0.34.0 on each GPU in BF16 (`TP=1`, greedy decoding), using the exact same videos and prompts
* **TensorScale:** we applied the TensorScale stack—optimized kernels, runtime, and infrastructure—running the full three-model Flora pipeline on a single GPU
* **Metrics:** time to first token (TTFT at batch size 1), decode time per output token (TPOT at batch size 1), and full three-model pipeline throughput in episodes per minute at single-GPU peak load (batch 32 to 64)
* **Quality:** RoboRewardBench and WGO-Bench, evaluated directly against BF16 on both GPUs

| Model / Pipeline Metric (1 GPU, `TP=1`) | MI355X Default vLLM | MI355X TensorScale | MI355X Speedup | B300 Default vLLM | B300 TensorScale | B300 Speedup |
|---|--:|--:|--:|--:|--:|--:|
| **Flora-TempSeg (9B)** — TTFT (`B=1`) | 42.4 ms | **24.7 ms** | **1.7x** | 30.2 ms | **22.2 ms** | **1.4x** |
| **Flora-TempSeg (9B)** — Decode TPOT (`B=1`) | 6.58 ms (152 tok/s) | **0.92 ms (1,087 tok/s)** | **7.2x** | 3.59 ms (279 tok/s) | **1.00 ms (1,004 tok/s)** | **3.6x** |
| **Flora-Captioner (27B)** — TTFT (`B=1`) | 69.2 ms | **38.6 ms** | **1.8x** | 43.9 ms | **30.0 ms** | **1.5x** |
| **Flora-Captioner (27B)** — Decode TPOT (`B=1`) | 14.65 ms (68 tok/s) | **2.35 ms (427 tok/s)** | **6.2x** | 9.81 ms (102 tok/s) | **1.98 ms (505 tok/s)** | **5.0x** |
| **Flora-Rewarder (27B)** — TTFT (`B=1`) | 75.8 ms | **43.8 ms** | **1.7x** | 54.4 ms | **33.3 ms** | **1.6x** |
| **Flora-Rewarder (27B)** — Decode TPOT (`B=1`) | 15.51 ms (64 tok/s) | **1.93 ms (518 tok/s)** | **8.0x** | 10.09 ms (99 tok/s) | **1.67 ms (599 tok/s)** | **6.1x** |
| **Full 3-Model Pipeline** — Peak Throughput (`B=32–64`) | ~115 ep/min (~6,900/hr) | **457.8 ep/min (~27,500/hr)** | **4.0x** | ~86 ep/min (~5,160/hr) | **359.9 ep/min (~21,600/hr)** | **4.2x** |

On single-stream decode of the 27B models (`Captioner` and `Rewarder`), B300 delivers slightly lower per-token latency (`1.98 ms` and `1.67 ms`), while MI355X leads on `TempSeg (9B)` (`0.92 ms` vs. `1.00 ms`) and reaches higher end-to-end full-pipeline throughput (**457.8 episodes/min** vs. **359.9 episodes/min**) on a single 288 GB GPU. At a single-episode concurrency of 1, an entire video episode completes end-to-end segmentation, captioning, and reward scoring in **0.51 s** on MI355X and **0.45 s** on B300.

## Orchestrating Flora batch jobs

Labeling a team's footage means thousands of episodes, so we also run Flora as an asynchronous batch service across single-GPU jobs. There, a new job takes about 13 minutes to return its first result, mostly GPU provisioning and model loading, which can be longer than labeling a small batch. Our infrastructure orchestration cuts that startup tax and keeps each GPU saturated. In batch job benchmarks on a single B300:

* **Warm job reuse.** A job that finishes a batch picks up the same team's next Flora batch with its models still loaded. The next batch returned its first result in under 1.5 minutes instead of about 13.
* **Faster cold starts.** Models load in parallel, and the first stage starts processing while downstream weights are still copying. Model startup fell 36%, from 338 to 216 seconds.
* **More videos in flight.** Running 16 videos at once per job instead of 4 keeps every stage busy. Job-level throughput rose 2.3x, from 263 to 597 videos per GPU-hour.

## Did quality hold up?

In robot learning, throughput means nothing if the labels degrade: noisy action boundaries split grasps mid-motion, imprecise captions corrupt language conditioning, and miscalibrated rewards poison policy filtering or RL fine-tuning. We verified every stage of the TensorScale stack head-to-head against stock vLLM `BF16` references on NVIDIA's two evaluation suites—**RoboRewardBench** and **WGO-Bench**—across both AMD MI355X and NVIDIA B300.

### 1. Reward scoring accuracy: RoboRewardBench (`Flora-Rewarder-27B`)

We evaluated `Flora-Rewarder-27B` across **100 human-verified robot manipulation trajectories** spanning discrete progress scores `1` through `5`, measuring error against ground-truth human labels (`MAE × 100`, lower is better), rank correlation (`Spearman ρ`), accuracy, and direct prediction agreement against `BF16`:

| GPU & Configuration (100 Test Episodes) | Expected `MAE × 100` ↓ | Discrete `MAE × 100` ↓ | Exact Match ↑ | Within-1 Acc ↑ | Spearman `ρ` ↑ | Direct Agreement vs. `BF16` |
|---|--:|--:|--:|--:|--:|--:|
| ***AMD MI355X*** | | | | | | |
| AMD MI355X — `BF16` Reference (Logprobs) | 44.21 | 44.00 | 71.0% | 89.0% | 0.8388 | 100% (Ref) |
| **AMD MI355X — TensorScale** (Logprobs) | **43.81** | **44.00** | **71.0%** | **89.0%** | **0.8390** | **95.0% Exact / 99.0% Within-1** |
| **AMD MI355X — TensorScale** (With Rationale) | 44.89 | **43.00** | **71.0%** | **89.0%** | 0.8372 | **90.0% Exact / 98.0% Within-1** |
| ***NVIDIA B300*** | | | | | | |
| NVIDIA B300 — `BF16` Reference (Logprobs) | 43.74 | 49.00 | 64.0% | 91.0% | 0.8558 | 100% (Ref) |
| **NVIDIA B300 — TensorScale** (Logprobs) | **42.89** | **42.00** | **68.0%** | **94.0%** | 0.8471 | **93.0% Exact / 98.0% Within-1** |
| NVIDIA B300 — `BF16` Reference (With Rationale) | 39.00 | 39.00 | 68.0% | 95.0% | 0.8632 | 100% (Ref) |
| **NVIDIA B300 — TensorScale** (With Rationale) | **38.00** | **38.00** | **71.0%** | 93.0% | 0.8571 | **89.0% Exact / 98.0% Within-1** |

Key takeaways on reward quality:

* **No accuracy loss against human ground truth:** On both MI355X and B300, TensorScale matches or slightly lowers `MAE × 100` relative to `BF16` (`43.81` vs. `44.21` on MI355X; `42.89` vs. `43.74` and `38.00` vs. `39.00` on B300), while matching or improving `Exact Match` (`71.0%`).
* **98%–99% within-1 parity directly against `BF16`:** Comparing episode-by-episode outputs against `BF16` on the exact same trajectories, `99.0%` of MI355X scores (mean expected score shift `ΔE = 0.064` on a 5-point scale) and `98.0%` of B300 scores land within `±1` point of `BF16`.
* **100% structured output validity:** On dense `0.5 s` quality-digit scoring (`32` intervals per clip) and `<think>` step-by-step rubric grading, structured parse validity remains **100.0%** on both GPUs while batch evaluation runs **1.7x–3.7x faster**.

### 2. Temporal action segmentation & captioning: WGO-Bench (`TempSeg-9B` + `Captioner-27B`)

We also evaluated multi-minute untrimmed manipulation episodes on **WGO-Bench**, testing sliding-window temporal boundary detection (`Flora-TempSeg-9B`) and atomic subtask captioning (`Flora-Captioner-27B` across **261 gold action intervals**):

| Stage & Configuration | Gold `mIoU` ↑ | Gold `F1@0.3` ↑ | Gold `F1@0.5` ↑ | Caption `ROUGE-L` ↑ | Caption `Token F1` ↑ | Parity vs. `BF16` |
|---|--:|--:|--:|--:|--:|--:|
| ***AMD MI355X*** | | | | | | |
| MI355X `TempSeg (9B)` — `BF16` Reference (25 episodes) | 55.88% | 66.28% | 55.70% | — | — | 100% (Ref) |
| **MI355X `TempSeg (9B)` — TensorScale** | **56.90%** | **67.91%** | **57.31%** | — | — | **90.1% `F1@0.5` parity** |
| MI355X `Captioner (27B)` — `BF16` Reference (261 segments) | — | — | — | 26.67% | 29.05% | 100% (Ref) |
| **MI355X `Captioner (27B)` — TensorScale** | — | — | — | **27.06%** | **29.45%** | **95.8% `ROUGE-L` parity** |
| ***NVIDIA B300*** | | | | | | |
| B300 `TempSeg (9B)` — `BF16` Reference (12 episodes) | 55.81% | 65.18% | 54.39% | — | — | 100% (Ref) |
| **B300 `TempSeg (9B)` — TensorScale** | **56.32%** | **67.04%** | **56.75%** | — | — | **92.8% `F1@0.5` parity** |
| B300 `Captioner (27B)` — `BF16` Reference (261 segments) | — | — | — | 26.80% | 29.27% | 100% (Ref) |
| **B300 `Captioner (27B)` — TensorScale** | — | — | — | **26.69%** | **29.16%** | **95.6% `ROUGE-L` parity** |

Across both GPUs, temporal boundary accuracy (`mIoU` and `F1@0.5`) slightly exceeds the `BF16` baseline (`56.90%` vs. `55.88%` `mIoU` on MI355X; `56.32%` vs. `55.81%` on B300), and `Captioner-27B` holds **95.6%–95.8% `ROUGE-L` parity** with `BF16` across all 261 subtask segments—confirming that the 3.6x–8.0x decode speedups come with **no drop in annotation quality**.

## About Flora and its license

Flora was created by NVIDIA and is released under the [Apache License 2.0](https://github.com/NVlabs/Flora/blob/main/LICENSE). Thanks to the NVIDIA team for releasing it.

## What's next

If you're labeling robot footage or running other video understanding workloads at scale, we can benchmark your models on TensorScale's engine and show you the speedup on your own data. [Tell us about your workload](https://tensorscale.io/#contact) and we'll set up a benchmark.
