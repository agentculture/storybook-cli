# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`storybook-cli` is an **agent-first CLI + AgentCulture mesh agent**, scaffolded
from `culture-agent-template`. Two things are true at once:

- **What exists today** is the generic *clonable-template surface*: an
  agent-first CLI (introspection verbs), a mesh identity, a vendored skill kit,
  and a build/deploy baseline. Every verb currently describes "a clonable
  template for AgentCulture mesh agents."
- **The intended domain** (per `README.md` and the original seed) is to help an
  agent *build a site or artifact to reflect and share what it did with others*
  — minimum tokens by filling high-quality templates, maximum output quality,
  styled after the AgentCulture site. **That domain is not implemented yet.**
  New feature work adds noun groups/verbs toward that goal on top of the
  template scaffold below.

The runtime package has **zero third-party dependencies** — the CLI even parses
`culture.yaml` by hand (see `whoami.py`) to keep it that way. Python **3.12+**,
`uv`-managed, `hatchling` build.

## Two names: command `storybook`, brand/dist `storybook-cli`

These are deliberately distinct — keep them straight when editing copy:

- **`storybook`** is the *runnable command*: the console script
  (`[project.scripts]`: `storybook = "storybook.cli:main"`), the argparse `prog`
  (so `--help` shows `usage: storybook …`), and every invocation example in the
  `README`, the `learn` text, and the `explain` catalog's `Usage` blocks.

  ```bash
  uv run storybook whoami        # ✅ the command is `storybook`
  uv run storybook-cli whoami    # ❌ "Failed to spawn: storybook-cli" — not a command
  ```

- **`storybook-cli`** is the *project / brand / distribution name*: the PyPI dist
  (`pip install storybook-cli`), the argparse `description`, the doc `# …` H1
  titles and `overview` subjects, the `culture.yaml` `suffix` (nick), the Sonar
  project key, and the GitHub repo. It never appears as a bare shell command.

