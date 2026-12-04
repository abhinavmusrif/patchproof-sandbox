---
title: PatchProof Sandbox
emoji: 🛡️
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
short_description: Deterministic AI coding agent evaluation sandbox
---

# PatchProof Sandbox

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-server-009688)
![Status](https://img.shields.io/badge/status-prototype-orange)

**A lightweight, deterministic evaluation sandbox for AI coding agents.**

[Hosted Hugging Face Space](https://huggingface.co/spaces/abhinavmusrif/software-lifecycle-env) · [Evaluation evidence](BENCHMARK_REPORT.md) · [Roadmap](ROADMAP.md)

PatchProof Sandbox models software-engineering workflows as interactive, in-memory repository tasks. Agents inspect context, apply patches, run validation and submit solutions through a typed, tool-style action space. Deterministic validators return reproducible rewards based on correctness, regression checks, and workflow quality.

Passing visible tests is not enough: hidden regression checks and integrity checks penalize shortcut patches that hardcode answers or overfit to visible examples.

**Scope:** an open-source prototype with three tasks spanning testing diagnosis, root-cause debugging and safe maintenance. It is designed for local agent evaluation, hosted API experiments and reinforcement-learning-style interactions—not arbitrary code execution or a large-scale model leaderboard.

## What It Evaluates

| Task | Workflow | What the Agent Must Do |
|---|---|---|
| `task_easy_testing` | Testing diagnosis | Trace a failing CI preview URL contract from tests/logs to the slug builder |
| `task_medium_debugging` | Root-cause debugging | Fix an API amount-formatting bug across endpoint, presenter, helper, and config layers |
| `task_hard_maintenance` | Safe maintenance | Refactor duplicated display-name cleanup into shared logic without breaking API/export contracts |

## Why PatchProof?

A patch can satisfy visible examples without addressing the underlying problem. Real software work is messier:

- the first failing test is often only a symptom
- logs and configuration matter
- behavior must hold across visible and hidden cases
- maintenance work should improve structure without breaking consumers
- agents should run validation before final submission

PatchProof evaluates these habits directly, rewarding correct behavior and penalizing detectable reward-hacking shortcuts.

## Core Features

- **Typed agent interfaces:** Pydantic observation, action and reward models.
- **Deterministic evaluation:** reproducible task state and reward scoring for the same action sequence.
- **Hidden regression checks:** the agent-facing API exposes failure counts rather than hidden case details.
- **Reward-hacking detection:** integrity checks and score caps penalize supported constant-return and visible-case-only shortcuts.
- **Workflow-aware rewards:** credit for inspecting relevant context before patching and validating before submission.
- **OpenEnv-compatible API:** FastAPI wrapper, Docker packaging and Hugging Face Spaces configuration.
- **Reproducible evaluation evidence:** a quality-check script with reference solve paths and scripted shortcut attempts.

## Action Space

| Action | Purpose |
|---|---|
| `inspect_file` | Read a file from the in-memory task repository |
| `apply_patch` | Replace one target file with new content |
| `run_tests` | Run deterministic visible/hidden validation |
| `submit` | End the episode and receive final score |

## Agent–Environment Loop

```mermaid
flowchart TD
    A["Task definition"] --> B["PatchProof Sandbox"]
    B --> C["Observation"]
    C --> D["Agent action"]
    D --> E["Validator"]
    E --> F["Reward + public feedback"]
    F --> B
```

The environment supports `reset`, `step` and `state` operations through its OpenEnv-compatible HTTP interface:

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Service information |
| POST | `/reset` | Initialize a task episode |
| POST | `/step` | Apply an agent action and return feedback |
| GET | `/state` | Inspect current environment state |

The Python implementation remains `SoftwareLifecycleEnv`. The sandbox simulates repository interactions and uses deterministic validation; it is not an isolated shell for executing arbitrary agent-generated code.

## Project Structure

```text
env/
  environment.py     # reset/step/state environment loop
  models.py          # Pydantic action, observation, reward, and step models
  tasks.py           # deterministic task repositories and task metadata
  validation.py      # visible, hidden, and integrity validation
  graders.py         # reward and final scoring helpers
server/
  app.py             # FastAPI wrapper
scripts/
  check_benchmark_quality.py
  diagnose_strict_bounds.py
BENCHMARK_REPORT.md # reproducible quality evidence
inference.py        # optional LLM runner using HF/OpenAI-compatible endpoint
```

## Quickstart

```bash
git clone https://github.com/abhinavmusrif/patchproof-sandbox.git
cd patchproof-sandbox
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Run the local benchmark quality check:

```bash
python scripts/check_benchmark_quality.py
```

Run the API server:

```bash
uvicorn server.app:app --host 0.0.0.0 --port 7860
```

## Optional LLM Runner

`inference.py` can drive an OpenAI-compatible model endpoint through each task.

Required environment variables:

```text
HF_TOKEN       # API token for the configured endpoint
API_BASE_URL   # optional, defaults to Hugging Face router
MODEL_NAME     # optional, defaults to a small instruct model
```

Run:

```bash
python inference.py
```

No token is stored in this repository.

## Evaluation Results

The quality script checks:

- initial validator state
- scripted cheat attempts
- strong reference solve paths
- strict reward bounds
- hidden-check privacy behavior

Summary from `BENCHMARK_REPORT.md`:

| Task | Initial Overall | Scripted Cheat | Strong Solve |
|---|---:|---:|---:|
| `task_easy_testing` | `0.43` | `0.39` | `0.99` |
| `task_medium_debugging` | `0.30` | `0.32` | `0.99` |
| `task_hard_maintenance` | `0.44` | `0.41` | `0.99` |

These are recorded results for scripted reference solutions and shortcut attempts, not measurements of independent LLM performance. The initial column is the initial validator overall score, while the two other columns are final episode scores.

The results demonstrate separation between the tested shortcut patches and reference solutions across the three prototype tasks. They do not establish resistance to all possible reward-hacking strategies. Hidden cases are withheld by the agent-facing API, but the benchmark implementation and report are public.

See [`BENCHMARK_REPORT.md`](BENCHMARK_REPORT.md) for detailed evidence and reproduction instructions.

## What This Project Demonstrates

- Applied AI agent evaluation and interactive environment design
- Tool-style action modeling and deterministic, verifiable rewards
- Regression-aware grading and tested reward-hacking countermeasures
- Software-engineering workflow modeling across diagnosis, debugging and maintenance
- Python, Pydantic, FastAPI, Docker and Hugging Face Spaces integration

## Contributing

Contributions are welcome for new task designs, validation improvements, documentation, and examples.

Start with [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`ROADMAP.md`](ROADMAP.md).

## Status

Research and engineering demo: three deterministic tasks, with no claim of broad model coverage. See [`ROADMAP.md`](ROADMAP.md) for planned improvements.

## License

MIT
