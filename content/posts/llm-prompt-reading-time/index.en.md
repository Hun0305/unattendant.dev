---
title: "On a Raspberry Pi 4, small LLMs took longer to read a long prompt than to write the answer"
description: "I compared how fast 7 small LLMs on a Raspberry Pi 4B read a 512-token prompt: it took 29 to 74 seconds, and every model spent more time reading than writing a 128-token answer. The 1B model granite-4.0-h-1b, faster than qwen3.5-2b at writing, was the slowest of all at reading."
series: ["pi-llm"]
tags: ["raspberry-pi", "llm", "benchmark"]
sources: [{"title": "experiments/results/llm-bench/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}, {"title": "docs/experiments.md 2 하드웨어, 3.2 모델, 5.1 지표", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}]
date: "2026-12-19T14:00:14+09:00"
---

I went back to the results file from benchmarking 8 small LLMs on a Raspberry Pi 4B, and this time compared prompt processing speed (`pp512`) across models. Using the values from the 7 valid models, I worked out how long it takes to read a 512-token prompt. The fastest, qwen3.5-0.8b, needs about 29 seconds; the slowest, granite-4.0-h-1b, about 74 seconds. Compared with the time each model takes to write a 128-token answer (roughly 25 to 53 seconds), reading is longer in every single case. On this Pi, if you send a long prompt, more than half of your wait goes into reading it.

The ranking was the other surprise. granite-4.0-h-1b, which has 1B in its name and a 901MB file, read prompts more slowly than the 1,396MB qwen3.5-2b. When writing answers, granite was the faster of the two.

## A column in the same CSV I had not compared

In my earlier post on [running 8 small LLMs overnight on a Pi 4](/posts/pi-llm-first-night/), I only covered generation speed (`tg128`) per model. I used prompt processing speed only in the [fourth core post](/posts/pi4-fourth-core-llm/), and only for one baseline model across thread counts. The same [summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv) had a `pp512` row for every model, but I had never put them side by side.

I did not run the measurements myself. The nightly experiment runner recorded the CSV, and I read it and did the arithmetic. The conditions were:

- Date: starting 2026-10-26 at 02:00, the 8 models were measured one after another
- Runtime: llama.cpp `v0.6.0@d812350`, all models Q4_K_M, 4 threads
- Repetitions: `pp512` averaged over 5 runs
- Starting temperature: the `pp512` rows used here started between 36.0 and 49.7°C, below the 50°C cooldown threshold

Section 5.1 of [docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md) defines `pp512` as the speed of reading a 512-token prompt and `tg128` as the speed of producing 128 tokens. The "read time" and "write time" columns below are not measured values. I computed them by dividing 512 and 128 by each speed.

## Time to read the prompt vs. time to write the answer

| Model | pp512 (tok/s) | Time to read 512 tokens (s) | tg128 (tok/s) | Time to write 128 tokens (s) |
| --- | --- | --- | --- | --- |
| qwen3.5-0.8b | 17.67 | 29.0 | 5.123 | 25.0 |
| gemma-3-1b | 13.195 | 38.8 | 4.519 | 28.3 |
| llama-3.2-1b | 12.79 | 40.0 | 4.502 | 28.4 |
| exaone-4.0-1.2b | 11.067 | 46.3 | 4.339 | 29.5 |
| hyperclovax-seed-1.5b | 8.739 | 58.6 | 3.524 | 36.3 |
| qwen3.5-2b | 7.555 | 67.8 | 2.407 | 53.2 |
| granite-4.0-h-1b | 6.924 | 73.9 | 2.937 | 43.6 |

lfm2.5-1.2b is missing from the table. Its `pp512` (12.19) was marked invalid because 4005 pages of swap I/O occurred during the measurement. I described how that call was made in [the five overnight runs that looked fine but were invalid](/posts/llm-bench-invalid-five/).

In tokens per second, reading is 2.4 to 3.4 times faster than writing. But in this setup the amount to read (512 tokens) is four times the amount to write (128 tokens), so reading takes longer for every model. Even qwen3.5-0.8b, with the smallest gap, spends 4 seconds more reading, and granite-4.0-h-1b, with the largest, spends more than 30 seconds more.

## Two models that swap places between reading and writing

Put granite-4.0-h-1b and qwen3.5-2b, at the bottom of the table, next to each other and their rankings cross:

- Reading speed: qwen3.5-2b 7.555, granite 6.924, so granite is 8.4% slower.
- Writing speed: qwen3.5-2b 2.407, granite 2.937, so granite is actually faster.

The two models differ in both file size and architecture. According to section 3.2 of the same document, granite is 901MB and a hybrid of 36 Mamba2 layers with 4 attention layers on top. qwen3.5-2b is 1,396MB and a hybrid of 18 linear attention layers and 6 attention layers.

The ratio of reading speed to writing speed shows the difference clearly. The two qwen3.5 models had the highest ratios, 3.45 (0.8b) and 3.14 (2b). The four standard transformers sat between 2.48 and 2.92. granite was lowest at 2.36. granite is on the slow side for writing too, but it falls further behind when reading.

Still, the data I have cannot tell me whether architecture causes this. The comparison does not hold other conditions equal, and each model was measured only once. On top of that, as section 2 of the document notes, this Pi's CPU lacks the dotprod and i8mm instructions, so llama.cpp's ARM-optimized paths are not enabled. I have not measured whether that affects different architectures differently.

## What changes when choosing a model

When the prompt gets long, as when you paste in a document and ask for a summary, reading speed can matter more to the total wait on this Pi than writing speed. If you choose by writing speed alone, granite looks better than qwen3.5-2b. But add up the two stages, reading a 512-token prompt and writing a 128-token answer, and qwen3.5-2b comes to about 121 seconds while granite comes to about 117.5 seconds, nearly the same. With shorter prompts, reading takes a smaller share and the order could change, but I did not measure any length other than 512 tokens.

## Limits and next steps

- These are single runs per model on one Pi, so treat them as reference notes, not an industry-standard benchmark.
- Read and write times are computed from `llama-bench` speeds. The task benchmark measures time to first token (TTFT) on real requests separately, but so far there is only a trial run for one baseline model.
- The starting temperature for the `pp512` rows ranged from 36.0°C to 49.7°C across models. All were below the cooldown threshold, but I did not check whether the difference affected speed.
- I measured only one prompt length, 512 tokens. I don't know how reading speed changes with longer prompts.

Once the answer key for the task set has been reviewed and the task benchmark has run for all 8 models, I plan to put the measured TTFT next to these computed values.
