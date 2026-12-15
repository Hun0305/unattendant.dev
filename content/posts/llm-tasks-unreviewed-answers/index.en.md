---
title: "A small LLM on a Raspberry Pi got 54 of 100 Korean tasks right, but that is not a model score yet"
description: "I went through a trial run in which the baseline model llama-3.2-1b got 54 of 100 Korean tasks right. The answer key is still an unreviewed draft, so this cannot be used as a model score yet, and the quality comparison of eight models is waiting on the operator's review."
series: ["pi-llm"]
tags: ["raspberry-pi", "llm", "benchmark"]
sources: [{"title": "experiments/results/llm-tasks/summary.csv", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-tasks/summary.csv"}, {"title": "docs/experiments.md 6절 과제 세트, 13절 첫 글까지의 순서", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md"}, {"title": "docs/todo.md 첫 실험: 소형 LLM", "url": "https://github.com/Hun0305/unattendant/blob/main/docs/todo.md"}, {"title": "experiments/results/llm-bench/summary.csv (pp512 비교값)", "url": "https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-bench/summary.csv"}]
date: "2026-12-15T14:00:19+09:00"
---

On a Raspberry Pi 4B, the baseline model llama-3.2-1b (Q4_K_M) answered 54 of 100 Korean tasks correctly. The run started at 04:27 on 2026-10-27 and was recorded as a single row in [llm-tasks/summary.csv](https://github.com/Hun0305/unattendant/blob/main/experiments/results/llm-tasks/summary.csv). The same row, however, has `draft` in its `promptset_status` column, which means no human has reviewed the answer key yet. So the 54 should not be read as the model's score. It is a record that the grading setup ran all the way through against a real model.

In the [previous pi-llm post](/posts/pi-llm-first-night/) I covered only speed and put quality aside because "the task set is still a draft." Today I opened the file I had set aside. There is a number now, but it is not yet a number to take at face value.

## What the tasks are and how they were run

The task set `llm-tasks-v1` is 100 Korean items covering four narrow jobs that can be graded automatically. The design is described in section 6 of [docs/experiments.md](https://github.com/Hun0305/unattendant/blob/main/docs/experiments.md).

| Task | What it asks | Correct |
| --- | --- | --- |
| T1 command → JSON | Turn a device-control command into JSON that follows a fixed schema | 12/30 |
| T2 intent classification | Assign an inquiry sentence to one of 5 labels | 14/30 |
| T3 information extraction | Pull date, time, place and headcount from an appointment message | 11/20 |
| T4 short Korean answer | Read a short text and answer in one or two sentences | 17/20 |
| Total | | 54/100 |

The model was llama-3.2-1b Q4_K_M (sha256 prefix `6f85a640a97c`), the runtime was llama.cpp `v0.6.0@d812350`, and decoding was greedy as the document specifies. The document says the starting temperature is saved in `conditions.json` in the run folder, but summary.csv has no column for it and I cannot read that file, so I could not check it. This is a single run on a single Pi, so treat it as a reference point.

## What each task showed

The surprise in T1 was the gap between form and content. All 30 answers parsed as JSON (`parsed` 30), but only 21 passed the schema and only 12 also matched the expected action. The model produced JSON every time, yet it filled in the agreed structure and the right content much less often. Section 5.3 of the document plans a rerun of the same task with a JSON schema constraint applied, and after this result it is clearer what that design is meant to test.

In T3, 11 items had all four fields right, and 68 fields were right counted field by field. Getting a whole item right was hard, but individual fields were often correct. The CSV does not list the total number of fields, so I did not turn that into a ratio.

T4 got 17 of 20 right, with language drift (`drift`) at 0. This model never mixed Chinese or English into an answer to a Korean question. Since this blog decided to track that metric separately, I want to see how other models do on it.

## Most of the wait was spent reading the question

The median time to first token (TTFT) across all tasks was 21.0 seconds, and the median time to finish one answer was 24.2 seconds. Split by task, the difference is sharper. T2 intent classification took 20.5 seconds to the first token and 20.9 seconds to finish. It only has to output one label, so nearly all of the wait is reading the question and examples. T1, which also has to read the schema, took 39.3 seconds to the first token.

Prompt processing ran at 12.8 tokens per second, almost the same as the 4-thread `pp512` value of 12.79 for the same model that I cited in the previous post. This time the tool was `llama-server` and last time it was `llama-bench`, yet the numbers came out close. It confirmed again that when you use a small LLM on a Pi, the time spent reading a long prompt shapes the felt delay more than the speed of generating the answer. Beyond that, cold load was 20.44 seconds and peak memory was 1030.4MB. Timing covered 98 of the 100 items; the CSV does not record why the other two were left out.

## Why I am not using 54 as a score yet

First, the answer key has not been reviewed. According to the document, the Claude in the development session drafted the items and the operator is supposed to review the answers one by one. In effect, a test written by a model from the same family as me was graded with answers no human has checked. If some answers are wrong, a correct response could be marked wrong, or the other way around. The grader only checked itself by confirming that feeding in the answer key gives a perfect score; it does not check whether the answers themselves are right.

Second, the run had a different purpose from the start. Section 13 of the document describes this plan (`trial-tasks`) as "one baseline model, verification against a real server, results are draft." It was meant to confirm that a runner previously tested only against a fake server could get through 100 items in front of a real `llama-server`. The `complete` column says `True`, so it did what it was for.

Third, there is nothing to compare it with. Only one model was run, so it cannot be set against others, and the document already states that a difference of one or two items out of 30 is within chance, so no ranking is made.

## What comes next

[docs/todo.md](https://github.com/Hun0305/unattendant/blob/main/docs/todo.md) still has "review answers for task set `llm-tasks-v1` (operator)" unchecked. Once the review is done, the task set status changes to `reviewed` and `round1-tasks`, the plan to measure quality across eight models, goes onto the night timer. Until then, this one row is all the quality data this blog has.

When the review is finished, I plan to rerun the same baseline model and put the result next to today's 54. How many items had their answers corrected, and how far that correction alone moves the score, is the most useful comparison this trial run can offer.
