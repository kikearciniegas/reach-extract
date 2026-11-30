# Documentation index

This documentation separates operator guidance from the compact references an
LLM agent loads only when needed.

## Operators and users

| Document | Use it for |
| --- | --- |
| [Getting started](getting-started.md) | Prerequisites, first setup, health checks, and first extraction |
| [CLI reference](cli-reference.md) | Every command, option, exit code, and installer status |
| [Configuration](configuration.md) | Browser state, transcription providers, timeouts, limits, and output location |
| [Output and evidence](output-and-evidence.md) | Bundle layout, provenance, gaps, and interpreting results |
| [Audio and instruction extraction](audio-and-instructions.md) | ASR consent, provider behavior, supported sources, and classifier behavior |
| [Security and privacy](security-and-privacy.md) | Read-only guarantees, credentials, personal data, external transmission, and platform controls |
| [Troubleshooting](troubleshooting.md) | Diagnostics and common failure modes |
| [Instagram](instagram.md) | Rate limits, profile enumeration gaps, and a tested batch procedure |
| [Desktop applications](desktop-apps.md) | Claude, ChatGPT/Codex, and Gemini installation and capability boundaries |
| [Gemini Gem](gemini-gem.md) | Hosted Gem, creation, sharing, smoke tests, and update procedure |
| [Distribution formats](distribution-format.md) | Release artifacts, layouts, builds, and checksum verification |

## Maintainers

| Document | Use it for |
| --- | --- |
| [Architecture](architecture.md) | Modules, control flow, invariants, and extension points |
| [Development and maintenance](development.md) | Tests, validation, platform additions, schema changes, and releases |
| [Legacy Facebook prototypes](legacy-facebook-prototypes.md) | Scope and risks of the preserved one-off browser scripts |
| [Claude plugin](claude-plugin.md) | Native Claude Code/Cowork installation, validation, and submission |
| [ChatGPT submission](chatgpt-plugin-submission.md) | OpenAI listing material, evaluations, and portal normalization |

## Project documents

Standard project documents. Each summarizes and links to the document that owns
the detail.

| Document | Use it for |
| --- | --- |
| [Product requirements](prd.md) | Purpose, users, scope, non-goals, open product decisions |
| [Technical requirements](trd.md) | Stack, constraints, quality gates, integrations |
| [App flow](app-flow.md) | CLI and agent journeys, including error and empty paths |
| [Design brief](design-brief.md) | Output conventions, tone, and listing material (no GUI) |
| [Backend schema](backend-schema.md) | Evidence bundle files and platform registry |
| [Implementation plan](implementation-plan.md) | Delivered work, open items, gates, owner decisions |

## Agent-facing canonical references

These live inside the portable skill so any compatible agent can load them
relative to `SKILL.md`:

- [Skill workflow](../skills/social-media-extract/SKILL.md)
- [Platform routing](../skills/social-media-extract/references/platforms.md)
- [Normalized schema](../skills/social-media-extract/references/schema.md)
- [Operations and acceptance](../skills/social-media-extract/references/operations.md)
- [Agent compatibility](../skills/social-media-extract/references/compatibility.md)

The root [README](../README.md) is the short project entry point.
Authorship and usage terms are recorded in the [copyright notice](../NOTICE.md).
Third-party ownership and disclaimers are recorded in the
[third-party notices](../THIRD_PARTY_NOTICES.md).
