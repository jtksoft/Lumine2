# AGENTS.md

This file provides guidance to AI coding tool when working with code in this repository.

## Overview

Lumine 2 is a game-playing agent: a 9B vision-language model (Qwen3.5-based) sees the screen at 5 Hz and returns 30 Hz keyboard/mouse actions. Two independent Python packages talk only over HTTP:

- `server/` (package `sash`, Python 3.13, NVIDIA GPU): custom real-time inference engine. Linux/WSL2, or native Windows without a C++ build.
- `client/` (package `lumine2_client`, Python 3.10+): captures the screen, calls the server, injects OS-level input. Windows, experimental Linux.

Each has its own `pyproject.toml`, virtual environment and tests. Tests use `unittest`; no linter or CI is configured.

User docs come in pairs (`X.md` and `X.zh-CN.md`); update both.

## Commands

Use the package's virtual environment: `client/.venv`; for the server `server/.venv`, or `server/.venv-windows` when installed by `server/install.ps1`.

Client, from `client/`:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1   # Linux: bash install.sh
python -m unittest discover -s tests -v
python -m unittest tests.test_package -v                 # one module
python -m unittest tests.test_package.PackageTests.test_every_game_loads_both_mode_endings
python run.py --game cyberpunk_2077_en --max-steps 10    # takes over the real mouse and keyboard; Ctrl+F12 stops
```

Server, from `server/`:

```bash
bash install.sh --model-path /path/to/model              # Windows: install.ps1 -ModelPath ...
bash start.sh --idle-reset-secs 3600                     # Windows: start.ps1; serves on 0.0.0.0:8000 without auth
env -u MODEL_PATH python -m unittest discover -s tests -v
python -m unittest tests.test_config -v                  # one module
python -m sash.check_install --smoke                     # GPU kernels, no weights
MODEL_PATH=... STRICT_NO_POST_WARMUP_JIT=1 python -m sash.check_install --verify-warmup
MODEL_PATH=... python tests/test_server.py               # server logic with the full model
MODEL_PATH=... python -m sash.bench --smoke --json-out bench_report.json
```

Leave `MODEL_PATH` unset for the unit suite, otherwise discovery loads the model. GPU tests skip themselves without CUDA, so a pass on a CPU-only machine does not cover the kernels. On native Windows, INSTALL.md lists this subset: `tests.test_portable_kernels tests.test_paged_kv tests.test_config tests.test_kv_backend_bf16 tests.test_triton_jit_guard`.

## Server architecture

**One process serves one game session.** State persists across requests: the server uses only the system prompt and the current user turn (one frame), ignores earlier `messages`, and prefills just the delta. A changed system prompt, `POST /reset` or the idle timeout starts a new session; concurrent requests get HTTP 409.

- `sash/server.py`: HTTP, session state (`SessionState`), context-window policy, retry of invalid output.
- `sash/engine.py`: weight loading, prefill, and `GraphExecutor`, which owns the caches and CUDA-graph speculative decoding (MTP, 4 tokens per step).
- `sash/protocol/`: action grammar, reply validation, `ReasoningHistory`.
- `sash/kernels/`: per-architecture attention, KV cache, sampling and two-GPU (TP2) kernels.

**SASH context** has two parts: a protected prefix of up to 15 reasoning episodes, then recent action frames. A new thought becomes an episode and clears all action frames (sawtooth); otherwise frames beyond `--action-window-frames` slide out. Compaction into the prefix runs asynchronously after the response. The model mixes 8 attention layers with 24 recurrent GatedDeltaNet layers. KV entries can be evicted and re-rotated, but recurrent state can only be restored from a snapshot, so any change to history must keep KV, RoPE position, GDN snapshot, MTP cache and `ReasoningHistory` consistent.

**Hardware dispatch:** `arch_profile.py` detects the GPU and `kv_backend.py` selects a `KVCacheBackend`: paged FP8 (SM120, SM89), contiguous FP8 (SM90) or contiguous BF16 (`KV_CACHE_DTYPE=bf16`). `ATTENTION_BACKEND` (`fa2`, `fa3`, `portable`) is chosen separately, and an explicit choice must never silently fall back.

**Settings** are environment variables declared once in `sash/config.py`, because TP2 workers inherit the environment. Read them through `config.get_*()`; `test_config.py` rejects direct `os.environ` reads. `config.apply_defaults()` must run before the other `sash` imports, as at the top of `server.py`. After editing the registry, regenerate both docs from `server/` in bash (PowerShell 5.1 redirection changes the encoding):

```bash
python -m sash.config > docs/CONFIGURATION.md
python -m sash.config --lang zh-CN > docs/CONFIGURATION.zh-CN.md
```

**HTTP and session tests** use `tests/server_harness.py`, which executes a fresh `server.py` with a CPU stand-in for `sash.engine`. If `server.py` starts using a new `engine` attribute, add it to `fake_engine()`.

## Client architecture

Dependencies flow `run` → `cli` → `config` / `model` / `env`. `env` stays independent of the other modules except for `canonical_key` from `model/action_protocol.py`; `env/__init__.py` picks the Windows or Linux backend.

`run.py:run_loop` coordinates two single-worker executors, one for inference and one for input. While one action batch executes, the next frame is already being inferred. The next frame is captured only when the previous reply has arrived and the previous batch has finished, just before the new batch is dispatched. If a batch ends before the next reply, the configured movement keys are released at once and other held keys get a 100 ms grace period. On shutdown the input worker must drain before the coordinator releases keys.

The client takes its mode (reasoning or instant) from the server's `/health`; it has no mode flag.

## Contracts across client and server

- **Action format:** `<|action_start|>dx dy wheel<|action_sep|>keys…<|action_end|>` with six 33 ms key slices, optionally preceded by a thought. It is implemented separately in `client/lumine2_client/model/action_protocol.py` and `server/sash/protocol/`, and described in every prompt under `client/prompts/games/`. The model was trained on it: change timing constants, key names and prompts together.
- **Prompts:** the system prompt is `prompts/games/<game>.txt` plus `prompts/modes/<mode>.txt` (`<mode>.en.txt` for games ending in `_en`). Keys under `games` in `client/config.json` must match prompt filenames without `.txt`.

## Git remotes

- Push only to `origin` (`https://github.com/jtksoft/Lumine2.git`) by default. A push request does not include opening a PR.
- Do not interact with `LumineResearch/Lumine2` unless the user explicitly requests that specific operation. This includes fetching, pulling, pushing, and opening PRs.

## Contribution rules (CONTRIBUTING.md)

- Keep PRs under about 500 lines and on one concern. GUIs, launchers and alternative runtimes belong in separate repositories.
- Disclose significant AI assistance in the PR description, and verify on the target OS and GPU. Cross-platform client changes need a Windows regression check.
- Server PRs must attach the Markdown output of `python -m sash.bench --smoke --json-out bench_report.json` from the target GPU. They must not regress SM90/SM120 hot-path latency, change default CUDA graph capture, cause Triton JIT compilation after warmup, or add unbounded fallback paths.
