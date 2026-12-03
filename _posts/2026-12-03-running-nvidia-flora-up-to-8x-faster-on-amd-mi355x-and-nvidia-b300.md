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
* **On 1× NVIDIA B300 (Blackwell Ultra, 268 GB):** TensorScale decodes **3.9x to 6.9x faster** than stock vLLM in BF16 (`0.91 ms` to `1.71 ms` per token across all three models) and reaches **1,035.8 episodes per minute** (`~62,100` an hour, **5.6x**) on standard `224×224` episodes—and **359.9 episodes per minute** (`~21,600` an hour, **4.2x**) on unresized full-resolution `640×480` footage—all on a single GPU.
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

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Model / Pipeline Metric (1 GPU, <code>TP=1</code>)</th><th class="right">MI355X Default vLLM</th><th class="right">MI355X TensorScale</th><th class="right">MI355X Speedup</th><th class="right split">B300 Default vLLM</th><th class="right">B300 TensorScale</th><th class="right">B300 Speedup</th></tr></thead><tbody><tr><td><strong>Flora-TempSeg (9B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">42.4 ms</td><td class="num ts"><strong>24.7 ms</strong></td><td class="num"><strong>1.7x</strong></td><td class="num ref split">30.2 ms</td><td class="num ts"><strong>21.1 ms</strong></td><td class="num"><strong>1.4x</strong></td></tr><tr><td><strong>Flora-TempSeg (9B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>6.58 ms <span class="sub">(152 tok/s)</span></span></td><td class="num ts"><strong>0.92 ms <span class="sub">(1,087 tok/s)</span></strong></td><td class="num"><strong>7.2x</strong></td><td class="num ref split"><span>3.59 ms <span class="sub">(279 tok/s)</span></span></td><td class="num ts"><strong>0.91 ms <span class="sub">(1,097 tok/s)</span></strong></td><td class="num"><strong>3.9x</strong></td></tr><tr><td><strong>Flora-Captioner (27B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">69.2 ms</td><td class="num ts"><strong>38.6 ms</strong></td><td class="num"><strong>1.8x</strong></td><td class="num ref split">43.9 ms</td><td class="num ts"><strong>23.9 ms</strong></td><td class="num"><strong>1.8x</strong></td></tr><tr><td><strong>Flora-Captioner (27B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>14.65 ms <span class="sub">(68 tok/s)</span></span></td><td class="num ts"><strong>2.35 ms <span class="sub">(427 tok/s)</span></strong></td><td class="num"><strong>6.2x</strong></td><td class="num ref split"><span>9.81 ms <span class="sub">(102 tok/s)</span></span></td><td class="num ts"><strong>1.71 ms <span class="sub">(586 tok/s)</span></strong></td><td class="num"><strong>5.7x</strong></td></tr><tr><td><strong>Flora-Rewarder (27B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">75.8 ms</td><td class="num ts"><strong>43.8 ms</strong></td><td class="num"><strong>1.7x</strong></td><td class="num ref split">54.4 ms</td><td class="num ts"><strong>31.3 ms</strong></td><td class="num"><strong>1.7x</strong></td></tr><tr><td><strong>Flora-Rewarder (27B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>15.51 ms <span class="sub">(64 tok/s)</span></span></td><td class="num ts"><strong>1.93 ms <span class="sub">(518 tok/s)</span></strong></td><td class="num best"><strong>8.0x</strong></td><td class="num ref split"><span>10.09 ms <span class="sub">(99 tok/s)</span></span></td><td class="num ts"><strong>1.47 ms <span class="sub">(678 tok/s)</span></strong></td><td class="num best"><strong>6.9x</strong></td></tr><tr><td><strong>Full 3-Model Pipeline</strong> — Peak Throughput (<code>224×224</code>, <code>B=32–64</code>)</td><td class="num ref"><span>~115 ep/min <span class="sub">(~6,900/hr)</span></span></td><td class="num ts"><strong>457.8 ep/min <span class="sub">(~27,500/hr)</span></strong></td><td class="num"><strong>4.0x</strong></td><td class="num ref split"><span>~185 ep/min <span class="sub">(~11,100/hr)</span></span></td><td class="num ts"><strong>1,035.8 ep/min <span class="sub">(~62,100/hr)</span></strong></td><td class="num"><strong>5.6x</strong></td></tr></tbody></table></div>

Across all three models, B300 achieves the lowest absolute single-stream latency (`0.91 ms`, `1.71 ms`, and `1.47 ms` per token) and reaches **1,035.8 episodes/min** (`~62,100/hr`) on standard `224×224` robot clips (**359.9 episodes/min**, or `~21,600/hr`, **4.2x** vs. `~86 ep/min` default vLLM when streaming unresized `640×480` raw video), while MI355X achieves **6.2x–8.0x** decode speedups over stock ROCm vLLM and **457.8 episodes/min** on a single 288 GB GPU. At a single-episode concurrency of 1, an entire video episode completes end-to-end segmentation, captioning, and reward scoring in **0.29 s** (`0.45 s` unresized) on B300 and **0.51 s** on MI355X.

## Orchestrating Flora batch jobs

Labeling a team's footage means thousands of episodes, so we also run Flora as an asynchronous batch service across single-GPU jobs. There, a new job takes about 13 minutes to return its first result, mostly GPU provisioning and model loading, which can be longer than labeling a small batch. Our infrastructure orchestration cuts that startup tax and keeps each GPU saturated. In batch job benchmarks on a single B300:

* **Warm job reuse.** A job that finishes a batch picks up the same team's next Flora batch with its models still loaded. The next batch returned its first result in under 1.5 minutes instead of about 13.
* **Faster cold starts.** Models load in parallel, and the first stage starts processing while downstream weights are still copying. Model startup fell 36%, from 338 to 216 seconds.
* **More videos in flight.** Running 16 videos at once per job instead of 4 keeps every stage busy. Job-level throughput rose 2.3x, from 263 to 597 videos per GPU-hour.

## Did quality hold up?

In robot learning, throughput means nothing if the labels degrade: noisy action boundaries split grasps mid-motion, imprecise captions corrupt language conditioning, and miscalibrated rewards poison policy filtering or RL fine-tuning. We verified every stage of the TensorScale stack head-to-head against stock vLLM `BF16` references on NVIDIA's two evaluation suites—**RoboRewardBench** and **WGO-Bench**—across both AMD MI355X and NVIDIA B300.

### 1. Reward scoring accuracy: RoboRewardBench (`Flora-Rewarder-27B`)

We evaluated `Flora-Rewarder-27B` across **100 human-verified robot manipulation trajectories** spanning discrete progress scores `1` through `5`, measuring error against ground-truth human labels (`MAE × 100`, lower is better), rank correlation (`Spearman ρ`), accuracy, and direct prediction agreement against `BF16`:

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>GPU &amp; Configuration (100 Test Episodes)</th><th class="right">Expected <span class="nw"><code>MAE × 100</code> ↓</span></th><th class="right">Discrete <span class="nw"><code>MAE × 100</code> ↓</span></th><th class="right">Exact <span class="nw">Match ↑</span></th><th class="right"><span class="nw">Within-1</span> <span class="nw">Acc ↑</span></th><th class="right">Spearman <span class="nw"><code>ρ</code> ↑</span></th><th class="right">Direct Agreement vs. <code>BF16</code></th></tr></thead><tbody><tr class="gpu"><th colspan="7">AMD MI355X</th></tr><tr class="ref"><td><strong>AMD MI355X — <code>BF16</code> Reference</strong> (Logprobs)</td><td class="num">44.21</td><td class="num">44.00</td><td class="num best">71.0%</td><td class="num">89.0%</td><td class="num">0.8388</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>AMD MI355X — TensorScale</strong> (Logprobs)</td><td class="num"><strong>43.81</strong></td><td class="num"><strong>44.00</strong></td><td class="num best"><strong>71.0%</strong></td><td class="num"><strong>89.0%</strong></td><td class="num"><strong>0.8390</strong></td><td class="num"><strong>95.0% Exact / 99.0% Within-1</strong></td></tr><tr class="ts"><td><strong>AMD MI355X — TensorScale</strong> (With Rationale)</td><td class="num">44.89</td><td class="num"><strong>43.00</strong></td><td class="num best"><strong>71.0%</strong></td><td class="num"><strong>89.0%</strong></td><td class="num">0.8372</td><td class="num"><strong>90.0% Exact / 98.0% Within-1</strong></td></tr><tr class="gpu"><th colspan="7">NVIDIA B300</th></tr><tr class="ref"><td><strong>NVIDIA B300 — <code>BF16</code> Reference</strong> (Logprobs)</td><td class="num">43.74</td><td class="num">49.00</td><td class="num">64.0%</td><td class="num">91.0%</td><td class="num">0.8558</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>NVIDIA B300 — TensorScale</strong> (Logprobs)</td><td class="num"><strong>42.89</strong></td><td class="num"><strong>42.00</strong></td><td class="num"><strong>68.0%</strong></td><td class="num"><strong>94.0%</strong></td><td class="num">0.8471</td><td class="num"><strong>93.0% Exact / 98.0% Within-1</strong></td></tr><tr class="ref"><td><strong>NVIDIA B300 — <code>BF16</code> Reference</strong> (With Rationale)</td><td class="num">39.00</td><td class="num">39.00</td><td class="num">68.0%</td><td class="num best">95.0%</td><td class="num best">0.8632</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>NVIDIA B300 — TensorScale</strong> (With Rationale)</td><td class="num best"><strong>38.00</strong></td><td class="num best"><strong>38.00</strong></td><td class="num best"><strong>71.0%</strong></td><td class="num">93.0%</td><td class="num">0.8571</td><td class="num"><strong>89.0% Exact / 98.0% Within-1</strong></td></tr></tbody></table></div>

Key takeaways on reward quality:

* **No accuracy loss against human ground truth:** On both MI355X and B300, TensorScale matches or slightly lowers `MAE × 100` relative to `BF16` (`43.81` vs. `44.21` on MI355X; `42.89` vs. `43.74` and `38.00` vs. `39.00` on B300), while matching or improving `Exact Match` (`71.0%`).
* **98%–99% within-1 parity directly against `BF16`:** Comparing episode-by-episode outputs against `BF16` on the exact same trajectories, `99.0%` of MI355X scores (mean expected score shift `ΔE = 0.064` on a 5-point scale) and `98.0%` of B300 scores land within `±1` point of `BF16`.
* **100% structured output validity:** On dense `0.5 s` quality-digit scoring (`32` intervals per clip) and `<think>` step-by-step rubric grading, structured parse validity remains **100.0%** on dense scoring across both GPUs while batch evaluation runs **1.7x–3.9x faster**.

### 2. Temporal action segmentation & captioning: WGO-Bench (`TempSeg-9B` + `Captioner-27B`)

We also evaluated multi-minute untrimmed manipulation episodes on **WGO-Bench**, testing sliding-window temporal boundary detection (`Flora-TempSeg-9B`) and atomic subtask captioning (`Flora-Captioner-27B` across **261 gold action intervals**):

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Stage &amp; Configuration</th><th class="right">Gold <span class="nw"><code>mIoU</code> ↑</span></th><th class="right">Gold <span class="nw"><code>F1@0.3</code> ↑</span></th><th class="right">Gold <span class="nw"><code>F1@0.5</code> ↑</span></th><th class="right">Caption <span class="nw"><code>ROUGE-L</code> ↑</span></th><th class="right">Caption <span class="nw"><code>Token F1</code> ↑</span></th><th class="right">Parity vs. <code>BF16</code></th></tr></thead><tbody><tr class="gpu"><th colspan="7">AMD MI355X</th></tr><tr class="ref"><td><strong>MI355X <code>TempSeg (9B)</code> — <code>BF16</code> Reference</strong> (25 episodes)</td><td class="num">55.88%</td><td class="num">66.28%</td><td class="num">55.70%</td><td class="num">—</td><td class="num">—</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>MI355X <code>TempSeg (9B)</code> — TensorScale</strong></td><td class="num best"><strong>56.90%</strong></td><td class="num best"><strong>67.91%</strong></td><td class="num best"><strong>57.31%</strong></td><td class="num">—</td><td class="num">—</td><td class="num"><strong>90.1% <code>F1@0.5</code> parity</strong></td></tr><tr class="ref"><td><strong>MI355X <code>Captioner (27B)</code> — <code>BF16</code> Reference</strong> (261 segments)</td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num">26.67%</td><td class="num">29.05%</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>MI355X <code>Captioner (27B)</code> — TensorScale</strong></td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num best"><strong>27.06%</strong></td><td class="num best"><strong>29.45%</strong></td><td class="num"><strong>95.8% <code>ROUGE-L</code> parity</strong></td></tr><tr class="gpu"><th colspan="7">NVIDIA B300</th></tr><tr class="ref"><td><strong>B300 <code>TempSeg (9B)</code> — <code>BF16</code> Reference</strong> (12 episodes)</td><td class="num">55.81%</td><td class="num">65.18%</td><td class="num">54.39%</td><td class="num">—</td><td class="num">—</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>B300 <code>TempSeg (9B)</code> — TensorScale</strong></td><td class="num"><strong>56.32%</strong></td><td class="num"><strong>67.04%</strong></td><td class="num"><strong>56.75%</strong></td><td class="num">—</td><td class="num">—</td><td class="num"><strong>92.8% <code>F1@0.5</code> parity</strong></td></tr><tr class="ref"><td><strong>B300 <code>Captioner (27B)</code> — <code>BF16</code> Reference</strong> (261 segments)</td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num">26.80%</td><td class="num">29.27%</td><td class="num best">100% (Ref)</td></tr><tr class="ts"><td><strong>B300 <code>Captioner (27B)</code> — TensorScale</strong></td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num"><strong>26.69%</strong></td><td class="num"><strong>29.16%</strong></td><td class="num"><strong>95.6% <code>ROUGE-L</code> parity</strong></td></tr></tbody></table></div>

Across both GPUs, temporal boundary accuracy (`mIoU` and `F1@0.5`) slightly exceeds the `BF16` baseline (`56.90%` vs. `55.88%` `mIoU` on MI355X; `56.32%` vs. `55.81%` on B300), and `Captioner-27B` holds **95.6%–95.8% `ROUGE-L` parity** with `BF16` across all 261 subtask segments—confirming that the 3.9x–8.0x decode speedups come with **no drop in annotation quality**.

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
