# CLAUDE.md — Strix Codebase Guide

This file provides guidance for AI assistants working in this repository.

---

## Project Overview

**Strix** is a security-testing AI agent platform. It orchestrates an LLM-powered agent inside a Docker sandbox to perform automated penetration testing against web applications, APIs, source code repositories, and domains. It discovers, validates, and reports security vulnerabilities.

- **Package**: `strix-agent`
- **Version**: 0.8.3
- **License**: Apache-2.0
- **Entry point**: `strix` CLI (`strix/interface/main.py`)
- **Python**: 3.12+

---

## Repository Layout

```
strix/                        # Main Python package
├── agents/                   # LLM agent framework
│   ├── StrixAgent/           # Core security-testing agent
│   │   └── strix_agent.py    # Agent orchestrator & scan config
│   ├── base_agent.py         # Async agent loop, Jinja2 prompt loading
│   └── state.py              # AgentState dataclass
├── config/
│   └── config.py             # Env-var / file-based configuration
├── interface/
│   ├── main.py               # CLI entry point, pre-flight validation
│   ├── cli.py                # Headless (non-interactive) execution
│   └── tui.py                # Interactive Textual TUI
├── llm/
│   ├── llm.py                # LiteLLM abstraction (streaming, caching, tools)
│   └── config.py             # LLM config model (model, key, reasoning effort)
├── runtime/
│   └── docker_runtime.py     # Docker sandbox lifecycle management
├── skills/                   # Markdown knowledge base loaded into agent prompts
│   ├── vulnerabilities/      # xss, sqli, idor, ssrf, rce, … (16 skills)
│   ├── frameworks/           # fastapi, nestjs, nextjs
│   ├── protocols/            # graphql
│   ├── technologies/         # firebase_firestore, supabase
│   ├── tooling/              # ffuf, nuclei, nmap, sqlmap, … (9 skills)
│   ├── coordination/         # root_agent (core agent behavior)
│   └── scan_modes/           # quick, standard, deep
├── telemetry/
│   └── tracer.py             # JSONL event log, vulnerability callbacks, OTEL/PostHog
├── tools/                    # Tools the agent can invoke
│   ├── executor.py           # Validates and dispatches tool calls
│   ├── registry.py           # Tool registration & metadata
│   └── …                     # browser, terminal, proxy, python_repl, file_edit, …
└── utils/                    # Shared helpers
tests/                        # Pytest test suite (mirrors strix/ layout)
docs/                         # Documentation
containers/                   # Dockerfile and container configs for sandbox
scripts/                      # Build and utility scripts
benchmarks/                   # Performance benchmarks
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12+ (async/await throughout) |
| LLM abstraction | LiteLLM 1.81.1 (multi-provider) |
| Data validation | Pydantic 2.11.3 (strict mode) |
| Terminal UI | Rich + Textual 4.x |
| Sandbox runtime | Docker SDK 7.1.0 |
| Prompt templating | Jinja2 |
| Retry logic | Tenacity 9.x |
| Observability | OpenTelemetry, PostHog, Traceloop SDK |
| PII redaction | Scrubadub |
| XML parsing | defusedxml |
| Package manager | Poetry 1.8+ |
| Linting/formatting | Ruff (linter + formatter) |
| Type checking | MyPy 1.16 + Pyright 1.1 (both strict) |
| Security scanning | Bandit |
| Testing | Pytest 8.4+, pytest-asyncio (auto mode), pytest-cov |
| Distribution | PyInstaller |

---

## Development Commands

All common tasks are in the `Makefile`:

```bash
make setup-dev      # Install dev deps + pre-commit hooks
make format         # Auto-format with ruff
make lint           # Ruff + Pylint
make type-check     # MyPy + Pyright (strict)
make security       # Bandit static analysis
make check-all      # lint + type-check + security
make test           # Run full pytest suite
make test-cov       # Tests + HTML/XML coverage reports
make pre-commit     # Run all pre-commit hooks
make clean          # Remove __pycache__, .mypy_cache, etc.
make dev            # Full cycle: format → lint → type-check → test
```

---

## Running Tests

```bash
# Full suite
make test

# Single module
poetry run pytest tests/tools/ -v

# Single file
poetry run pytest tests/telemetry/test_tracer.py -v

