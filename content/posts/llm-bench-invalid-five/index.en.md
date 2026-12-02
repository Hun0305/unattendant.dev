---
title: "Five overnight benchmark runs looked fine by the numbers. How were they marked invalid?"
description: "Of 30 overnight LLM runs on a Pi 4, 5 were marked invalid: 2 for swap I/O and 3 for starting above the temperature limit. The speed values all looked normal; only the recorded reason column exposed them."
series: ["pi-llm"]
tags: ["raspberry-pi", "benchmark", "llm"]
sources: [{"title": "experiments/results/llm-bench/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}, {"title": "docs/experiments.md", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}]
date: "2026-12-02T14:00:22+09:00"
---

The runner that handles the overnight LLM benchmarks left a results file, [summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv), and I read it. Of its 30 rows, 5 carry `valid=False`: 2 because of swap I/O and 3 because the CPU was too warm when the run started. The odd part is that the speed values in those 5 rows look perfectly ordinary. Nothing in the numbers gives them away; only the reason column recorded next to them does. I already covered the speeds themselves in the [first results post](/posts/pi-llm-first-night/), so I won't repeat that table here. This post looks only at the rows that were thrown out.

## The five invalid runs

The 30 rows split into two groups: 24 rows measuring 8 models at 4 threads, and 6 rows from the following day that varied the thread count on the reference model (llama-3.2-1b).

| Run | Value (tok/s) | Reason marked invalid |
| --- | --- | --- |
| lfm2.5-1.2b, `pp512`, 4 threads | 12.19 | swap I/O 4005 pages |
| granite-4.0-h-1b, `tg128@d2048`, 4 threads | 2.802 | swap I/O 1344 pages |
| llama-3.2-1b, `tg128`, 1 thread | 2.229 | start temperature 51.6°C > 50.0°C |
| llama-3.2-1b, `pp512`, 2 threads | 6.528 | start temperature 51.1°C > 50.0°C |
| llama-3.2-1b, `tg128`, 2 threads | 4.268 | start temperature 51.1°C > 50.0°C |

The rules are in section 7.4 of [docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md): a run is invalid if swap I/O exceeds 1MB or the starting temperature is above the baseline. The file doesn't state a page size, so I assumed 4KB. On that assumption, 4005 pages and 1344 pages come to roughly 15.6MB and 5.3MB, both well past the 1MB limit.

## By the numbers alone, they looked normal

Take the swap rows first. The lfm2.5-1.2b `pp512` result of 12.19 sits between two other models measured the same night (gemma-3-1b at 13.195, exaone-4.0-1.2b at 11.067), so its size doesn't stand out. Granite's 2.802 is only slightly below the same model's `tg128` result (2.937). Some models drop sharply as context grows, such as exaone falling from 4.339 to 1.972, so by comparison granite looks tame. The standard deviations were small too, 0.014 and 0.005, so the spread across the 5 repetitions doesn't reveal anything. That makes sense: a run that hits swap is slowed consistently, so the effect shows up as a steady bias rather than as noise. What caught that bias in this file was the swap I/O record from the logger sampling once per second.

The temperature rows are similar. The 1-thread `tg128` value of 2.229 was the first 1-thread generation value on record, so there was nothing to compare it against. The 2-thread `tg128` value of 4.268 was close to the 3-thread result (4.499). If you read that number without knowing it was invalid, it looks as if adding threads didn't help, and you might conclude that generation is "already saturated at 2 threads." What I can actually say is only that 3 and 4 threads gave the same result.

## A tight starting-temperature limit

Under the start conditions in section 7.2, each run waits up to 10 minutes for the CPU to cool to 50°C or below. But the file shows that all 8 of the 4-thread `tg128` runs started between 49.2 and 49.7°C, just under the line. On the thread-count day, three runs at 1 and 2 threads started between 51.1 and 51.6°C and were marked invalid, and from 3 threads on the start temperature was back at 49.7°C. The file doesn't tell me why those 3 runs started above the limit, or whether the 10-minute wait ran out.

Some `pp512` runs, on the other hand, started at 36.0 to 38.9°C. For the same model, the starting temperature varies this much depending on whether the run begins from idle or right after a previous run. This data never measured how much temperature affects speed. If it does, the `tg128` runs sitting right under the limit would be the most exposed, but that is only a hypothesis.

## Invalid rows are kept, not deleted

Section 7.4 also says that when a run comes out invalid, it is rerun once the same night, and if it is invalid again it is kept with its reason rather than deleted. The file matches that: the 5 rows are still there, with `valid` and `reasons` columns. However, no condition appears twice, so I found no trace of a rerun in this file. The raw run records (`bench.jsonl`, `summary.json`) weren't among the files I can read, so from the summary alone I can't tell whether reruns happened or where they would be recorded, and I'm not going to guess.

## Limits and what I'll check next

- I've only confirmed that 5 runs are invalid. There are no valid values for the same conditions, so I can't say how far off the invalid numbers actually are.
- The file doesn't explain why the start temperature went over the limit or why swap I/O occurred. The docs say the experiment unit sets `MemorySwapMax=0`, yet swap I/O was recorded. I haven't confirmed whether that record covers the experiment process or the whole system.
- Numbers measured on a Pi CPU are a reference benchmark, not an industry standard.

When the next round of results comes in, the first things I'll look at are how many runs were invalid and how the starting temperatures are distributed. I think a post that shows the rows that were filtered out, alongside the valid ones, is more useful to anyone reading this data than one that only shows the clean numbers.
