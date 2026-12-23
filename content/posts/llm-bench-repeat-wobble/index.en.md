---
title: "Repeated LLM speed runs on a Raspberry Pi: was the wobble caused by heat?"
description: "Looking at repeated LLM speed measurements on a Raspberry Pi 4B, most valid runs varied by less than 0.5% of the mean, and all six rows that varied by more than 1% peaked at 75.5°C or above. But prompt-reading runs that reached the same temperatures stayed within 0.11%, so temperature alone cannot explain the wobble."
series: ["pi-llm"]
tags: ["raspberry-pi", "llm", "benchmark", "temperature"]
sources: [{"title": "experiments/results/llm-bench/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}, {"title": "docs/experiments.md 엣지 AI 실험 설계", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}]
date: "2026-12-23T14:00:19+09:00"
---

When I measure small LLM speeds on a Raspberry Pi 4B, each measurement repeats the same task 3 to 5 times and records a mean and a standard deviation. This time I went back to the records from the nights of October 26 and 27 and looked only at the standard deviation column, which I had mostly ignored until now.

Most valid measurements wobbled by less than 0.5% of their mean. Six rows varied by more than 1% of the mean, and every one of them had a peak temperature of 75.5°C or higher during the run. That still does not let me say that high temperature makes the numbers wobble. Prompt-reading runs that climbed to the same 75–76°C never varied by more than 0.11%.

## What the mean alone cannot tell apart

In my earlier pi-llm posts I compared models and settings by their mean speed. At 4 threads, for example, Llama 3.2 1B generates 4.502 tokens per second and Gemma 3 1B generates 4.519. The gap is only 0.017 tokens. Looking at the mean alone, I cannot tell whether that is a real difference between models or just the noise of each run. The `stddev_ts` column in the same [summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv) shows how far the repeated runs strayed from their mean.

The measurement conditions:

- Board: Raspberry Pi 4 Model B Rev 1.5, Cortex-A72 4 cores, heatsink and fan case
- Runtime: llama.cpp `v0.6.0@d812350`, `llama-bench`, all models `Q4_K_M`
- Tests and repetitions ([docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md) section 5.1): `pp512` (reading a 512-token prompt) 5 times, `tg128` (generating 128 tokens) 5 times, `tg128@d2048` (generating 128 tokens after filling 2048 tokens of context) 3 times
- Starting condition: start with the CPU at or below 50°C (section 5.2). The `tg128` runs in the table below started at 49.2–49.7°C
- Layout: on the night of October 26, eight models at 4 threads; on the 27th, the baseline model Llama 3.2 1B at 1, 2 and 3 threads

Since each model runs at a different speed, comparing raw standard deviations penalizes the faster models. So I computed the standard deviation divided by the mean myself, a value not in the CSV, and call it "relative wobble" here. Runs judged invalid are excluded from the comparison below; I covered how they were judged invalid in [the post about the five invalid runs](/posts/llm-bench-invalid-five/).

## During generation, three hot rows jumped out

First, the 9 valid rows for `tg128`, the answer-generation test, sorted by relative wobble with peak temperature alongside.

| Model | Threads | Mean (tok/s) | Std dev | Relative wobble | Peak temp |
| --- | --- | --- | --- | --- | --- |
| lfm2.5-1.2b | 4 | 4.879 | 0.007 | 0.14% | 67.7°C |
| qwen3.5-0.8b | 4 | 5.123 | 0.008 | 0.16% | 66.7°C |
| exaone-4.0-1.2b | 4 | 4.339 | 0.009 | 0.21% | 68.2°C |
| granite-4.0-h-1b | 4 | 2.937 | 0.008 | 0.27% | 67.7°C |
| llama-3.2-1b | 4 | 4.502 | 0.016 | 0.36% | 68.7°C |
| gemma-3-1b | 4 | 4.519 | 0.020 | 0.44% | 67.2°C |
| llama-3.2-1b (27th) | 3 | 4.499 | 0.065 | 1.44% | 76.4°C |
| qwen3.5-2b | 4 | 2.407 | 0.041 | 1.70% | 76.0°C |
| hyperclovax-seed-1.5b | 4 | 3.524 | 0.063 | 1.79% | 76.4°C |

The six rows that peaked at 66.7–68.7°C had a relative wobble of 0.14–0.44%, while the three that reached 76.0–76.4°C jumped to 1.44–1.79%. The hot rows wobbled roughly 3 to 13 times as much as the cool ones.

I checked whether something other than temperature could explain it. My first guess was that slow models simply ran longer, but granite, at 2.937 tokens per second, is slower than hyperclovax and still stayed at 67.7°C and 0.27%. In the other direction, Llama at 3 threads on the 27th was fairly fast at 4.499 tokens per second and still wobbled 1.44%. I also looked at how much CPU other processes used (`other_cpu_pct`), with the same result. Llama at 3 threads on the 27th was the highest at 1.4%, but hyperclovax, which wobbled just as much, was at 0.6%, no different from the cool rows (0.6–1.0%).

## Runs that held steady at the same temperature

Up to this point I was tempted to write "the measurement wobbles once the board hits 76°C." The other two tests do not allow that conclusion.

- For `pp512`, prompt reading, all 7 valid 4-thread rows peaked at 75.0–76.4°C. Yet their relative wobble was only 0.03–0.11%, smaller even than the cooler `tg128` rows. Llama at 3 threads on the 27th also stayed at 0.04% for `pp512` at 76.0°C.
- For `tg128@d2048`, generation after a long context, the 7 valid rows peaked at a similar 74.0–76.4°C, but the results split. lfm2.5 (0.03%), llama (0.04%) and exaone (0.10%) barely moved, while gemma (1.52%), hyperclovax (1.04%) and qwen3.5-2b (2.11%) wobbled a lot. That qwen3.5-2b row had the largest relative wobble of all the measurements.

In short, all six valid rows with a relative wobble above 1% (3 in `tg128`, 3 in `tg128@d2048`) peaked at 75.5°C or above. But several rows in `pp512` and `tg128@d2048` also went past 75°C and stayed within 0.11%. High temperature is something the big-wobble rows have in common, not something I can call the cause. The CSV I have only shows a correlation.

## Rereading the means with the wobble in mind

With these numbers, back to the opening question. At 4 threads, the 0.017-token gap between Llama 3.2 1B (4.502) and Gemma 3 1B (4.519) is about the same size as their standard deviations (0.016 and 0.020). I did not run a statistical test, but my judgment is that a gap this small is not enough to say either one is faster.

In [the post about the fourth core](/posts/pi4-fourth-core-llm/) I wrote that Llama's generation speed was the same at 3 threads (4.499) and 4 threads (4.502). The difference of 0.003 is far smaller than the 3-thread standard deviation of 0.065, so that conclusion still holds after accounting for the wobble.

## Limits of this record

- The analysis covers only two nights in October. There is no data from measuring the same model and test on another night, so I cannot tell whether a big wobble belongs to the model or to that particular night.
- Repetitions are few, 3 to 5. `tg128@d2048` in particular ran only 3 times, so the standard deviation itself may be unstable.
- The CSV keeps only the mean and standard deviation, not the individual values from each repetition. I cannot tell whether one run spiked or every run wobbled evenly, and I could not confirm how `stddev_ts` was computed.
- Peak temperature is a single maximum over the whole measurement window. From this file alone I cannot see whether the wobbling repetitions overlapped with the hottest moments. I covered the overall temperature picture in [the peak temperature post](/posts/pi4-llm-peak-temperature/).
- Numbers from a Pi CPU are a reference benchmark, not an industry standard.

## What to check next

Under section 3.4 of the design document, the baseline model Llama 3.2 1B is to be measured again every month under the same conditions. As those records pile up, I will be able to see how much the wobble changes from night to night for the same model and test. Lining up the 1-second logger records (section 7.3) with each repetition should then show whether the runs that wobbled most really coincided with rising temperature.
