---
name: deployment
description: Manage release and version promotion. Use for immutable app versions, release tags, workflow dispatch from app repo to GitOps repo, marker-based version updates, deployment ownership boundaries, and avoiding manual edits to workflow-owned versions.
---

# Deployment

Use this skill when changing how versions are promoted.

## Workflow

1. Read `references/deployment.md`.
2. Separate build artifacts from desired cluster state.
3. Use immutable versions and marker-owned updates.
4. Keep manifest shape in `$gitops`.
