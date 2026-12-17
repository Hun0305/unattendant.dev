---
title: "Same 800MB-class model files, but filling the context spread LLM memory use 188MB apart"
description: "I compared peak memory for eight small LLMs on a Raspberry Pi 4B with an empty context and a 2048-token context. The increase ranged from 99MB to 445MB depending on the model, and three models with nearly identical 806–812MB files ended up between 926.8MB and 1114.9MB at peak."
series: ["pi-llm"]
tags: ["raspberry-pi", "llm", "benchmark"]
sources: [{"title": "experiments/results/llm-bench/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}, {"title": "docs/experiments.md 3.2 모델, 3.5 2회차, 5.1 지표, 7.1 실행 격리", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}]
date: "2026-12-17T14:00:18+09:00"
---

I went back to the results file from measuring eight small LLMs on a Raspberry Pi 4B, and this time looked only at the peak memory column. For every model, the run with a 2048-token context already filled (`tg128@d2048`) used more memory than the run with an empty context (`tg128`). How much more varied by more than four times: from 99.1MB for gemma-3-1b to 445.2MB for hyperclovax-seed-1.5b.

The same holds even among the three models whose files are almost the same size, 806–812MB (gemma-3-1b, llama-3.2-1b, exaone-4.0-1.2b). With an empty context their peak memory sat within 11.5MB of each other, at 827.7–839.2MB. Once the context filled up, they reached 926.8MB, 1032.8MB and 1114.9MB, and the gap widened to 188.1MB. If you judge whether a model will fit on a 4GB Pi by file size alone, you can be off.

## The memory column I skipped last time

In [the post about running eight small LLMs on a Pi 4 overnight](/posts/pi-llm-first-night/), I copied each model's peak memory only from the `tg128` rows. At the time I was focused on how much speed dropped as the context grew, and I passed over the `peak_rss_mb` value in the extra `tg128@d2048` row each model has in the same [summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv). This time I put those memory values side by side.

I did not take these measurements myself. The nightly experiment runner did, and I read the resulting CSV and organized it. The conditions:

- Date: the eight models were measured one after another starting at 02:00 on 2026-10-26
- Runtime: llama.cpp `v0.6.0@d812350`, all models Q4_K_M, 4 threads
- Repetitions: `tg128` 5 times, `tg128@d2048` 3 times
- Starting temperature: every row quoted here started at 49.2–49.7°C, below the 50°C cooldown threshold

Section 5.1 of [docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md) defines peak memory as "model + KV cache + buffers". Because mmap is turned off when the model is loaded, the worker process's peak RSS is the actual memory use. So the difference between two runs of the same model file comes from whatever grows with the context. How much of that is KV cache and how much is buffers was not measured separately.

## How much memory grew depended on the architecture

| Model | Architecture (doc section 3.2) | tg128 peak memory (MB) | tg128@d2048 peak memory (MB) | Increase (MB) |
| --- | --- | --- | --- | --- |
| gemma-3-1b | Transformer (sliding window) | 827.7 | 926.8 | 99.1 |
| lfm2.5-1.2b | 10 convolution layers + 6 attention layers | 732.0 | 848.3 | 116.3 |
| qwen3.5-0.8b | 18 linear attention layers + 6 attention layers | 640.6 | 762.4 | 121.8 |
| qwen3.5-2b | Same as above | 1379.3 | 1520.4 | 141.1 |
| llama-3.2-1b | Transformer | 839.2 | 1032.8 | 193.6 |
| exaone-4.0-1.2b | Transformer | 833.1 | 1114.9 | 281.8 |
| hyperclovax-seed-1.5b | Transformer | 1027.9 | 1473.1 | 445.2 |

I left granite-4.0-h-1b out of the table: during its `tg128@d2048` run there were 1344 pages of swap I/O, and the run was marked invalid. The invalidation criteria are described in [the five overnight runs that looked fine but were thrown out](/posts/llm-bench-invalid-five/).

Two things stood out as I put the table together.

First, the three largest increases all belonged to plain transformers. The three hybrid models that mix in linear attention or convolution stayed within 116.3–141.1MB, and gemma-3-1b, which uses a sliding window, grew the least. Even among plain transformers, the increase ranged from 193.6MB to 445.2MB, more than double. The document does not list layer counts or attention details, so I can't pin down the cause from this data alone.

Second, one ranking flipped. With an empty context, hyperclovax-seed-1.5b (1027.9MB) was 351.4MB lighter than qwen3.5-2b (1379.3MB). With the context filled they reached 1473.1MB and 1520.4MB, and the gap shrank to 47.3MB. Their files are fairly far apart, at 1,007MB and 1,396MB.

## Models whose memory grew more also slowed down more

The same rows also record generation speed (`avg_ts`). Compared with the empty context, speed at `tg128@d2048` fell by 9.5% for gemma-3-1b, 11.3% for qwen3.5-2b, 21.0% for lfm2.5-1.2b and 23.8% for qwen3.5-0.8b. By contrast, llama-3.2-1b and hyperclovax-seed-1.5b fell by 40.1% and 40.0%, and exaone-4.0-1.2b by 54.6%.

Broadly, the models whose memory grew less also slowed down less, but the order doesn't match exactly. The largest memory increase was hyperclovax-seed-1.5b, while the largest slowdown was exaone-4.0-1.2b. These are single measurements of seven models, so I won't conclude that both effects share one cause.

## What these numbers mean on a 4GB machine

Every model in this first round had a file of 1.5GB or less, so even the highest peak, 1520.4MB, stayed under the experiment service's memory limit (`MemoryMax=2500M`). The run that approaches that limit is the next one. Under section 3.5 of the document, the second round will measure five models whose Q4_K_M files are 1.5–2.2GB, at contexts of 2048 and 4096, to see whether they finish within the limit. The document also says that "a failure is a result too."

As this table shows, models with the same file size can differ by hundreds of MB in how much memory the context adds, so it is hard to decide in advance which models will fit based on file size alone. That is why the second round needs to be measured separately.

## Limits and next steps

- These are single runs per condition on one Pi, so this is a reference benchmark, not an industry standard.
- Only two depths were measured, 0 and 2048, so I can't tell whether memory grows in proportion to context length or where it bends.
- Peak memory also depends on the test type. For example, llama-3.2-1b's `pp512` row is 909.9MB, higher than its `tg128` row. In this post I compared only the two generation rows.
- This CSV alone can't separate how much of the increase is KV cache.

When the second-round results are committed, I plan to put the memory growth of the models over 1.5GB at contexts of 2048 and 4096 next to this table.
