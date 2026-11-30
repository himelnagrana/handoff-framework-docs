# Eval report: pipeline vs single-prompt baseline

Summary of one full run of `eval_run.py`. Traces and raw outputs are not included here. They can be regenerated with the repo.

Code and reproduction steps: [handoff-framework](https://github.com/himelnagrana/handoff-framework)
Domain pack: [domain-pack](domain-pack/) in this folder, and the [README](README.md) explains how to use it.

## Setup

- Model: `qwen2.5:3b` through Ollama, temperature 0, context 4096
- Hardware: Apple M1 laptop, local only, no hosted APIs
- Inputs: three synthetic documents and one empty file (see the domain pack for the planted issues)
- Pipeline: one orchestrator call, two worker calls in parallel, one verifier summary call
- Baseline: one prompt, same focus, same output keys

## Results

| Input | Pipeline tokens | Baseline tokens | Ratio | Pipeline wall | Baseline wall | Planted found (pipeline / baseline) | Findings (pipeline / baseline) |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| Essay (3 planted) | 2,115 | 921 | 2.3x | 31.0 s | 25.8 s | 3 / 3 | 4 / 5 |
| Product spec (3 planted) | 2,543 | 808 | 3.1x | 34.5 s | 20.6 s | 1 / 2 | 3 / 3 |
| Meeting notes (0 planted) | 2,246 | 868 | 2.6x | 34.1 s | 23.8 s | 0 / 0 | 5 / 5 |
| Empty file | 102 | 224 | 0.5x | 2.8 s | 4.0 s | rejected / not rejected | 0 / 0 |

Pipeline status: verified on all three documents, with zero retries. The verifier moved no claims on any document.

## What the numbers say

- The pipeline used about 2.3x to 3.1x the tokens of one prompt on the same documents.
- The pipeline did not find more planted issues than the baseline. Across the labelled documents it found 4 of 6, and the baseline found 5 of 6.
- Both over-flagged the clean meeting notes, with five findings each.
- On the empty file, the pipeline stopped at the worker boundary and made no worker model calls. The baseline returned an analysis of an empty document.

## Caveats

- Token counts were identical across two full runs at temperature 0. Latencies moved by up to about six seconds between runs.
- The planted-issue score is a keyword match against the findings text, including the paragraph field. A claim-level scorer would give different numbers.
- Three documents is a small set. These are not real-world results.
- Results are specific to this model and this setup. They should not be read as a general verdict on multi-agent systems.

## Reproduce

```bash
ollama pull qwen2.5:3b
ollama serve
python3 eval_run.py
```

Expect token counts to match this report. Latencies will differ with your hardware.
