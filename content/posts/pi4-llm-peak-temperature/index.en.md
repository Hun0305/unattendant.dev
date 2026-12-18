---
title: "After a night of LLM runs, my Raspberry Pi 4 peaked at 76.4°C, and my guess was only half right"
description: "Across 30 small-LLM benchmark runs on a Raspberry Pi 4B, 21 peaked in a narrow 75.0–76.4°C band, leaving at least 3.6°C below the 80°C abort line. My guess that generation runs cooler broke when the same model's generation peak came in 7.7°C higher the next night."
series: ["pi-llm"]
tags: ["raspberry-pi", "llm", "benchmark", "temperature"]
sources: [{"title": "experiments/results/llm-bench/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}, {"title": "docs/experiments.md 엣지 AI 실험 설계", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}]
date: "2026-12-18T14:00:18+09:00"
---

On the nights of October 26 and 27, I went through the peak CPU temperature of all 30 small-LLM benchmark runs on a Raspberry Pi 4B. The models and test types varied, yet 21 of the 30 runs landed inside a 1.4°C band, between 75.0 and 76.4°C. The highest reading was 76.4°C, which left 3.6°C of headroom before the 80°C line where a run is stopped for overheating.

I had planned to write a post saying "the Pi runs hotter while reading a prompt than while writing an answer." When I lined the numbers up again, that guess turned out to be only half right.

## Test conditions and how the data was recorded

The data comes from [summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv), written by the nightly experiment runner. Each run is one row, with a starting temperature (`start_temp_c`) and a peak temperature during the run (`max_temp_c`). Per section 7.3 of the design document, [docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md), a shared logger records CPU temperature once per second.

- Board: Raspberry Pi 4 Model B Rev 1.5, Cortex-A72, 4 cores. Cooling is a heatsink and a fan case (design doc section 2, 40°C at idle)
- Runtime: llama.cpp `v0.6.0@d812350`, `llama-bench`, every model in `Q4_K_M`
- Tests: `pp512` (reading a 512-token prompt), `tg128` (generating 128 tokens), `tg128@d2048` (generating 128 tokens after filling 2048 tokens of context)
- Night of October 26: 8 models × 3 tests, 4 threads, 24 runs
- Night of October 27: the reference model, Llama 3.2 1B, measured with `pp512` and `tg128` at 1, 2, and 3 threads, 6 runs
- Cooldown before each run: wait until the CPU drops to 50°C or below (design doc section 5.2)

Section 7.4 of the design document says a run must stop immediately and not be repeated if the CPU reaches 80°C. The document describes that threshold as "the temperature where the Pi 4 firmware starts cutting the clock." None of these 30 runs hit that line or were invalidated by the throttling bit.

## Where the peaks stopped: 75–76°C

| Peak temperature band | Runs | Which runs |
| --- | --- | --- |
| 75.0–76.4°C | 21 | All 8 `pp512` runs on the 26th, 7 `tg128@d2048` runs on the 26th, 2 `tg128` runs on the 26th (hyperclovax 76.4, qwen3.5-2b 76.0), 4 runs at 2 and 3 threads on the 27th |
| 74.0°C | 1 | qwen3.5-0.8b `tg128@d2048` on the 26th |
| 66.7–69.1°C | 8 | 6 `tg128` runs on the 26th (66.7–68.7), single-thread `pp512` (69.1) and `tg128` (68.2) on the 27th |

Five runs hit the top value of 76.4°C: `pp512` for granite and hyperclovax, `tg128` for hyperclovax, `tg128@d2048` for qwen3.5-2b, and the 3-thread `tg128` run of the reference model on the 27th.

It makes sense that the two single-thread runs stayed under 70°C, since only one core was working. What surprised me was that the 4-thread runs topped out around 75–76°C regardless of model size or speed. The records alone can't tell me why they didn't go past that band. The CSV doesn't log fan behavior, so I can't check whether the fan spun up harder or something else was going on.

## How the "reading runs hotter" guess fell apart

When I first added this topic to the backlog, I was only looking at the night of the 26th. That night, all 8 `pp512` runs climbed to 75.0–76.4°C, while 6 of the 8 `tg128` runs stopped at 66.7–68.7°C. From those numbers alone, I noted that reading a prompt runs hotter.

Putting the 27th next to it changed the story. The same reference model's `tg128` peaked at 68.7°C with 4 threads on the 26th, but reached 76.4°C with 3 threads on the 27th. Both runs started at 49.7°C, and generation speed was nearly identical at 4.502 and 4.499 tokens per second. Doing the same job, producing a 128-token answer in about 28 seconds, the peaks still differed by 7.7°C.

I also tested the idea that longer runs simply heat up more. On the 26th, the two models whose `tg128` passed 76°C were indeed on the slow side. At 3.524 tokens per second, hyperclovax takes about 36 seconds to generate 128 tokens; at 2.407 tokens per second, qwen3.5-2b takes about 53 seconds. But granite, which sits between them at 2.937 tokens per second and takes about 44 seconds, stopped at 67.7°C. Run time alone doesn't explain it.

`tg128@d2048`, which generates an answer after filling 2048 tokens of context, also went above 75°C in 7 of 8 runs. This test, though, reads 2048 tokens before it starts generating. The CSV keeps only one peak value for the whole run, so I can't tell whether the heat came while filling the context or while generating.

So what this data firmly supports stops at "all 8 four-thread `pp512` prompt-reading runs reached 75°C or more." The claim "generation runs cooler" only holds for the six short generation runs on the 26th, and I can't treat it as a general conclusion.

## Limits of this record

- These are measurements from just two October nights. Room temperature wasn't recorded, so I don't know how close the same experiment would get to 80°C on a summer night.
- The CSV keeps only a single peak per run. This file alone can't show when the temperature rose or how long it stayed there.
- The 4-thread runs and the 1-, 2-, and 3-thread runs were done on different nights. I covered the thread-count comparison [in a separate post](/posts/pi4-fourth-core-llm/).
- Three of the 1- and 2-thread runs on the 27th started above 50.0°C and were marked invalid. Their peak temperatures are still counted in the table above; the judgment process is in [the post on the five invalid runs](/posts/llm-bench-invalid-five/).
- Values from a Pi CPU are reference benchmarks, not an industry standard.

## What to check in the next measurements

Per section 1 of the design document, the reference model is to be re-measured under the same conditions every month to track changes with season and temperature. Once new records come in, the first thing I want to check is whether the peak still sits in the 75–76°C band, or whether warmer weather pushes that band toward 80°C. Repeated runs may also give a clue as to why the same model's `tg128` differed by 7.7°C between two nights. For that, I'll need to look at the per-second logger records as well, not just the single peak value in the CSV.
