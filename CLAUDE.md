# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

AstrBot is an open-source, multi-platform LLM chatbot / Agent framework. The Python backend (`astrbot/`) connects
to messaging platforms (QQ, Telegram, Discord, Slack, WeChat, Feishu, DingTalk, etc.) and LLM/agent providers
(OpenAI, Anthropic, Gemini, Dify, Coze, ...), and exposes a Vue.js WebUI dashboard (`dashboard/`) served from the
same process. Requires Python 3.12+ (see `.python-version`; `pyproject.toml` says `>=3.12`, ruff/pyright target
py310 for broader compat checks).

Note: this repo also ships an `AGENTS.md` and `.github/copilot-instructions.md` with detailed dev conventions —
read those too; the key points are consolidated below.

## Commands

### Backend setup & run
```bash
uv sync                 # install deps (first run can take several minutes)
uv run main.py           # start AstrBot; WebUI on http://localhost:6185 (default creds astrbot/astrbot)
```

### Dashboard (Vue3 + Vite, in `dashboard/`)
```bash
cd dashboard
pnpm install              # first time only
pnpm dev                  # dev server on http://localhost:3000
pnpm build                # production build -> dashboard/dist
pnpm typecheck             # vue-tsc --noEmit
pnpm lint                  # eslint --fix
pnpm generate:api          # regenerate typed API client from ../openspec/openapi-v1.yaml
```
Run `pnpm generate:api` whenever backend API routes / request-response schemas / OpenAPI definitions change.

### Lint / format (Python)
```bash
ruff check .              # lint
ruff format .             # format
```
Always run both before committing. Pre-commit hooks (`.pre-commit-config.yaml`) run ruff-check, ruff-format, and
pyupgrade automatically; install with `pip install pre-commit && pre-commit install`.

### Tests
```bash
uv run pytest ./tests                         # full suite (mirrors CI: scripts/run_pytests_ci.sh)
uv run pytest tests/unit/test_star_base.py    # single file
uv run pytest tests/unit/test_star_base.py::test_name -v   # single test
```
CI creates `data/plugins`, `data/config`, `data/temp` and sets `TESTING=true` before running — replicate that
locally if a test needs it (`scripts/run_pytests_ci.sh` does this for you). Tests live under `tests/` (integration-
style, one file per subsystem/adapter) and `tests/unit/` (unit tests); `tests/fixtures/` holds shared mocks/config
fixtures.

### Git worktrees / PR testing
```bash
make worktree-add <branch> [base-branch]   # create a worktree under ../astrbot_worktree
make worktree-rm <branch>
make pr-test-neo / pr-test-full / pr-test-full-fast   # scripts/pr_test_env.sh helpers
```

### Releases
Use `uv run python scripts/prepare_release.py <version>` from a clean worktree on a `release/*` branch — it syncs
`pyproject.toml` version, `astrbot/__init__.py`, generates `changelogs/vX.Y.Z.md`, and runs required checks. See
`AGENTS.md` "Release versions" for the full branch/tag flow.

## Architecture

### Startup flow
`main.py` → `runtime_bootstrap.initialize_runtime_bootstrap()` → `astrbot.core.initial_loader.InitialLoader.start()`
→ builds `AstrBotCoreLifecycle` (`astrbot/core/core_lifecycle.py`), which initializes core managers, then runs the
core event loop task concurrently with the dashboard server (`astrbot/dashboard/server.py`) via `asyncio.gather`.

### Message pipeline (the core request-handling flow)
Every inbound message flows through an ordered list of pipeline **stages**, defined in
`astrbot/core/pipeline/stage_order.py` (`STAGES_ORDER`):
`WakingCheckStage → WhitelistCheckStage → SessionStatusCheckStage → RateLimitStage → ContentSafetyCheckStage →
PreProcessStage → ProcessStage → ResultDecorateStage → RespondStage`.
Each stage is its own package under `astrbot/core/pipeline/<stage_name>/stage.py`. `ProcessStage` is where plugins
(stars) and/or the LLM/agent runner actually handle the message; `ResultDecorateStage` applies reply prefixes,
text-to-image, TTS conversion, etc.; `RespondStage` sends the result back out through the originating platform
adapter. `bootstrap.py` / `scheduler.py` / `context.py` wire the stage chain together.

### Plugins ("Stars")
Plugins are called **Stars** internally (renamed from "plugin" as of v4.0; handlers are `star_handler`s). Core
logic lives in `astrbot/core/star/` (`star.py`, `star_manager.py`, `star_handler.py`, `context.py`,
`command_management.py`, filters under `star/filter/`). Built-in stars ship in `astrbot/builtin_stars/`
(e.g. `astrbot`, `builtin_commands`); user-installed community plugins load from `data/plugins/`. The public plugin
development surface is `astrbot/api/` (`star/`, `event/`, `platform/`, `provider/`, `util/`, plus the aggregate
`all.py`) — this is the stable API surface third-party plugins import against, so changes here are
compatibility-sensitive. The separate `AstrBot_Plugins_Collection` repo is just the marketplace index/registry of
community plugins, not their source.