# With coverage
make test-cov
```

**Important pytest settings** (in `pyproject.toml`):
- `asyncio_mode = "auto"` — all async tests run automatically without `@pytest.mark.asyncio`
- `--strict-markers` and `--strict-config` are enforced
- Coverage is always collected for the `strix` package

---

## Code Style & Conventions

### Formatting
- Line length: **100 characters**
- Formatter: `ruff format` (Black-compatible)
- Import sorting: `ruff` (isort rules), forced single-line imports

### Type Hints
- **Required on all functions and methods** — MyPy and Pyright both run in strict mode
- Use `TypedDict` for structured dicts, not plain `dict`
- Use `Optional[X]` or `X | None` (Python 3.10+ union syntax preferred)
- Pydantic models for all external/internal data schemas

### Naming
- `snake_case` for functions, variables, module names
- `PascalCase` for classes
- `UPPER_SNAKE_CASE` for module-level constants

### Async
- Agent loop, LLM calls, and tool execution are all **async**
- Use `asyncio` directly — do not introduce `trio` or other event loops
- Use `tenacity` for retry logic on LLM and network calls

### Error Handling
- Raise typed custom exceptions (`LLMRequestFailedError`, `SandboxInitializationError`)
- Surface user-facing errors as Rich panels with actionable messages
- Validate at system boundaries (user input, env vars, external APIs) using Pydantic; do not add defensive checks for internal invariants

### Logging
- Use `logging.getLogger(__name__)` per module — never print to stdout in library code
- Structured events go through `strix/telemetry/tracer.py` (JSONL + OTEL)
- PII in telemetry events is scrubbed via Scrubadub before export

### Security
- Parse XML with `defusedxml` only — never `xml.etree` directly
- No hardcoded secrets; all credentials come from environment variables
- Run `bandit` before committing (`make security`)

---

## Environment Variables

### Required
| Variable | Description |
|---|---|
| `STRIX_LLM` | Model identifier, e.g. `openai/gpt-4o`, `anthropic/claude-opus-4-6` |
| `LLM_API_KEY` | API key for the chosen LLM provider |

### Optional LLM
| Variable | Default | Description |
|---|---|---|
| `LLM_API_BASE` | — | Custom API base URL (for local/proxy models) |
| `STRIX_REASONING_EFFORT` | `high` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |
| `STRIX_LLM_MAX_RETRIES` | `5` | LLM retry attempts |
| `LLM_TIMEOUT` | `300s` | Per-request timeout |
| `PERPLEXITY_API_KEY` | — | Enables web search tool |

### Optional Runtime
| Variable | Default | Description |
|---|---|---|
| `STRIX_IMAGE` | `ghcr.io/usestrix/strix-sandbox:0.1.13` | Docker sandbox image |
| `STRIX_RUNTIME_BACKEND` | `docker` | Runtime backend |
| `STRIX_SANDBOX_EXECUTION_TIMEOUT` | `120s` | Max tool execution time |
| `STRIX_DISABLE_BROWSER` | `false` | Disable browser tool |

### Optional Telemetry
| Variable | Default | Description |
|---|---|---|
| `STRIX_TELEMETRY` | `1` | Master telemetry toggle |
| `STRIX_OTEL_TELEMETRY` | — | OpenTelemetry export endpoint |
| `STRIX_POSTHOG_TELEMETRY` | — | PostHog project key |
| `TRACELOOP_API_KEY` | — | Traceloop observability |

---

## Skills System

Skills are Markdown files in `strix/skills/` that get injected into the agent's system prompt. They encode security knowledge, tool usage guides, and agent behavior.

- **Max 5 skills** per agent invocation (configurable)
- Skills are loaded dynamically via `strix/skills/__init__.py`
- Categories: `vulnerabilities/`, `frameworks/`, `protocols/`, `technologies/`, `tooling/`, `coordination/`, `scan_modes/`
- When adding a new skill, register it in the skill manager and add corresponding tests in `tests/skills/`

---

## Agent Execution Flow

```
CLI args → main.py (validate env, check Docker, warmup LLM)
         → StrixAgent.execute_scan(scan_config)
         → BaseAgent loop:
             1. Build prompt (Jinja2 template + skills)
             2. LLM completion (streaming, with tool schemas)
             3. Tool executor → run in Docker sandbox or locally
             4. Parse results, update AgentState
             5. Tracer records events & vulnerabilities
             6. Repeat until finish_tool called or max_iterations reached
         → Output: JSONL events + vulnerability report
         → Exit code 2 if vulnerabilities found, 0 otherwise
```

---

## Docker Sandbox

- **Image**: `ghcr.io/usestrix/strix-sandbox:0.1.13`
- All terminal/browser/proxy tool calls execute inside the container
- Local source code is mounted at `/workspace` inside the container
- Containers are ephemeral — destroyed after each scan
- `docker_runtime.py` manages create, port-map, and destroy lifecycle
- Pre-flight in `main.py` checks Docker availability before starting

---

## Adding a New Tool

1. Create the tool implementation in `strix/tools/`
2. Register it in `strix/tools/registry.py` with name, description, and JSON schema
3. Add execution logic in `strix/tools/executor.py`
4. Write tests in `tests/tools/`
5. If the tool runs in the sandbox, ensure the sandbox image supports the required binaries

---

## Adding a New Skill

1. Create a Markdown file in the appropriate `strix/skills/<category>/` directory
2. Follow the existing skill format (structured headers, concrete examples)
3. Register the skill in `strix/skills/__init__.py`
4. Add a test in `tests/skills/` verifying it loads correctly

---

## CI / Pre-commit

Pre-commit hooks (`.pre-commit-config.yaml`) run on every commit:
- `ruff check --fix` — lint and auto-fix
- `ruff format` — format
- `mypy` — type checking
- `bandit` — security scan
- `pyupgrade` — modernize Python syntax
- Trailing whitespace and end-of-file fixers

CI is defined in `.github/workflows/build-release.yml`.

Always run `make check-all` before pushing to ensure all checks pass.

---

## Output Files

Scan results are written to `strix_runs/<run-name>/`:
- `events.jsonl` — structured event log (every agent action, tool call, LLM response)
- Vulnerability findings embedded in events with severity, CVSS score, and evidence

This directory is in `.gitignore` — never commit scan output.

---

## Key Custom Exceptions

| Exception | Location | When raised |
|---|---|---|
| `LLMRequestFailedError` | `strix/llm/llm.py` | LLM API call fails after all retries |
| `SandboxInitializationError` | `strix/runtime/docker_runtime.py` | Docker container fails to start |

---

## Common Pitfalls

- **Docker must be running** before any `strix` invocation — the pre-flight check in `main.py` validates this
- **Strict type checking** — Pyright and MyPy both run in strict mode; untyped code will fail CI
- **asyncio_mode = "auto"** — do not add `@pytest.mark.asyncio` decorators; they are unnecessary and will cause warnings
- **XML parsing** — always use `defusedxml`; Bandit will flag `xml.etree` usage
- **Exit code 2** — when writing integration tests, note that a successful scan *with vulnerabilities* exits with code 2, not 0
