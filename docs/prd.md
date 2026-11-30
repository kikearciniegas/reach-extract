# Product Requirements

This document summarizes what Reach Extract is, for whom, and why. It points to
the files that own the detail rather than restating them. See the
[documentation index](index.md) for everything else.

> [!NOTE]
> No success metrics, user research, or roadmap are recorded in the repository.
> Those sections are marked `TBD` or `OPEN` and need the owner's input.

## Product

Reach Extract is a read-only social-content extraction stack and portable Agent
Skill. It routes a supplied URL through Agent Reach and OpenCLI, keeps the raw
command output, normalizes it into an evidence bundle, optionally transcribes
audio, and can index instructions found in a transcript without executing them.
Source: [README](../README.md#what-it-does), [Architecture](architecture.md).

Status: `DONE` as a released package (version `0.4.2` in `package.json`).

## Users

Stated or implied by the repository:

- Operators who run the extractor locally from a terminal
  ([Getting started](getting-started.md)).
- LLM agents that load the skill: Codex, Claude Code, Gemini CLI, GitHub
  Copilot, Cursor, OpenCode, Windsurf/Devin
  ([README](../README.md#cross-agent-installation)).
- Users of hosted surfaces (Claude Skills/Cowork, ChatGPT, Gemini Gem) who get a
  reduced-capability workflow
  ([Desktop applications](desktop-apps.md#capability-matrix)).
- Maintainers ([Development](development.md)).

Named personas, target segments, and usage numbers: `TBD`.

## Problem and value

The repository states the value as evidence, not summaries: raw output is
preserved, normalized values point back to their source step and path, and a
missing item is reported as a gap rather than inferred
([Output and evidence](output-and-evidence.md#gaps)). A zero exit code is never
treated as proof that content was captured
([Operations](../skills/social-media-extract/references/operations.md)).

## Scope

In scope (detail in [README](../README.md#what-it-does) and
[Platform routing](../skills/social-media-extract/references/platforms.md)):

| Capability | Owner document |
| --- | --- |
| Platform detection and read-only command plans for 11 platforms | [Platform routing](../skills/social-media-extract/references/platforms.md) |
| Evidence bundle with raw output, normalized record, and manifest | [Output and evidence](output-and-evidence.md) |
| Opt-in ASR and transcript-grounded instruction indexing | [Audio and instructions](audio-and-instructions.md) |
| One shared skill installed for eight clients | [CLI reference](cli-reference.md#agent-installer-cli) |
| Desktop packages for Claude, ChatGPT/Codex, Gemini | [Desktop applications](desktop-apps.md) |

## Non-goals

The project does not publish, like, comment, follow, automate login, bypass
platform controls, execute extracted instructions, or treat an empty successful
process as proof of capture ([README](../README.md#what-it-does),
[Security and privacy](security-and-privacy.md#read-only-operating-model)).
Maintenance non-goals are in
[Development](development.md#non-goals-for-maintenance). The preserved Facebook
scripts are not a foundation for new adapters
([Legacy Facebook prototypes](legacy-facebook-prototypes.md)).

## Known limitations

Owned by [Architecture](architecture.md#current-limitations) and the
[Instagram field report](instagram.md#resolution-status): single URL and
sequential execution, no retry scheduler, resume, or bundle merger, no OCR,
pattern-based instruction classification, and incomplete evidence for Facebook,
LinkedIn, Xueqiu, and parts of Instagram.

## Success measures

`TBD`. The repository defines acceptance criteria for a single extraction
([Operations](../skills/social-media-extract/references/operations.md#acceptance-criteria))
and for packaging (hash-verified archives,
[Distribution formats](distribution-format.md)), but no product-level success
measure such as adoption, release downloads, or extraction quality targets.

## Open decisions

| Item | Status |
| --- | --- |
| Product success measures | `OPEN` |
| Public listing in the Anthropic directory | `OPEN`. The submission steps are documented in [Claude plugin](claude-plugin.md#submit-to-anthropic); no submission is recorded. |
| Public ChatGPT availability | `OPEN`. It requires OpenAI review and publication ([ChatGPT submission](chatgpt-plugin-submission.md)). |
| Support policy beyond the latest `main` commit | `DECIDED`: fixes apply only to the latest commit on `main` ([SECURITY.md](../SECURITY.md#supported-versions)). |
