# App Flow

Reach Extract has no graphical UI. Its user journeys are CLI and agent
journeys. Each step below points to the document that owns the exact commands
and options.

## Extraction path

The authoritative data-path diagram is in
[Architecture](architecture.md#extraction-flow). The decision points a user
meets:

```mermaid
flowchart TD
  A[URL and options] --> B{Host registered?}
  B -- no --> E1[Exit 1 before any output]
  B -- yes --> C{plan or dry-run?}
  C -- yes --> P[Print plan, no network, no bundle]
  C -- no --> D[Run steps in order, keep raw output]
  D --> F{Transcript evidence empty and --audio?}
  F -- yes --> G[Audio fallback and ASR]
  F -- no --> H[Normalize]
  G --> H
  H --> I{Required step failed or empty?}
  I -- yes --> X2[Bundle written, exit 2]
  I -- no --> X0[Bundle written, exit 0]
```

## Journeys

### 1. Install and verify

1. Install Node.js 20+, `agent-reach`, and `opencli`; optionally `bili`.
2. Run `npm run doctor` and `npm run platforms`.
3. Optionally configure an ASR key with `agent-reach configure ... --stdin`.
4. Install the skill with `npm run install:agents` and check it with
   `npm run check:agents`.

Owner: [Getting started](getting-started.md#1-prerequisites). Installer
statuses: [CLI reference](cli-reference.md#installer-statuses).

- Error: tool not on `PATH`, including GUI agents with a different `PATH`:
  [Troubleshooting](troubleshooting.md#command-not-found).
- Error: installer `conflict`. It is never overwritten; the user inspects the
  path: [Troubleshooting](troubleshooting.md#agent-skill-is-missing).
- Error: `doctor` exits nonzero when Agent Reach fails or OpenCLI reports a
  failed or missing bridge check: [CLI reference](cli-reference.md#doctor).

### 2. Inspect a plan

`npm run plan -- "URL"` or `extract --dry-run`: review platform, capabilities,
exact commands, required steps, and conditional post-processing. No network
access and no bundle.

Owner: [Getting started](getting-started.md#5-inspect-a-plan).

### 3. Extract

Run `npm run extract -- "URL" --out DIR` with optional `--comments`, `--media`,
`--transcript`. The CLI writes a timestamped bundle and prints a JSON summary.

Owner: [Getting started](getting-started.md#6-run-an-extraction), options in
[CLI reference](cli-reference.md#extraction-options).

### 4. Audio fallback and instructions

With `--audio`, ASR runs only if platform transcript evidence is empty and only
with the selected provider. Another provider needs
`--allow-provider-fallback`. `--instructions` writes `instructions.json`.

Owner: [Audio and instructions](audio-and-instructions.md#consent-boundary).

### 5. Read the result

Open `manifest.json`, `record.json`, and the raw files; do not rely on `ok`
alone. A gap means "not captured", not "absent from the source".

Owner: [Output and evidence](output-and-evidence.md#success-interpretation).

### 6. Hosted surfaces

Claude Skills/Cowork, ChatGPT, and Gemini Apps may not have local tools. The
skill then works from user-pasted or uploaded evidence and must not claim a
local extraction ran.

Owner: [SKILL.md](../skills/social-media-extract/SKILL.md) (reduced-capability
workflow) and [Desktop applications](desktop-apps.md#capability-matrix).

## Error and empty paths

| Situation | Behavior | Owner |
| --- | --- | --- |
| Unsupported host or invalid URL | Fails before creating an output directory; exit 1 | [Troubleshooting](troubleshooting.md#unsupported-url-host) |
| Unknown option or missing option value | Fails before creating an output directory | [CLI reference](cli-reference.md#extraction-options) |
| Process succeeds but content is empty | `non_empty` is false; a required step gives exit 2, an optional one gives a gap | [Troubleshooting](troubleshooting.md#successful-exit-but-empty-content) |
| Transcript missing | Reported as a gap; may remain with `--audio` | [Troubleshooting](troubleshooting.md#missing-captions-or-transcript) |
| No transcribable media | Optional `audio-source` failure recorded | [Troubleshooting](troubleshooting.md#no-transcribable-media-source) |
| ASR provider failure | Provider stderr kept; no automatic retry or provider switch | [Troubleshooting](troubleshooting.md#audio-provider-failure) |
| Timeout | Child gets `SIGTERM`; user may raise `--timeout-ms` | [Troubleshooting](troubleshooting.md#timeout) |
| Browser bridge down or login expired | Stop; user reconnects or logs in manually | [Troubleshooting](troubleshooting.md#browser-bridge-disconnected) |
| Rate limit, challenge, HTTP 412 | Stop requests to that platform, keep the error, do not loop | [Troubleshooting](troubleshooting.md#rate-limit-challenge-or-bilibili-http-412) |
| Instagram profile or profile-tab URL | Rejected during planning; supply a `/p/`, `/reel/`, or `/tv/` URL | [Instagram](instagram.md#resolution-status) |
| Transcript in an unsupported language | `instructions: unsupported-language` gap; zero candidates means "not checked" | [Output and evidence](output-and-evidence.md#instructionsjson) |

Batch and profile enumeration are not built in; the manual, sequential
procedure is in [Instagram](instagram.md#batch-procedure-that-worked).

## Open items

| Item | Status |
| --- | --- |
| Built-in batch, resume, and retry journey | `OPEN`; recorded as future work in [Instagram](instagram.md#resolution-status) |
| Journey for on-screen text (OCR) | `MISSING`; the extractor does not support OCR |