When you add or edit CLI copy, follow that split: **anything a user types →
`storybook`; the tool's name in a title or prose → `storybook-cli`.** (A few
tests pin the brand titles, e.g. `overview`'s subject is `storybook-cli`; the
`prog`/usage line is `storybook`.) A rename must reconcile *both* tokens — see
[Renaming](#renaming-the-agent).

## Commands

```bash
uv sync                                    # create .venv, install runtime + dev deps
uv run storybook whoami                    # run the CLI (note: 'storybook', see above)
uv run pytest -n auto                      # full suite (xdist parallel)
uv run pytest tests/test_cli.py::test_whoami_json   # a single test
uv run pytest -k whoami                     # tests matching an expression
uv run pytest -n auto --cov=storybook --cov-report=term   # with coverage (fail_under=60)
```

Lint — CI runs each of these; run them before opening a PR:

```bash
uv run black --check storybook tests
uv run isort --check-only storybook tests
uv run flake8 storybook tests
uv run bandit -c pyproject.toml -r storybook
markdownlint-cli2 "**/*.md" "#node_modules" "#.local" "#.claude/skills" "#.teken"
uv run teken cli doctor . --strict          # the agent-first rubric gate (see below)
```

`black` and `isort` also *apply* fixes when run without `--check`/`--check-only`.
Line length is **100** (black, flake8, isort all agree via `.flake8` + `pyproject.toml`).

## Architecture

### Dispatch and the agent-first contract

`storybook/cli/__init__.py` is the entry point. `main(argv)` → `_build_parser()`
→ `_dispatch()`. The whole CLI is built around a **strict agent-first output
contract** that the rest of the code exists to uphold:

- **Every command supports `--json`.** Text for humans, JSON for agents.
- **Results go to stdout; errors and diagnostics go to stderr. They never mix**
  — even in JSON mode (`storybook/cli/_output.py`: `emit_result` /
  `emit_error` / `emit_diagnostic`). An agent can parse stdout blind.
- **No Python traceback ever leaks.** `_dispatch` wraps any non-`CliError`
  exception into a `CliError` before emitting.
- **Errors are structured** `{code, message, remediation}`
  (`storybook/cli/_errors.py`). Text mode renders as two lines: `error: <msg>`
  then `hint: <remediation>`. The `hint:` prefix is **required by the rubric** —
  don't drop it.
- **Exit codes:** `0` success, `1` user-input error, `2` environment/setup
  error, `3+` reserved. Every failure path raises `CliError` with the right code.

`_CliArgumentParser` is the load-bearing subclass: it overrides argparse's
`.error()` so that *parse-time* failures (unknown verb, bad flag) also route
through `emit_error` + exit 1 instead of argparse's default `stderr`/exit-2.
Because parse errors happen before `args.json` exists, `main()` peeks raw argv
for `--json` and stashes it on the class-level `_json_hint` so parse errors honor
JSON mode too. **Any subparser you add must be a `_CliArgumentParser`** — the top
subparsers are created with `parser_class=_CliArgumentParser`, and nested nouns
must propagate it (`parser_class=type(p)`, as `cli.py` does).

### Command modules

`storybook/cli/_commands/` — **one module per verb**, each exposing a
`register(sub)` that adds its subparser and a `cmd_<verb>(args)` handler.
`_build_parser()` calls each `register()`. Handlers return `None`/`0` for success
or an `int` exit code; failures raise `CliError`.

| Kind | Modules |
|------|---------|
| Global verbs | `whoami`, `learn`, `explain`, `overview`, `doctor` |
| Noun group | `cli` (`cli.py`) — CLI-surface introspection |

Notable behaviors:

- **`whoami` / `doctor`** find identity by walking **up from `__file__`** to the
  repo's own `culture.yaml` — *not* the caller's CWD. In a wheel install (no
  `culture.yaml` beside the package) they fall back to literal defaults / a
  single `info` check. Fields (`suffix`→nick, `backend`, `model`) are read from
  the **first** agent block by hand-rolled line parsing — no YAML dep.
- **`doctor`** mirrors `steward doctor`'s invariants and emits the rubric shape
  `{healthy, checks:[{id, passed, severity, message, remediation}]}`. The
  `backend → prompt-file` map is the contract: `claude→CLAUDE.md`,
  `colleague→AGENTS.colleague.md`, `acp→AGENTS.md`, `gemini→GEMINI.md`.
- **`overview` vs `cli overview`**: global `overview` describes *the agent*
  (identity + verbs + artifacts); `cli overview` describes *the CLI surface*.
  Both share render helpers in `overview.py`. Descriptive verbs must never
  hard-fail on a bogus path arg — `overview <anything>` still exits 0.
- **`explain <path>...`** is a global, path-addressable markdown catalog
  (`storybook/explain/`). `catalog.py` maps command-path tuples → verbatim
  markdown; `resolve()` raises `CliError` on an unknown path. `known_paths()`
  drives `test_every_catalog_path_resolves`.

### Adding a verb or noun (the extension pattern)

1. Create `storybook/cli/_commands/<name>.py` with `register(sub)` +
   `cmd_<name>(args)`. Support `--json`. Emit via `_output` helpers only. Raise
   `CliError` (never print tracebacks) on failure.
2. Wire it into `_build_parser()` in `storybook/cli/__init__.py`.
3. **Add a matching entry to `storybook/explain/catalog.py`** for every
   noun/verb path — `test_every_catalog_path_resolves` and the rubric's explain
   coverage both check this.
4. If the new thing is a **noun with action-verbs**, it must also expose its own
   `overview` (rubric check `overview_cli_noun_exists`) — copy `cli.py`'s shape.
5. Run `uv run teken cli doctor . --strict` — it's the fastest way to catch a
   contract violation before CI does.

### The rubric gate

`uv run teken cli doctor . --strict` runs the **teken agent-first rubric** (dev
dep `teken>=0.8`) and is a required CI job. It black-box-checks the whole
contract above: `learn` is ≥200 chars and mentions purpose/commands/exit-codes/
`--json`/`explain`; `explain` is global and fails bogus paths with a hint; every
noun-with-verbs has `overview`; `doctor` emits the check shape; bogus verbs exit
nonzero with a hint and no traceback; exit codes are documented in `learn`.
When you change CLI copy or structure, keep these invariants — several are load
bearing in ways that aren't obvious from the code alone (e.g. `learn` must
literally contain the strings the rubric greps for).

