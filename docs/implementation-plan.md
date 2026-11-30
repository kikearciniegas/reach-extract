# Implementation Plan

> [!IMPORTANT]
> The repository records no roadmap, phases, dates, or owner commitments. This
> plan lists only what the repo shows as delivered, the gates it enforces, and
> open items its own documents name. Ordering and priority of future work are
> `OPEN` and need the owner's decision. Nothing here is a commitment.

## Delivered

| Item | Status | Evidence |
| --- | --- | --- |
| Extraction CLI (`doctor`, `platforms`, `plan`, `extract`) and 11-platform registry | `DONE` | [CLI reference](cli-reference.md), [Platform routing](../skills/social-media-extract/references/platforms.md) |
| Evidence bundle and normalization | `DONE` | [Output and evidence](output-and-evidence.md) |
| Opt-in ASR and instruction indexing (English, Spanish, Chinese cue lexicons) | `DONE` | [Audio and instructions](audio-and-instructions.md) |
| Cross-agent installer | `DONE` | [CLI reference](cli-reference.md#agent-installer-cli) |
| Desktop packages and checksum manifest | `DONE` | [Distribution formats](distribution-format.md) |
| Claude plugin and marketplace manifests, strict validation | `DONE` | [Claude plugin](claude-plugin.md#verification-coverage) |
| Gemini Gem shared | `DONE` | [Gemini Gem](gemini-gem.md) |
| CI aligned to the ci-flow design, branch-protection script, authorship checks | `DONE` | commits `15257c2`, `93e619e`, `68314e5` |
| Instagram profile-URL rejection, caption capability removed, Spanish imperatives | `DONE` | [Instagram](instagram.md#resolution-status) |
| Version `0.4.2` | `DONE` | `package.json`, `plugin.json`; git tags `v0.4.0` to `v0.4.2` |

> [!NOTE]
> The git tags `v0.4.0`, `v0.4.1`, and `v0.4.2` are not ancestors of `main` in
> this checkout, and `main` has 8 commits. How the tags relate to the current
> history is `OPEN`.

## Legacy

The four root Facebook scripts and `build_facebook_actions.py` are preserved
prototypes, not on the roadmap and not a base for new adapters
([Legacy Facebook prototypes](legacy-facebook-prototypes.md)). Whether to keep,
move, or remove them is `OPEN`.

## Open work named by the repository

None of these has an owner, date, or order recorded.

| Item | Source | Status |
| --- | --- | --- |
| Built-in batch and resume support | [Instagram](instagram.md#resolution-status) | `OPEN` |
| Opt-in live Instagram probe in `doctor` | [Instagram](instagram.md#resolution-status) | `OPEN` |
| `no-speech` gap for music-only audio (needs a detector or measured heuristic) | [Instagram](instagram.md#resolution-status) | `OPEN` |
| OCR for on-screen text | [Instagram](instagram.md#resolution-status) | `OPEN` |
| Retry policy for empty YouTube transcripts | [Platform routing](../skills/social-media-extract/references/platforms.md) | `OPEN` |
| Adapter-specific LinkedIn profile posts and Xueqiu symbol comments | [Platform routing](../skills/social-media-extract/references/platforms.md) | `OPEN` |
| Stable Facebook post/reel detail route | [Platform routing](../skills/social-media-extract/references/platforms.md) | `BLOCKED` on OpenCLI exposing a command |
| Retention policy, resume command, bundle merger | [Architecture](architecture.md#current-limitations) | `OPEN` |
| Anthropic directory submission | [Claude plugin](claude-plugin.md#submit-to-anthropic) | `OPEN` |
| ChatGPT portal submission and publication | [ChatGPT submission](chatgpt-plugin-submission.md) | `OPEN`; needs publisher identity verification and portal actions that the repo cannot automate |
| Live model invocation test of the Claude plugin | [Claude plugin](claude-plugin.md#verification-coverage) | `OPEN`; the documented v0.4.0 check did not run one |

## Dependencies

- Extraction depends on Agent Reach and OpenCLI behavior, which changes
  independently ([Architecture](architecture.md#current-limitations)).
- Authenticated platforms depend on the operator's browser session.
- ASR depends on a configured Groq or OpenAI key.
- Public ChatGPT and Anthropic directory availability depends on each
  provider's review.

## Gates

Per change: the required checks `Test`, `Analyze (javascript-typescript)`, and
`Analyze (python)` (`.github/required-checks.json`). Per release: the
[release checklist](development.md#release-checklist). Live platform tests run
only with explicit authorization ([Development](development.md#release-checklist)).

## Owner decisions needed

| Decision | Status |
| --- | --- |
| Which open work items to pursue, and in what order | `OPEN` |
| Whether to pursue Anthropic and ChatGPT directory listings | `OPEN` |
| Fate of the legacy Facebook prototypes | `OPEN` |
| Relationship between release tags and `main` history | `OPEN` |
