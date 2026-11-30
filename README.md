# handoff-framework docs

Companion docs for the handoff-framework example. The code lives in the repo linked below. This folder holds the domain pack that defines the `document_brief` task, and the eval report from one full run.

Code and reproduction steps: [handoff-framework](https://github.com/himelnagrana/handoff-framework)

## What is here

| Path             | What it is                                                                    |
| ---------------- | ----------------------------------------------------------------------------- |
| `domain-pack/`   | The domain configuration, the labelled test inputs, and the eval ground truth |
| `eval-report.md` | Results of one full run of `eval_run.py`, pipeline vs single-prompt baseline  |

## Domain pack

The domain pack holds everything that defines the `document_brief` task. It holds none of the code.

The folder mirrors the layout of the repo root, so you can copy it over a clone of the repo:

```bash
cp -R domain-pack/. /path/to/handoff-framework/
```

This overwrites `domains/document_brief/`, `eval/ground_truth.json`, and the files in `input/` with the same names. Back up anything you have changed first.

### Files

| File                                                          | What it controls                                                                                 |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `domain-pack/domains/document_brief/config.json`              | Model name, Ollama host, context size, retry budget, default focus, default constraints per role |
| `domain-pack/domains/document_brief/schemas.json`             | The output shape each worker must return                                                         |
| `domain-pack/domains/document_brief/prompts/orchestrator.txt` | How the orchestrator turns the focus prompt into per-role rules                                  |
| `domain-pack/domains/document_brief/prompts/structure.txt`    | System prompt for the structure worker                                                           |
| `domain-pack/domains/document_brief/prompts/evidence.txt`     | System prompt for the evidence worker                                                            |
| `domain-pack/domains/document_brief/prompts/verifier.txt`     | System prompt for the final summary                                                              |
| `domain-pack/domains/document_brief/prompts/baseline.txt`     | System prompt for the single-prompt baseline                                                     |
| `domain-pack/eval/ground_truth.json`                          | Planted issues in the labelled test inputs, used by the eval                                     |
| `domain-pack/input/`                                          | Synthetic test documents, plus one empty file for the rejection check                            |

### Planted issues

The labelled inputs are synthetic. The planted phrases are the issues the eval looks for:

- `sample-product-spec.md`: "40%", "fastest", "generally agree"
- `sample-essay.md`: "twice as fast", "well known", "nobody reads"
- `sample-meeting-notes.txt`: none
- `empty.txt`: expected to be rejected before any model call

### How to reuse it for your own task

1. Copy `domains/document_brief/` to `domains/<your_domain>/` in the repo.
2. Change the prompts and schemas to match your task.
3. Change the `DOMAIN` path in `pipeline.py` to point at the new folder.
4. Keep the required keys in `schemas.json` in line with the keys the agents read. The agents currently check for `thesis`, `key_claims`, `outline`, `findings`, and `confidence`.

The core and the agents do not need to change for a new text task.

### Config

`config.json` sets the model to `qwen2.5:3b`, the Ollama host to `http://127.0.0.1:11434`, and the context size to 4096. Each worker gets a context budget of 2000. The default focus is "summarise for a technical audience". Each role has its own default constraints.

Keep provider keys out of this file. If you ever add a hosted provider, read its key from an environment variable.

## Eval report

[eval-report.md](eval-report.md) has the results table, what the numbers say, the caveats, and the steps to reproduce the run.

## Caveats

- Matching is a loose keyword check on the findings text, not on the claim alone.
- The example prompts were written once for a 3B model and were not tuned. A larger model may need different wording.
- Results depend on the model and the setup. They are not a general verdict on multi-agent systems.
