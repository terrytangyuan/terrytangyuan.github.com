---
layout:     post
title:      "Running NVIDIA Flora up to 8.6x faster at BF16 quality on AMD MI355X and NVIDIA B300"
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

* **On 1× AMD Instinct MI355X:** [TensorScale](https://tensorscale.io/) decodes **6.2x to 7.2x faster** than stock [vLLM](https://docs.vllm.ai/en/latest/) in BF16 and reaches **984.5 episodes per minute** on the standard pipeline, **8.6x** the default setup.
* **On 1× NVIDIA B300:** TensorScale decodes **3.9x to 6.9x faster** than stock vLLM in BF16 and reaches **1,035.8 episodes per minute** on the standard pipeline, **5.6x** the default setup.
* **BF16-level quality across all three models:** Using TensorScale's post-training framework alongside our runtime (detailed below on MI355X), the served models match stock BF16 on **[RoboRewardBench](https://arxiv.org/abs/2610.31779)** (**96.0% exact / 100.0% within-1** agreement on logprob scoring and **98.0% within-1** with written rationales) and on **[WGO-Bench](https://arxiv.org/abs/2610.31779)** (**95.1% `F1@0.5`** / **92.1% `mIoU`** parity on `TempSeg-9B` and **94.8% `ROUGE-L`** parity on `Captioner-27B`). On B300, our pipeline likewise holds **98.0% within-1** reward agreement and **92.8% `F1@0.5`** / **95.6% `ROUGE-L`** WGO-Bench parity.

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
* **Baseline:** stock vLLM 0.34.0 on single GPU in BF16 using the exact same videos and prompts
* **TensorScale:** we applied the TensorScale stack—optimized kernels, runtime, and infrastructure—running the full three-model Flora pipeline on a single GPU
* **Metrics:** time to first token (TTFT at batch size 1) and decode time per output token (TPOT at batch size 1) measured from the same served configuration, plus full three-model pipeline throughput in episodes per minute at single-GPU peak load (batch 32 to 64, running `1T+1C+1R` in BF16 vs. stage-balanced `1T+2C+2R` co-resident replicas enabled by TensorScale's smaller memory footprint)
* **Quality:** RoboRewardBench and WGO-Bench, evaluated directly against stock BF16

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Model / Pipeline Metric (1 GPU, <code>TP=1</code>)</th><th class="right">MI355X Default vLLM</th><th class="right">MI355X TensorScale</th><th class="right">MI355X Speedup</th><th class="right split">B300 Default vLLM</th><th class="right">B300 TensorScale</th><th class="right">B300 Speedup</th></tr></thead><tbody><tr><td><strong>Flora-TempSeg (9B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">42.4 ms</td><td class="num ts"><strong>24.9 ms</strong></td><td class="num"><strong>1.7x</strong></td><td class="num ref split">30.2 ms</td><td class="num ts"><strong>24.6 ms</strong></td><td class="num"><strong>1.2x</strong></td></tr><tr><td><strong>Flora-TempSeg (9B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>6.58 ms <span class="sub">(152 tok/s)</span></span></td><td class="num ts"><strong>1.06 ms <span class="sub">(943 tok/s)</span></strong></td><td class="num"><strong>6.2x</strong></td><td class="num ref split"><span>3.59 ms <span class="sub">(279 tok/s)</span></span></td><td class="num ts"><strong>0.91 ms <span class="sub">(1,097 tok/s)</span></strong></td><td class="num"><strong>3.9x</strong></td></tr><tr><td><strong>Flora-Captioner (27B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">69.2 ms</td><td class="num ts"><strong>36.5 ms</strong></td><td class="num"><strong>1.9x</strong></td><td class="num ref split">43.9 ms</td><td class="num ts"><strong>31.6 ms</strong></td><td class="num"><strong>1.4x</strong></td></tr><tr><td><strong>Flora-Captioner (27B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>14.65 ms <span class="sub">(68 tok/s)</span></span></td><td class="num ts"><strong>2.02 ms <span class="sub">(495 tok/s)</span></strong></td><td class="num"><strong>7.2x</strong></td><td class="num ref split"><span>9.81 ms <span class="sub">(102 tok/s)</span></span></td><td class="num ts"><strong>1.71 ms <span class="sub">(586 tok/s)</span></strong></td><td class="num"><strong>5.7x</strong></td></tr><tr><td><strong>Flora-Rewarder (27B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">75.8 ms</td><td class="num ts"><strong>40.0 ms</strong></td><td class="num"><strong>1.9x</strong></td><td class="num ref split">54.4 ms</td><td class="num ts"><strong>31.3 ms</strong></td><td class="num"><strong>1.7x</strong></td></tr><tr><td><strong>Flora-Rewarder (27B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>15.51 ms <span class="sub">(64 tok/s)</span></span></td><td class="num ts"><strong>2.43 ms <span class="sub">(411 tok/s)</span></strong></td><td class="num"><strong>6.4x</strong></td><td class="num ref split"><span>10.09 ms <span class="sub">(99 tok/s)</span></span></td><td class="num ts"><strong>1.47 ms <span class="sub">(678 tok/s)</span></strong></td><td class="num"><strong>6.9x</strong></td></tr><tr><td><strong>Full 3-Model Pipeline</strong> — Peak Throughput (<code>224×224</code>, <code>B=32–64</code>)</td><td class="num ref"><span>~115 ep/min <span class="sub">(~6,900/hr)</span></span></td><td class="num ts"><strong>984.5 ep/min <span class="sub">(~59,100/hr)</span></strong></td><td class="num"><strong>8.6x</strong></td><td class="num ref split"><span>~185 ep/min <span class="sub">(~11,100/hr)</span></span></td><td class="num ts"><strong>1,035.8 ep/min <span class="sub">(~62,100/hr)</span></strong></td><td class="num"><strong>5.6x</strong></td></tr></tbody></table></div>

Across all three models, B300 achieves the lowest absolute single-stream latency (`0.91 ms`, `1.71 ms`, and `1.47 ms` per token) and reaches **1,035.8 episodes/min** (`~62,100/hr`) on standard `224×224` robot clips (**359.9 episodes/min**, or `~21,600/hr`, **4.2x** vs. `~86 ep/min` default vLLM when streaming unresized `640×480` raw video), while MI355X achieves **6.2x–7.2x** decode speedups over stock ROCm vLLM and **984.5 episodes/min** (`~59,100/hr`, **8.6x**) on a single 288 GB GPU—where TensorScale's smaller memory footprint unlocks stage-balanced `1T+2C+2R` co-residency instead of `1T+1C+1R` in BF16. At a single-episode concurrency of 1, an entire video episode completes end-to-end segmentation, captioning, and reward scoring in **0.29 s** (`0.45 s` unresized) on B300 and **0.39 s** on MI355X.

## Orchestrating Flora batch jobs

The peak throughput numbers above benchmark short, pre-cropped `224×224` clips in memory. In production, labeling a team's footage means running an asynchronous batch service across multi-minute, high-resolution untrimmed recordings—each spanning dozens of sliding windows along with end-to-end video fetching, decoding, and storage I/O. There, a new job takes about 13 minutes to return its first result, mostly GPU provisioning and model loading, which can be longer than labeling a small batch. Our infrastructure orchestration cuts that startup tax and keeps each GPU saturated. In end-to-end batch job benchmarks on a single B300:

* **Warm job reuse.** A job that finishes a batch picks up the same team's next Flora batch with its models still loaded. The next batch returned its first result in under 1.5 minutes instead of about 13.
* **Faster cold starts.** Models load in parallel, and the first stage starts processing while downstream weights are still copying. Model startup fell 36%, from 338 to 216 seconds.
* **More videos in flight.** Running 16 videos at once per job instead of 4 keeps every stage busy. Job-level throughput rose 2.3x, from 263 to 597 videos per GPU-hour.

## Did quality hold up?

In robot learning, throughput means nothing if the labels degrade: noisy action boundaries split grasps mid-motion, imprecise captions corrupt language conditioning, and miscalibrated rewards poison policy filtering or RL fine-tuning. To preserve `BF16`-level label fidelity at single-GPU peak throughput without adding serving overhead, we aligned the served Flora models directly against stock `BF16` using **TensorScale's post-training framework**, which exports directly into our serving runtime. All quality tables below compare our post-trained MI355X pipeline head-to-head against stock vLLM `BF16` references on the exact same videos and prompts across NVIDIA's two evaluation suites—**RoboRewardBench** and **WGO-Bench** (on NVIDIA B300, our pipeline similarly preserves **98.0% within-1** reward agreement and **92.8% `F1@0.5`** / **95.6% `ROUGE-L`** WGO-Bench parity).

### 1. Reward scoring accuracy: RoboRewardBench (`Flora-Rewarder-27B`)

We evaluated `Flora-Rewarder-27B` across **100 human-verified robot manipulation trajectories** spanning discrete progress scores `1` through `5`, measuring error against ground-truth human labels (`MAE × 100`, lower is better), rank correlation (`Spearman ρ`), accuracy, and direct prediction agreement against `BF16`:

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Configuration (100 Test Episodes)</th><th class="right">Expected <span class="nw"><code>MAE × 100</code> ↓</span></th><th class="right">Discrete <span class="nw"><code>MAE × 100</code> ↓</span></th><th class="right">Exact <span class="nw">Match ↑</span></th><th class="right"><span class="nw">Within-1</span> <span class="nw">Acc ↑</span></th><th class="right">Spearman <span class="nw"><code>ρ</code> ↑</span></th><th class="right">Direct Agreement vs. <code>BF16</code></th></tr></thead><tbody><tr class="ref"><td><strong><code>BF16</code> Reference</strong> (Logprobs)</td><td class="num">44.21</td><td class="num">44.00</td><td class="num">71.0%</td><td class="num">89.0%</td><td class="num">0.8388</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong>TensorScale</strong> (Logprobs)</td><td class="num"><strong>42.93</strong></td><td class="num"><strong>44.00</strong></td><td class="num"><strong>71.0%</strong></td><td class="num"><strong>89.0%</strong></td><td class="num"><strong>0.8407</strong></td><td class="num"><strong>96.0% Exact / 100.0% Within-1</strong></td></tr><tr class="ref"><td><strong><code>BF16</code> Reference</strong> (With Rationale)</td><td class="num">46.33</td><td class="num">46.00</td><td class="num">67.0%</td><td class="num">90.0%</td><td class="num">0.8243</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong>TensorScale</strong> (With Rationale)</td><td class="num">46.80</td><td class="num"><strong>45.00</strong></td><td class="num"><strong>68.0%</strong></td><td class="num"><strong>90.0%</strong></td><td class="num">0.8203</td><td class="num"><strong>89.0% Exact / 98.0% Within-1</strong></td></tr></tbody></table></div>

Key takeaways on reward quality:

* **Statistically on par with `BF16` in both scoring modes.** On logprob scoring, TensorScale matches `BF16` on discrete `MAE × 100` (`44.00`), exact match (`71.0%`), and within-1 accuracy (`89.0%`), while lowering expected `MAE × 100` to **`42.93`** (vs. `44.21`) and tracking rank correlation (`0.8407` vs. `0.8388` `Spearman ρ`). With a written rationale, TensorScale matches `BF16` within evaluation noise (`45.00` vs. `46.00` discrete `MAE × 100`, `68.0%` vs. `67.0%` exact match, and `90.0%` within-1 accuracy).
* **98%–100% within-1 agreement directly against `BF16`:** Episode by episode on the exact same trajectories, **`100.0%`** of logprob scores (`96.0%` exact, mean expected shift `ΔE = 0.074` on a 5-point scale) and **`98.0%`** of written-rationale scores (`89.0%` exact) land within `±1` point of the `BF16` reference.
* **100% structured parse validity:** Across dense `0.5 s` quality-digit scoring (`32` intervals per clip) and structured JSON reward scoring, parse validity remains **100.0%**.

### 2. Temporal action segmentation & captioning: WGO-Bench (`TempSeg-9B` + `Captioner-27B`)

We also evaluated **25 multi-minute untrimmed manipulation episodes** on **WGO-Bench**, testing sliding-window temporal boundary detection (`Flora-TempSeg-9B`) and atomic subtask captioning (`Flora-Captioner-27B` across **261 gold action intervals**):

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Stage &amp; Configuration</th><th class="right">Gold <span class="nw"><code>mIoU</code> ↑</span></th><th class="right">Gold <span class="nw"><code>F1@0.3</code> ↑</span></th><th class="right">Gold <span class="nw"><code>F1@0.5</code> ↑</span></th><th class="right">Caption <span class="nw"><code>ROUGE-L</code> ↑</span></th><th class="right">Caption <span class="nw"><code>Token F1</code> ↑</span></th><th class="right">Parity vs. <code>BF16</code></th></tr></thead><tbody><tr class="ref"><td><strong><code>Flora-TempSeg (9B)</code> — <code>BF16</code> Reference</strong> (25 episodes)</td><td class="num">55.88%</td><td class="num">66.28%</td><td class="num">55.70%</td><td class="num">—</td><td class="num">—</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong><code>Flora-TempSeg (9B)</code> — TensorScale</strong> (25 episodes)</td><td class="num"><strong>55.88%</strong></td><td class="num"><strong>66.31%</strong></td><td class="num"><strong>55.60%</strong></td><td class="num">—</td><td class="num">—</td><td class="num"><strong>92.1% <code>mIoU</code> / 95.1% <code>F1@0.5</code> parity</strong></td></tr><tr class="ref"><td><strong><code>Flora-Captioner (27B)</code> — <code>BF16</code> Reference</strong> (261 segments)</td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num">26.67%</td><td class="num">29.05%</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong><code>Flora-Captioner (27B)</code> — TensorScale</strong> (261 segments)</td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num"><strong>27.28%</strong></td><td class="num"><strong>29.66%</strong></td><td class="num"><strong>94.8% <code>ROUGE-L</code> parity</strong></td></tr></tbody></table></div>

Across all 25 episodes and 261 subtask segments, TensorScale tracks the `BF16` reference closely on both ground-truth accuracy and direct prediction parity: `Flora-TempSeg (9B)` matches `BF16` at **`55.88%` `mIoU`** and **`66.31%` `F1@0.3`** (**`92.1%` `mIoU` / `95.1%` `F1@0.5` parity**), and `Flora-Captioner (27B)` reaches **`27.28%` `ROUGE-L`** and **`29.66%` `Token F1`** (`+0.61` points above `BF16`, with **`94.8%` `ROUGE-L` parity** and **`76.6%` exact-string match**). Because TensorScale's post-training framework exports directly into our serving runtime with zero extra inference cost, teams get `BF16`-grade segments, captions, and rewards at full single-GPU pipeline speed.

## About Flora and its license

Flora was created by NVIDIA and is released under the [Apache License 2.0](https://github.com/NVlabs/Flora/blob/main/LICENSE). Thanks to the NVIDIA team for releasing it.

## What's next

If you're labeling robot footage or running other video understanding workloads at scale, we can benchmark your models on TensorScale's engine and show you the speedup on your own data. [Tell us about your workload](https://tensorscale.io/#contact) and we'll set up a benchmark.

<style>
.post-container .table-scroll { margin: 30px 0; overflow-x: auto; -webkit-overflow-scrolling: touch; border: 1px solid var(--border-color); border-radius: 8px; }
.post-container .data-table { width: 100%; border-collapse: collapse; font-size: 13.5px; line-height: 1.4; font-variant-numeric: tabular-nums; }
.post-container .data-table th,
.post-container .data-table td { padding: 10px 12px; border-bottom: 1px solid var(--border-color); vertical-align: top; text-align: left; }
.post-container .data-table tbody tr:last-child td { border-bottom: 0; }
.post-container .data-table thead th { background: var(--bg-secondary); color: var(--text-secondary); font-size: 12px; font-weight: 600; vertical-align: bottom; border-bottom: 2px solid var(--border-color); }
.post-container .data-table code { font-size: 90%; padding: 0; color: inherit; background: none; white-space: nowrap; }
.post-container .data-table .nw,
.post-container .data-table td.num { white-space: nowrap; }
.post-container .data-table th.right,
.post-container .data-table td.num { text-align: right; }
.post-container .data-table th:first-child,
.post-container .data-table td:first-child { min-width: 13rem; position: sticky; left: 0; z-index: 1; background: var(--bg-primary); }
.post-container .data-table thead th:first-child { background: var(--bg-secondary); }
.post-container .data-table .sub { display: block; margin-top: 2px; font-size: 11.5px; font-weight: 400; color: var(--text-muted); }
.post-container .data-table .split { border-left: 1px solid var(--border-color); }
.post-container .data-table tr.gpu th { position: static; padding: 14px 12px 6px; background: transparent; color: var(--brand-primary); font-size: 11.5px; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; }
.post-container .data-table tr.ref td,
.post-container .data-table td.ref { color: var(--text-secondary); }
.post-container .data-table tr.ts td,
.post-container .data-table td.ts { background: color-mix(in srgb, var(--brand-primary) 7%, var(--bg-primary)); }
.post-container .data-table td.best,
.post-container .data-table td.best strong { color: var(--brand-primary); font-weight: 700; }
.post-container .data-table tbody tr:hover td { background: color-mix(in srgb, var(--brand-primary) 12%, var(--bg-primary)); }
@media (max-width: 600px) {
  .post-container .data-table th:first-child,
  .post-container .data-table td:first-child { min-width: 9.5rem; }
}
@media (min-width: 1200px) {
  .post-container .table-scroll { width: min(1100px, calc(100vw - 80px)); position: relative; left: 50%; transform: translateX(-50%); }
}
</style>
