---
name: config
description: Add, change, validate, document, or deploy runtime configuration. Use for env vars, typed config models, class-transformer parsing, class-validator validation, config ports/providers, config defaults, feature flags, intervals, and Helm values layering policy.
---

# Config

Use this skill before adding or changing runtime configuration.

## Workflow

1. Read `references/config.md`.
2. Classify each setting as runtime config, secret, feature flag, interval, external endpoint, or deploy value.
3. Update config model, validation, provider boundary, deployment values, and tests together.
4. Keep manifest details in `$gitops`.
