# CLAUDE.md

## What this is

Code release of **ProgPrompt: Generating Situated Robot Task Plans using Large Language Models** (ICRA 2023, NVIDIA).
An LLM (GPT-3 `text-davinci-002` / Codex) is prompted with a pythonic "program" header
(`from actions import ...`, `objects = [...]`) plus a few example task programs with comments
(subgoals) and `assert(...) / else:` state-feedback lines, and completes `def <task>():`.
The plan is then executed step by step in VirtualHome; each `assert` is answered by a second
LLM query on the observed state, `else:` lines are recovery actions. Metrics: SR (all goal
conditions met), Exec (fraction of executable steps), GCR/"PSR" (fraction of goal conditions met).

## Layout

- `scripts/run_eval.py` - entry point: builds the prompt, queries the LLM for every test task,
  runs execution, scores against `data/final_states/final_states_<test_set>.json`.
- `scripts/utils_execute.py` - `LM()` (OpenAI Completion API), state-check prompt, `run_execution()`:
  parses the pythonic plan, executes it in Unity (rendering only) and in VirtualHome's python
  *evolving graph* simulator (`ScriptExecutor`), which defines success and the final state.
- `scripts/utils_aug_env.py` - adds HEATED/WASHED/USED states the graph simulator lacks.
- `data/pythonic_plans/train_complete_plan_set.json` - 34 example programs (prompt pool).
- `data/test_unseen`, `test_seen`, `new_env/env{1,2}` - test tasks with ground-truth VH scripts.
- `data/final_states/` - ground-truth final graphs; `initial_states_env{1,2}.json` (Unity graphs after
  reset + add_character). `final_states.json`, `final_states_train.json` are Git-LFS objects.

## Upstream setup (not used in Docker)

`pip install -r requirements.txt` (openai), VirtualHome at commit `f84ee28` with `*args` added to
`JoinedExecutor.execute`, the Unity v2.3.0 executable, and an OpenAI key:
`python3 scripts/run_eval.py --progprompt-path $(pwd) --expt-name X --openai-api-key K --unity-filename SIM --display 0`.

Known upstream issues: with `--env-id 1/2` `planner_executer` writes to `log_file` before it is
opened (UnboundLocalError); `--load-generated-plans` is `type=bool`, so any value means True.

## Docker (replication)

```
docker build -t osrr/nvlabs__progprompt-vh:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/nvlabs__progprompt-vh:demo
```

- `docker/run_demo.py` imports the unmodified `run_eval.py` and replaces `UnityCommunication`
  and `LM`:
  - `docker/offline_vh.py: OfflineComm` serves scene graphs instead of Unity. env 0 has no shipped
    initial graph: it is rebuilt by a per-fact majority vote over the shipped env-0 ground-truth final
    graphs (validated: the same vote reproduces the shipped env-1/env-2 initial graphs exactly, except
    the character's random spawn; here the character is only `INSIDE kitchen`).
  - `LocalLM`: Qwen2.5-Coder-1.5B (base, Apache-2.0) on CPU, greedy, stop strings, OpenAI-style
    frequency penalty, prefix KV-cache reuse. A stand-in: numbers are not the paper's GPT-3 numbers.
- Stage `oracle`: ground-truth programs of the test set are executed/scored (checks the environment).
- Stage `llm`: full ProgPrompt pipeline on `test_unseen` (10 tasks), prints SR/Exec/GCR and
  `[demo] RESULT: PASS|FAIL`.
- Env vars: `DEMO_STAGES`, `DEMO_TEST_SET`, `DEMO_OUT`, `DEMO_THREADS`, `PROGPROMPT_MODEL`.
- CPU only; no GPU, no Unity binary, no API key needed.
