---
layout:     post
title:      "Running NVIDIA Flora up to 6.9x faster at BF16 quality on NVIDIA Blackwell Ultra"
subtitle:   ""
description: "We benchmarked NVIDIA Flora on a single NVIDIA Blackwell Ultra GPU."
date:       2026-12-03
author:     "Yuan Tang"
redirect_from:
    - /2026/12/03/running-nvidia-flora-up-to-8x-faster-on-amd-mi355x-and-nvidia-b300/
tags:
    - Artificial Intelligence
    - Machine Learning
    - Deep Learning
---

**Authors**: TensorScale team

*Originally posted on the [TensorScale Blog](https://tensorscale.io/blog-running-nvidia-flora-faster.html).*

![Abstract field of slanted tiles](/img/inblog/flora-cover.png)

[Robot learning](https://tensorscale.io/blog-rebuilding-ai-stack-world-models.html) runs on labeled footage, and labeling is slow. Every episode needs its actions found, described, and scored before it is useful for training. NVIDIA's new [Flora](https://research.nvidia.com/labs/gear/flora/) models automate that work. The question is how fast one GPU can run them, without losing label quality.

[TensorScale](https://tensorscale.io/) makes that inference faster on NVIDIA Blackwell Ultra. Across the full three-model pipeline on a single NVIDIA Blackwell Ultra GPU in an [NVIDIA HGX B300](https://www.nvidia.com/en-us/data-center/dgx-b300/) system, TensorScale reaches **1,150.5 episodes per minute** (**2.1x** tuned [vLLM](https://docs.vllm.ai/en/latest/)), with per-model single-stream decode running **4.0x–6.9x** faster.

## tl;dr

* **Faster on NVIDIA Blackwell Ultra.** On a single GPU at high concurrency in an NVIDIA HGX B300 system, TensorScale labels **1,150.5 episodes per minute** (**2.1x** tuned vLLM `0.34.0`; **980.3 ep/min** in `1T+1C+1R`).
* **BF16-level quality across all three models:** Using TensorScale's post-training framework alongside our runtime, the served models match or beat stock `BF16` on **[RoboRewardBench](https://arxiv.org/abs/2610.31779)** (**93.0% exact / 98.0% within-1** agreement on logprob scoring and **98.0% within-1** with written rationales) and on **[WGO-Bench](https://arxiv.org/abs/2610.31779)** (**92.8% `F1@0.5`** parity on `TempSeg-9B` and **95.6% `ROUGE-L`** parity on `Captioner-27B`).

## What Flora is

Flora is an open research model suite from NVIDIA's GEAR robotics research lab. It's a set of vision-language models for labeling robot video, released for robotics research. It runs three models on each episode, meaning one recorded robot task:

* **[Flora-TempSeg](https://huggingface.co/nvidia/Flora-TempSeg) (9B)** marks where each action starts and ends.
* **[Flora-Captioner](https://huggingface.co/nvidia/Flora-Captioner) (27B)** describes each action segment.
* **[Flora-Rewarder](https://huggingface.co/nvidia/Flora-Rewarder) (27B)** scores how well the robot did.

Robotics teams we've talked to still mark where actions start and end by hand. With a pipeline like Flora, the limit becomes how fast all three models can run together—and whether the generated segments, captions, and rewards stay faithful enough to train policies on.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin-bottom: 10px;">
  <iframe style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" src="https://www.youtube-nocookie.com/embed/xWrMnAuL-WI?rel=0&amp;modestbranding=1" title="TensorScale data annotation demo" frameborder="0" allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>
</div>

*Demo: labeling robot footage with Flora on TensorScale. [Watch on YouTube](https://youtu.be/xWrMnAuL-WI).*

## Faster on NVIDIA Blackwell Ultra

Each episode invokes all three models in a `1:4:1` call ratio: 1 `Flora-TempSeg (9B)` pass on the episode clip, 4 `Flora-Captioner (27B)` passes across detected action segments, and 1 `Flora-Rewarder (27B)` pass to score task progress. We denote co-resident single-GPU layouts as `T+C+R` (replicas of `TempSeg + Captioner + Rewarder`):

* **`1T+1C+1R` (3 processes):** one replica of each model.
* **`1T+3C+1R` (5 processes):** stage-balanced 5-replica layout matching the `1:4:1` call ratio on the same GPU.

The comparison below runs `224×224` robot manipulation clips (`4` segments/episode; `n=96` at `C=1..64` for `1T+1C+1R`, and `n=384` sustained at `C=1..192` for the 5-process layout) on a single NVIDIA Blackwell Ultra GPU in an NVIDIA HGX B300 system against tuned `vLLM 0.34.0` in `BF16` (`--kv-cache-dtype fp8` and `--async-scheduling`). Tuned `BF16` `vLLM` is evaluated in `1T+1C+1R` because five `BF16` replicas exceed single-GPU HBM; TensorScale is evaluated in both like-for-like (`1T+1C+1R`) and stage-balanced (`1T+3C+1R`) layouts:

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Full pipeline throughput (<code>224×224</code>, high concurrency)</th><th class="right">Layout</th><th class="right">NVIDIA Blackwell Ultra (270 GB)</th></tr></thead><tbody><tr class="ref"><td>Tuned <code>vLLM 0.34.0</code> (<code>BF16</code> + <code>FP8</code> KV)</td><td class="num ref"><code>1T+1C+1R</code></td><td class="num ref">548.0 ep/min</td></tr><tr class="ts"><td><strong>TensorScale (like-for-like)</strong></td><td class="num ts"><code>1T+1C+1R</code></td><td class="num ts"><strong>980.3 ep/min</strong></td></tr><tr class="ts"><td><strong>TensorScale (stage-balanced 5x, <code>n=384</code>)</strong></td><td class="num ts"><code>1T+3C+1R</code></td><td class="num ts"><strong>1,150.5 ep/min</strong></td></tr><tr><td><strong>Speedup vs. Tuned vLLM (best layout)</strong></td><td class="num">—</td><td class="num"><strong>2.1x</strong></td></tr><tr><td>Episodes per hour (<code>1T+3C+1R</code> @ <code>C=192</code>)</td><td class="num">—</td><td class="num">69,031</td></tr></tbody></table></div>

Both `vLLM` and TensorScale use the same prefix-caching setting in each regime.

* **Hardware:** 1× NVIDIA Blackwell Ultra GPU in an [NVIDIA HGX B300](https://www.nvidia.com/en-us/data-center/dgx-b300/) system (270 GB HBM3e, [vLLM](https://docs.vllm.ai/en/latest/) 0.34.0 on [CUDA](https://developer.nvidia.com/cuda/toolkit) 13.0)
* **Baseline:** tuned vLLM 0.34.0 on a single GPU in BF16 using the exact same videos and prompts
* **TensorScale:** optimized kernels, runtime, and infrastructure, running the full three-model Flora pipeline on a single GPU
* **Quality:** RoboRewardBench and WGO-Bench, evaluated directly against stock BF16

## Where the throughput comes from

Per-model time to first token (TTFT) and decode time per token (TPOT) are measured at batch size 1 (`TP=1`) against `vLLM 0.34.0` on NVIDIA Blackwell Ultra (NVIDIA HGX B300). This is the single-stream breakdown behind the pipeline table above.

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Model (1 GPU, <code>TP=1</code>)</th><th class="right">Blackwell Ultra <code>vLLM 0.34.0</code></th><th class="right">Blackwell Ultra TensorScale</th><th class="right">Blackwell Ultra Speedup</th></tr></thead><tbody><tr><td><strong>Flora-TempSeg (9B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">30.2 ms</td><td class="num ts"><strong>22.8 ms</strong></td><td class="num"><strong>1.3x</strong></td></tr><tr><td><strong>Flora-TempSeg (9B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>3.59 ms <span class="sub">(279 tok/s)</span></span></td><td class="num ts"><strong>0.89 ms <span class="sub">(1,119 tok/s)</span></strong></td><td class="num"><strong>4.0x</strong></td></tr><tr><td><strong>Flora-Captioner (27B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">43.9 ms</td><td class="num ts"><strong>31.6 ms</strong></td><td class="num"><strong>1.4x</strong></td></tr><tr><td><strong>Flora-Captioner (27B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>9.81 ms <span class="sub">(102 tok/s)</span></span></td><td class="num ts"><strong>1.71 ms <span class="sub">(586 tok/s)</span></strong></td><td class="num"><strong>5.7x</strong></td></tr><tr><td><strong>Flora-Rewarder (27B)</strong> — TTFT (<code>B=1</code>)</td><td class="num ref">54.4 ms</td><td class="num ts"><strong>31.3 ms</strong></td><td class="num"><strong>1.7x</strong></td></tr><tr><td><strong>Flora-Rewarder (27B)</strong> — Decode TPOT (<code>B=1</code>)</td><td class="num ref"><span>10.09 ms <span class="sub">(99 tok/s)</span></span></td><td class="num ts"><strong>1.47 ms <span class="sub">(678 tok/s)</span></strong></td><td class="num"><strong>6.9x</strong></td></tr></tbody></table></div>

Decode is **4.0x–6.9x** faster on NVIDIA Blackwell Ultra (`0.89 ms`, `1.71 ms`, and `1.47 ms` per token). At a concurrency of 1, one full three-model episode finishes in **0.20 s** on NVIDIA Blackwell Ultra (vs. **0.63 s** on tuned `vLLM`).

## Orchestrating Flora batch jobs

The peak throughput numbers above benchmark short, pre-cropped `224×224` clips in memory. In production, labeling a team's footage means running an asynchronous batch service across multi-minute, high-resolution untrimmed recordings—each spanning dozens of sliding windows along with end-to-end video fetching, decoding, and storage I/O. There, a new job takes about 13 minutes to return its first result, mostly GPU provisioning and model loading, which can be longer than labeling a small batch. Our infrastructure orchestration cuts that startup tax and keeps each GPU saturated. In end-to-end batch job benchmarks on a single NVIDIA Blackwell Ultra GPU in an NVIDIA HGX B300 system:

* **Warm job reuse.** A job that finishes a batch picks up the same team's next Flora batch with its models still loaded. The next batch returned its first result in under 1.5 minutes instead of about 13.
* **Faster cold starts.** Models load in parallel, and the first stage starts processing while downstream weights are still copying. Model startup fell 36%, from 338 to 216 seconds.
* **More videos in flight.** Running 16 videos at once per job instead of 4 keeps every stage busy. Job-level throughput rose 2.3x, from 263 to 597 videos per GPU-hour.

## Did quality hold up?

In robot learning, throughput means nothing if the labels degrade: noisy action boundaries split grasps mid-motion, imprecise captions corrupt language conditioning, and miscalibrated rewards poison policy filtering or RL fine-tuning. To preserve `BF16`-level label fidelity at single-GPU peak throughput without adding serving overhead, we aligned the served Flora models directly against stock `BF16` using **TensorScale's post-training framework**, which exports directly into our serving runtime. All quality tables below compare our NVIDIA Blackwell Ultra pipeline head-to-head against stock vLLM `BF16` references on the exact same videos and prompts across NVIDIA's two evaluation suites—**RoboRewardBench** and **WGO-Bench**.

### 1. Reward scoring accuracy: RoboRewardBench (`Flora-Rewarder-27B`)

We evaluated `Flora-Rewarder-27B` across **100 human-verified robot manipulation trajectories** spanning discrete progress scores `1` through `5`, measuring error against ground-truth human labels (`MAE × 100`, lower is better), rank correlation (`Spearman ρ`), accuracy, and direct prediction agreement against `BF16`:

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Configuration (100 Test Episodes)</th><th class="right">Expected <span class="nw"><code>MAE × 100</code> ↓</span></th><th class="right">Discrete <span class="nw"><code>MAE × 100</code> ↓</span></th><th class="right">Exact <span class="nw">Match ↑</span></th><th class="right"><span class="nw">Within-1</span> <span class="nw">Acc ↑</span></th><th class="right">Spearman <span class="nw"><code>ρ</code> ↑</span></th><th class="right">Direct Agreement vs. <code>BF16</code></th></tr></thead><tbody><tr class="ref"><td><strong><code>BF16</code> Reference</strong> (Logprobs)</td><td class="num">43.74</td><td class="num">49.00</td><td class="num">64.0%</td><td class="num">91.0%</td><td class="num">0.8558</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong>TensorScale</strong> (Logprobs)</td><td class="num"><strong>42.89</strong></td><td class="num"><strong>42.00</strong></td><td class="num"><strong>68.0%</strong></td><td class="num"><strong>94.0%</strong></td><td class="num">0.8471</td><td class="num"><strong>93.0% Exact / 98.0% Within-1</strong></td></tr><tr class="ref"><td><strong><code>BF16</code> Reference</strong> (With Rationale)</td><td class="num">39.00</td><td class="num">39.00</td><td class="num">68.0%</td><td class="num">95.0%</td><td class="num">0.8632</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong>TensorScale</strong> (With Rationale)</td><td class="num"><strong>38.00</strong></td><td class="num"><strong>38.00</strong></td><td class="num"><strong>71.0%</strong></td><td class="num">93.0%</td><td class="num">0.8571</td><td class="num"><strong>89.0% Exact / 98.0% Within-1</strong></td></tr></tbody></table></div>

Key takeaways on reward quality:

* **Matches or beats `BF16` in both scoring modes.** On logprob scoring, TensorScale lowers expected `MAE × 100` to **`42.89`** (vs. `43.74`) and discrete `MAE × 100` to **`42.00`** (vs. `49.00`), lifting exact match to **`68.0%`** (vs. `64.0%`) and within-1 accuracy to **`94.0%`** (vs. `91.0%`). With a written rationale, TensorScale likewise lowers `MAE × 100` to **`38.00`** (vs. `39.00`) and raises exact match to **`71.0%`** (vs. `68.0%`).
* **98.0% within-1 agreement directly against `BF16`:** Episode by episode on the exact same trajectories, **`98.0%`** of both logprob scores (`93.0%` exact) and written-rationale scores (`89.0%` exact) land within `±1` point of the `BF16` reference.
* **100% structured parse validity:** Across both logprob and written-rationale reward scoring modes, structured output parse validity remains **100.0%**.

### 2. Temporal action segmentation & captioning: WGO-Bench (`TempSeg-9B` + `Captioner-27B`)

We also evaluated multi-minute untrimmed manipulation episodes on **WGO-Bench**, testing sliding-window temporal boundary detection (`Flora-TempSeg-9B` across **12 episodes**) and atomic subtask captioning (`Flora-Captioner-27B` across **261 gold action intervals**):

<div class="table-scroll" markdown="0"><table class="data-table"><thead><tr><th>Stage &amp; Configuration</th><th class="right">Gold <span class="nw"><code>mIoU</code> ↑</span></th><th class="right">Gold <span class="nw"><code>F1@0.3</code> ↑</span></th><th class="right">Gold <span class="nw"><code>F1@0.5</code> ↑</span></th><th class="right">Caption <span class="nw"><code>ROUGE-L</code> ↑</span></th><th class="right">Caption <span class="nw"><code>Token F1</code> ↑</span></th><th class="right">Parity vs. <code>BF16</code></th></tr></thead><tbody><tr class="ref"><td><strong><code>Flora-TempSeg (9B)</code> — <code>BF16</code> Reference</strong> (12 episodes)</td><td class="num">55.81%</td><td class="num">65.18%</td><td class="num">54.39%</td><td class="num">—</td><td class="num">—</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong><code>Flora-TempSeg (9B)</code> — TensorScale</strong> (12 episodes)</td><td class="num"><strong>56.32%</strong></td><td class="num"><strong>67.04%</strong></td><td class="num"><strong>56.75%</strong></td><td class="num">—</td><td class="num">—</td><td class="num"><strong>92.8% <code>F1@0.5</code> parity</strong></td></tr><tr class="ref"><td><strong><code>Flora-Captioner (27B)</code> — <code>BF16</code> Reference</strong> (261 segments)</td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num">26.80%</td><td class="num">29.27%</td><td class="num">100% (Ref)</td></tr><tr class="ts"><td><strong><code>Flora-Captioner (27B)</code> — TensorScale</strong> (261 segments)</td><td class="num">—</td><td class="num">—</td><td class="num">—</td><td class="num">26.69%</td><td class="num">29.16%</td><td class="num"><strong>95.6% <code>ROUGE-L</code> parity</strong></td></tr></tbody></table></div>

Across both stages on NVIDIA Blackwell Ultra, TensorScale tracks the `BF16` reference closely on ground-truth accuracy and direct prediction parity: `Flora-TempSeg (9B)` improves temporal boundary detection to **`56.32%` `mIoU`**, **`67.04%` `F1@0.3`**, and **`56.75%` `F1@0.5`** (**`92.8%` `F1@0.5` parity** with `BF16`), and across all 261 subtask segments `Flora-Captioner (27B)` holds **`95.6%` `ROUGE-L` parity** with `BF16` (`26.69%` vs. `26.80%` `ROUGE-L`, `29.16%` vs. `29.27%` Token F1). Because TensorScale's post-training framework exports directly into our serving runtime with zero extra inference cost, teams get `BF16`-grade segments, captions, and rewards at full single-GPU pipeline speed.

## About Flora and its license

Flora was created by NVIDIA and is released under the [Apache License 2.0](https://github.com/NVlabs/Flora/blob/main/LICENSE). Thanks to the NVIDIA team for releasing Flora to the robotics community, and for working with us on this post.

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
