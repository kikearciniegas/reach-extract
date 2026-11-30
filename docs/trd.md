# Technical Requirements

Stack, constraints, quality budgets, and integrations, each pointing to the file
that owns it.

## Stack

| Item | Value | Source |
| --- | --- | --- |
| Runtime | Node.js `>=20`; CI pins `20.20.2` | `package.json` `engines`; `.github/workflows/ci.yml` |
| Module system | ES modules (`"type": "module"`) | `package.json` |
| npm runtime dependencies | None; built-in Node modules only | [Getting started](getting-started.md#1-prerequisites) |
| Test runner | `node --test`, offline | [Development](development.md#local-checks) |
| External tools | `agent-reach`, `opencli`; optional `bili` | [Getting started](getting-started.md#1-prerequisites) |
| Skill validator | `uv` resolving PyYAML (development only) | [Troubleshooting](troubleshooting.md#validator-cannot-download-pyyaml) |
| Archive builder | Node plus system `zip` | [Distribution formats](distribution-format.md#build-and-verify) |
| CI | GitHub Actions: CI, CodeQL, dependency review, release | `.github/workflows/` |

The legacy `build_facebook_actions.py` is a preserved prototype, not part of the
stack ([Legacy Facebook prototypes](legacy-facebook-prototypes.md)).

## Architecture

Modules, control flow, and extension points are owned by
[Architecture](architecture.md#module-responsibilities); the data path is in
[Architecture](architecture.md#extraction-flow). The integrations around it:

```mermaid
flowchart LR
  U[Operator or agent] --> CLI[reach-extract.mjs]
  CLI --> OC[OpenCLI]
  CLI --> AR[Agent Reach]
  CLI --> BI[bili optional]
  OC --> BR[Authenticated browser session]
  OC --> SITE[Social platform]
  AR --> ASR[Groq or OpenAI ASR]
  CLI --> OUT[Evidence bundle on disk]
```

## Constraints

Hard rules, owned by [Architecture](architecture.md#core-invariants):

- Every platform step is declared in the registry; commands are argument arrays
  run with `shell: false`.
- Raw stdout and stderr are always kept; process success and evidence presence
  are separate facts.
- ASR needs `--audio`; cross-provider transmission needs a second flag.
- Login and anti-abuse controls are never automated or bypassed.
- Skill discovery paths are never overwritten.

Execution is single-URL and sequential
([Architecture](architecture.md#current-limitations)).

## Quality budgets

The repository records no performance, latency, or coverage budgets: `TBD`. The
gates it does enforce:

| Gate | Where |
| --- | --- |
| `Test`, `Analyze (javascript-typescript)`, `Analyze (python)` are required checks on `main` | `.github/required-checks.json` |
| Tests, docs check, skill and manifest validators, desktop build, installer dry-run | `.github/workflows/ci.yml` |
| Gitleaks, production dependency audit, CodeQL, dependency review | `.github/workflows/` |
| Default step timeout 90,000 ms; Bilibili audio at least 300 s; ASR at least 600 s | [Configuration](configuration.md#project-options) |
| Audio items per run: default 5, maximum 20 | [Configuration](configuration.md#project-options) |

## Integrations

| Integration | Role | Owner document |
| --- | --- | --- |
| Agent Reach | Diagnostics, ASR, credential configuration | [Configuration](configuration.md#agent-reach) |
| OpenCLI | Site adapters and browser bridge | [Configuration](configuration.md#opencli-and-browser-state) |
| Groq, OpenAI | Optional ASR providers | [Audio and instructions](audio-and-instructions.md#provider-behavior) |
| Claude Code and Cowork | Native plugin and marketplace | [Claude plugin](claude-plugin.md) |
| Claude Skills | Uploadable skill ZIP | [Desktop applications](desktop-apps.md#claude-desktop-skills) |
| ChatGPT and Codex | Agent Plugin manifest and OpenAI overlay | [ChatGPT submission](chatgpt-plugin-submission.md) |
| Gemini Apps | Reduced-capability Gem instructions | [Gemini Gem](gemini-gem.md) |
| Eight named agent clients | Shared skill via `.agents`, `.codex`, `.claude` links | [Agent compatibility](../skills/social-media-extract/references/compatibility.md) |

Release artifacts, manifest versions, and checksums:
[Distribution formats](distribution-format.md).

## Security and privacy

Owned by [Security and privacy](security-and-privacy.md), plus
[SECURITY.md](../SECURITY.md) and [PRIVACY.md](../PRIVACY.md). The read-only
model is in [its own section](security-and-privacy.md#read-only-operating-model).

## Open items

| Item | Status |
| --- | --- |
| Performance and latency budgets | `TBD` |
| Test coverage target | `TBD` |
| Tested Node versions beyond the CI pin | `TBD` |