### Platforms
`astrbot/core/platform/` defines the platform abstraction (`platform.py`, `astr_message_event.py`,
`astrbot_message.py`, `manager.py`, `register.py`, `webhook_server.py`) and each concrete integration lives under
`astrbot/core/platform/sources/<platform>/` (aiocqhttp/OneBot, telegram, discord, slack, dingtalk, lark/Feishu,
kook, line, mattermost, misskey, satori, qqofficial (+webhook), wecom, wecom_ai_bot, weixin_oc,
weixin_official_account, webchat for the built-in Web ChatUI). Adding a platform means implementing the
`Platform`/adapter interface and registering it via `register.py`.

### Providers (LLM / STT / TTS / embeddings / rerank)
`astrbot/core/provider/` defines the provider abstraction (`provider.py`, `manager.py`, `register.py`,
`func_tool_manager.py`, `entities.py`/`entites.py` (note: both spellings exist, `entities.py` is current),
`modalities.py`). Each concrete backend lives as one file under `astrbot/core/provider/sources/` — LLM chat
sources (openai, anthropic, gemini, zhipu, xai, openrouter, ollama-compatible, kimi_code, longcat, ...), STT
sources (whisper_api/selfhosted, sensevoice, mimo), TTS sources (edge, azure, gemini, minimax, volcengine,
fishaudio, gsv/gsvi, ...), embedding sources, and rerank sources. New model integrations are typically a new file
here plus registration.

### Agent runners
`astrbot/core/agent/` implements the agentic loop on top of providers: `agent.py`, `tool.py`/`tool_executor.py`
(function/tool calling), `context/` (context window management: `compressor.py`, `manager.py`, `truncator.py`,
`token_counter.py`), `handoff.py`, `hooks.py`, `mcp_client.py` (MCP tool integration), `response.py`. Concrete
runners live in `astrbot/core/agent/runners/` — the default `tool_loop_agent_runner.py`, plus integrations that
delegate to external agent platforms (`dify/`, `coze/`, `dashscope/`, `deerflow/`).

### Other core subsystems
- `astrbot/core/config/` — config schema/defaults (`default.py` holds `VERSION`, which should be derived from
  `astrbot.__version__`, not hardcoded).
- `astrbot/core/db/` — persistence layer.
- `astrbot/core/knowledge_base/` — RAG/knowledge base (FAISS + BM25/jieba sparse retrieval).
- `astrbot/core/computer/` — Agent Sandbox: isolated code/shell execution.
- `astrbot/core/cron/` — scheduled tasks.
- `astrbot/core/skills/` — reusable agent skills.
- `astrbot/core/backup/` — data backup/restore.
- `astrbot/cli/` — the `astrbot` CLI entry point (`astrbot init`, `astrbot run`, plugin/config/password commands
  under `cli/commands/`).
- `astrbot/dashboard/` — FastAPI/Quart backend for the WebUI (`api/`, `services/`), paired with the Vue frontend
  in `dashboard/`.
- `astrbot/utils/` vs `astrbot/core/utils/` — general helpers; use `astrbot.core.utils.path_utils` for AstrBot
  data/temp directories (always via `pathlib.Path`, never raw string paths).

### Dashboard (Vue 3 + Vuetify + Vite, TypeScript)
Lives in `dashboard/`, built with pnpm. The production build gets bundled into the Python package via a custom
hatch build hook (`scripts/hatch_build.py`, wired in `pyproject.toml` `[tool.hatch.build.hooks.custom]`) so
`astrbot/dashboard/dist/**` ships inside the installable package even though it's not tracked by VCS. The typed
API client under `dashboard/src/api/generated/` is generated from `openspec/openapi-v1.yaml` — regenerate it after
backend API changes rather than hand-editing.

## Conventions (see `AGENTS.md` for full detail)

- Conventional Commit messages for commits and PR titles (`feat: ...`, `fix: ...`, `chore: ...`).
- English for all code comments, logs, and docstrings; docstrings are mandatory Google-style (`Args:`, `Returns:`,
  `Raises:`) for non-obvious functions.
- Prefer inline implementation over new helper functions; only extract a helper for genuine 3+ call-site reuse or
  when a function would otherwise exceed ~50 lines. Don't restructure existing code beyond what's needed.
- KISS / first-principles: implement the smallest change that solves the actual problem; avoid speculative
  abstractions, config switches, or compatibility layers.
- Keep `[project].version` in `pyproject.toml`, `__version__` in `astrbot/__init__.py`, and `VERSION` in
  `astrbot/core/config/default.py` in sync (the latter should derive from `astrbot.__version__`).
- Consider cross-platform (Windows/macOS/Linux, arm64/x86) and Python 3.10+ compatibility.
- WebUI dialogs: use `text-h3 pa-4 pb-0 pl-6` for dialog titles; use `variant="text"`/`variant="tonal"` for dialog
  buttons; keep Vue components small and avoid duplicated UI code.
- Do not commit report/summary scratch files (e.g. `xxx_SUMMARY.md`).
