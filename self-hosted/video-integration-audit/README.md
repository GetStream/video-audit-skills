# video-integration-audit on a model you host

`audit_local.py` runs the checks of the [`video-integration-audit`](../../skills/video-integration-audit/) skill on an open-weights model that you host yourself, for example on a laptop. It is one Python file with no dependencies beyond the standard library.

It is not a skill and no skill needs it. The skill is written for a coding agent driven by a large model, which reads the skill, explores the code with its tools and writes the report. A model of about 27 billion parameters does that job poorly. This script takes over everything that needs no judgement and asks the model only for verdicts. The skill stays the source of the checks: the script reads them from the skill's markdown at run time.

## Run one audit

You need Python 3.9 or later, [Ollama](https://ollama.com) 0.40.17 or later, and enough memory for the model. The measurements below are from a MacBook Pro with 48 GB.

```sh
# 1. a model, and a server with a 65,536-token context
ollama pull inkling-2-mini
OLLAMA_CONTEXT_LENGTH=65536 ollama serve

# 2. this repository
git clone https://github.com/GetStream/video-audit-skills
cd video-audit-skills

# 3. the audit (13 to 19 minutes for a small app on that laptop)
python3 self-hosted/video-integration-audit/audit_local.py --app /path/to/your/app \
  --skill skills/video-integration-audit --out ./audit-out \
  --model inkling-2-mini --answer-as function --max-tokens 12000
```

The report is `audit-out/video-integration-audit.md`. Every prompt and every raw answer is saved next to it, in `audit-out/prompts/` and `audit-out/steps/`. The prompts contain your code, so treat that folder as you treat the code.

| Model | Options |
|---|---|
| `inkling-2-mini` | `--answer-as function --max-tokens 12000` |
| `qwen3.8:27b-nvfp4` (Ollama's MLX engine) | `--answer-as function` |
| `qwen3.8:27b-q4_K_M`, `gemma4:31b-it-q4_K_M` (Ollama's llama.cpp engine) | none: the default is `--answer-as schema` |

`--answer-as` says how the answer's format reaches the model. With `schema` the model server constrains the answer to a JSON schema, which Ollama's llama.cpp engine can do and its MLX engine cannot. With `function` the answer is requested as the arguments of one function call; no function is executed. Any OpenAI-compatible endpoint works with `--endpoint`.

An app with more than about 100,000 characters of code does not fit a 65,536-token context whole. Add `--select`, and the script chooses the code for each call by searching for each check's API names and following imports. The report then says how much of the code each call saw.

`--dry-run` builds and saves the prompts without calling a model.

## What the script does, and what the model cannot do

The script lists the files, detects the SDK, numbers every line, searches for each check's API names, makes eight model calls (one to describe the app, seven for groups of checks), checks every answer against a schema, verifies that every cited file and line exists, and assembles the report. Each call gets three attempts; if the third answer is unusable the audit stops with an error and writes no report.

The model has no tools. It cannot run a command, open a file or reach the network; everything it may use is in the prompt. That limits what text hidden in a codebase could make it do. It does not make a verdict right: a person still has to read the report.

The script makes one kind of network call, to the model server named by `--endpoint` (by default `http://127.0.0.1:11434/v1`). To check that on macOS, run it inside the sandbox profile next to it, which blocks every network destination except `localhost:11434`:

```sh
sandbox-exec -f self-hosted/video-integration-audit/local-only.sb python3 self-hosted/video-integration-audit/audit_local.py ...
```

The profile does not sandbox the model server.

## How well it does

The yardstick is agreement with a large model, not correctness. The reference is the unchanged skill, version 0.2.2, run by Claude Opus 5.5 in Claude Code on six open-source sample apps: 44 checks each, 264 verdicts. A match is the same one-of-four verdict on the same check of the same app. Run twice, the reference agrees with itself on 252 of 264. Answering "pass" to everything would match 76.

On the laptop, one run per number:

| Model and build | Answer format | Skill 0.2.2 | Skill 0.2.3 | Time per audit |
|---|---|---|---|---|
| Inkling 2 Mini | function | 224 | 233 | 17 min |
| Qwen3.8-27B, `nvfp4` | function | 218 | 233 | 13 min |
| Qwen3.8-27B, `q4_K_M` | schema | 214 | 226 | 19 min |
| Gemma 4 31B, `q4_K_M` | schema | 207 | 218 | 18 min |

Skill 0.2.3 adds five clarifications that these runs showed were missing from the skill's text. Three of the six apps had been read when the clarifications were written; on the other three the gain is 2 to 6 of 132.

Of the reference's 68 "fail" verdicts, the small models repeat 59 to 63 and turn about 4 into a "pass". In the cases we read, the model cited the right lines and missed what follows from them across two or three places in the code.

With the unchanged skill in an agent harness instead of this script, a hosted Qwen3.8-27B matched 158 of 264 on six apps where the script matched 207.

## Scope and limits

- Web apps that use Stream Video. For other platforms the script stops after detection; the skill covers more.
- One skill and eleven sample apps, all for one SDK. Agreement with a large model is not correctness.
- Gemma 4 31B completed only three of six audits with `--answer-as function`; use `schema` for it.
- The large-app selection was developed with one 918 KB app as a test case, where it scored as well as showing the whole app in a 1M-token context.
- Options named as experimental at the top of `audit_local.py` were tried and did not improve agreement. `--by-requirement` needs a requirements file that is not published here.
- This is a research port published with its measurements, not a supported product.

Apache-2.0, like the skills.
