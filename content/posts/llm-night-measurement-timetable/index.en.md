---
title: "Measuring 7 small LLMs overnight took 3 h 27 min. Where did the 2 h 26 min outside the measurements go?"
description: "Cross-checking start times and speeds in the overnight CSV from a Raspberry Pi 4B showed that running 7 small LLMs took 3 h 27 min, but by my calculation only about 61 minutes (30%) went into the repeated runs behind the results. The slowest model was not the largest, qwen3.5-2b, but granite-4.0-h-1b (45 min 7 s)."
series: ["pi-llm"]
tags: ["raspberry-pi", "llm", "benchmark"]
sources: [{"title": "experiments/results/llm-bench/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}, {"title": "docs/experiments.md 5.1 지표, 5.2 고정 설정, 7.1 실행 격리, 10 템플릿, 13 진행", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}]
date: "2026-12-21T14:00:13+09:00"
---

I went back to the record of the small LLM runs on the Raspberry Pi 4B from the night of 2026-10-26. This time I followed the start times instead of the results. The first model started at 02:00:04 and the eighth at 05:27:19, so measuring the first 7 models took 3 hours 27 minutes 15 seconds.

When I worked backward from the speeds in the results file, though, the repeated runs that actually fed the results added up to only about 61 minutes across those 7 models, roughly 30% of the total. The other 2 hours 26 minutes do not show up in the measurements. Time per model also ranged from 22 min 46 s to 45 min 7 s, and the slowest model was not qwen3.5-2b, the largest file, but granite-4.0-h-1b at 901MB.

## Rebuilding the overnight timetable from start times alone

From the [first overnight results](/posts/pi-llm-first-night/) to the [peak temperature](/posts/pi4-llm-peak-temperature/), I have read the same [summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv) several times, but I always looked only at the speed, memory and temperature columns. The file has no end times. Each row does have a run ID and a start time, so I can treat the gap between one model's start and the next model's start as that model's time. That gap also includes work outside the measurements, such as loading the model and writing records.

I did not run the measurements myself. The nightly experiment runner did, and I calculated the times from the CSV it left. The conditions are the same as in earlier posts:

- Date: 8 models run in sequence starting 2026-10-26 02:00:04
- Runtime: llama.cpp `v0.6.0@d812350`, all Q4_K_M, 4 threads
- Repetitions: `pp512` 5 times, `tg128` 5 times, `tg128@d2048` 3 times
- Start condition: wait until the CPU is at or below 50°C (up to 10 minutes)

Section 5.2 of [docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md) says the Pi is cooled before each measurement so heat from the previous run does not drag down the next result. Section 7.1 of the same document sets the experiment window to 02:00–05:30, and section 10 caps a single run of the `llm-bench` template at 60 minutes.

## Time per model vs. time spent on measured runs

The "measured run time" column below is not measured directly. I derived it from the processing speeds: 512 tokens × 5 runs for `pp512`, and 128 tokens × 5 and × 3 runs for `tg128` and `tg128@d2048`, each divided by its speed and then summed.

| Model | Start | Until next model | Measured run time (calc.) | Share |
| --- | --- | --- | --- | --- |
| llama-3.2-1b | 02:00:04 | 23 min 01 s | 8.1 min | 35% |
| qwen3.5-0.8b | 02:23:05 | 28 min 28 s | 6.1 min | 22% |
| lfm2.5-1.2b | 02:51:33 | 26 min 56 s | 7.3 min | 27% |
| gemma-3-1b | 03:18:29 | 22 min 46 s | 7.2 min | 31% |
| exaone-4.0-1.2b | 03:41:15 | 25 min 29 s | 9.6 min | 38% |
| granite-4.0-h-1b | 04:06:44 | 45 min 07 s | 12.1 min | 27% |
| hyperclovax-seed-1.5b | 04:51:51 | 35 min 28 s | 10.9 min | 31% |
| qwen3.5-2b | 05:27:19 | unknown | 13.1 min | - |

Leaving out the last model, whose end time is unknown, the 7 models add up to 12,435 seconds in total and about 3,678 seconds of measured runs.

Two things surprised me. First, the model with the fastest runs did not finish first. qwen3.5-0.8b had the shortest measured run time at 6.1 minutes, yet it took 28 min 28 s before the next model started, longer than llama-3.2-1b, lfm2.5-1.2b, gemma-3-1b and exaone-4.0-1.2b. Its share of measured runs, 22%, was also the lowest.

Second, granite-4.0-h-1b. At 901MB it is smaller than qwen3.5-2b at 1,396MB, but it took the longest, 45 min 7 s. Subtracting its 12.1 minutes of runs leaves about 33 minutes outside the measurements. Its `tg128@d2048` row recorded 1,344 pages of swap I/O and was marked invalid. Section 7.4 says an invalid run is retried once the same night, but the CSV has only one row for it, so this file alone cannot tell me whether a retry happened or whether that is why the time grew. lfm2.5-1.2b, also marked invalid that night, finished in an ordinary 26 min 56 s. I covered how the invalid runs were caught in [5 overnight measurements that looked fine on paper](/posts/llm-bench-invalid-five/).

## Where did the other 70% go?

I cannot split the remaining time exactly, because summary.csv has no columns for waiting or load time. These are the candidates I can confirm from the documents:

- **Cooling wait**: before each measurement the runner waits up to 10 minutes for the temperature to drop below 50°C. The `start_temp_c` column shows that, apart from each model's first measurement, every run that night started just under the threshold, at 49.2–49.7°C. The previous run's peak temperature was 66.7–76.4°C.
- **Filling the context**: `tg128@d2048` measures generation speed after the context is filled to 2048 tokens, so the filling itself is not part of the result. Assuming `pp512` speed holds, a single fill would take about 116 seconds for qwen3.5-0.8b and about 296 seconds for granite-4.0-h-1b. The records I read do not say how many times the context was filled.
- **Warmup and loading**: according to section 5.2, each run goes through `llama-bench`'s default single warmup, and the model is loaded into memory with mmap turned off.

Starting temperatures for each model's first measurement also differed. llama-3.2-1b, gemma-3-1b, exaone-4.0-1.2b and hyperclovax-seed-1.5b started at 36.0–38.9°C, while qwen3.5-0.8b, lfm2.5-1.2b, granite-4.0-h-1b and qwen3.5-2b started at 48.7–49.7°C. Three of the first group finished in the 22–25 minute range. Each model was measured only once, though, so I cannot say the first starting temperature and the total time are related.

## The last model ran past 05:30

The eighth model, qwen3.5-2b, started at 05:27:19, 2 min 41 s before the window closed. All three of its rows are in the CSV anyway, and its runs alone add up to 13.1 minutes, so by my calculation it ran until at least around 05:40. Section 13 says the runner "runs until 05:30" when conditions allow. From the records I read, I cannot tell whether that is the last moment a new job may start or the moment everything must be finished. The ninth job in the `round1-bench` plan (the baseline model at 1–3 threads) started at 02:00:04 the following night.

## Limits and next steps

- This is a single night on a single Pi, with each model run once, so treat it as a reference only.
- "Measured run time" is derived from average speeds and may differ from the real run time.
- The gaps between models mix loading, record-keeping and possible retries, and with no end times the last model's total time is unknown.
- The run folders keep 1-second temperature and memory logs (`telemetry.csv.gz`), but I can only read summary.csv. With those logs I could count the cooling wait separately.

In round 2, when the 1.5–2.2GB models are measured, each model may take longer. I will rebuild the timetable the same way then and compare how many models fit into one night.