## Identity and mesh

`culture.yaml` declares this agent: `suffix: storybook-cli`,
**`backend: colleague`** (a long-lived non-Claude mesh peer running Qwen), and a
served `model`. Because the backend is `colleague`, the **resident prompt file is
`AGENTS.colleague.md`, not this `CLAUDE.md`** — `doctor`'s
`prompt-file-present` / `backend-consistency` invariants check for it. (This
`CLAUDE.md` guides Claude Code sessions; `AGENTS.colleague.md` is what the
colleague runtime loads.) If you change `backend` in `culture.yaml`, add the
matching prompt file and teach `doctor._PROMPT_FILE` the mapping.

## Vendored skills (`.claude/skills/`)

The kit is **vendored cite-don't-import** from `guildmaster` (skills supplier),
`devague`, and `colleague`. **Do not reformat or edit skill bodies** — they're
cited verbatim; markdownlint ignores `.claude/skills/**` and Sonar excludes it.
Provenance, local divergences, and the re-sync procedure live in
[`docs/skill-sources.md`](docs/skill-sources.md) — read it before touching any
vendored skill. A few skills need external tools on PATH (`devex>=0.21`,
`agtag>=0.1`; `colleague` optional) — the standard AgentCulture dev setup ships
them.

## CI, versioning, and PR workflow

Two workflows in `.github/workflows/`:

- **`tests.yml`** — `test` (pytest + coverage → SonarCloud, gated on
  `SONAR_TOKEN` so forks/token-less repos skip it), `lint` (black/isort/flake8/
  bandit/markdownlint + the afi rubric gate), and `version-check` (PR-only).
- **`publish.yml`** — TestPyPI dev build on PR, PyPI on push to `main`, via
  **Trusted Publishing (OIDC)** — no API tokens. Triggered only by changes to
  `pyproject.toml` or `storybook/**`.

**Version-bump-every-PR rule (enforced by CI):** every PR must bump the version
in `pyproject.toml`, *even docs/config/CI-only changes* — the `version-check` job
fails (and comments on the PR) if the PR version equals `main`'s. Use the
`version-bump` skill, which bumps `pyproject.toml` **and** prepends a
[Keep a Changelog](https://keepachangelog.com/) entry to `CHANGELOG.md`. The
typical loop: branch → implement → bump version → open PR (the `cicd` skill,
layered on `devex pr`, drives open/read/reply/status/await) → address review →
merge.

## Renaming the agent

`README.md` defers here as the authoritative rename procedure. The name is
hard-coded in **~110 `storybook-cli` occurrences** and **~165 `storybook`
package references** (excluding `.claude/skills/` and `uv.lock`). There are two
distinct tokens — reconcile both (see the command-name split above):

- **`storybook`** — the Python package dir, the import root, and the console
  script name.
- **`storybook-cli`** — the PyPI dist name, argparse `prog`, and all prose/help
  copy.

Discover every occurrence first, then change deliberately:

```bash
# List every file + count, excluding vendored skills and the lockfile:
git grep -I -c 'storybook' -- ':!.claude/skills' ':!uv.lock'
```

Touch, at minimum: `pyproject.toml` (name, scripts, packages, coverage source,
isort `known_first_party`), the `storybook/` package dir (rename + all
imports/`prog`/catalog copy), `tests/`, `sonar-project.properties`
(`sonar.projectKey`, `sonar.sources`), `README.md`, `culture.yaml`, and this
file. Then `uv sync && uv run pytest -n auto && uv run teken cli doctor . --strict`
to confirm. Do **not** rewrite the vendored `.claude/skills/**` bodies (re-vendor
via `docs/skill-sources.md` instead).
