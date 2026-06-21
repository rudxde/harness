# Tooling Reference

Use this for agent instructions, repository command policy, generated files, and monorepo tooling.

## Root Files

For this harness repository, keep root files minimal:

- `README.md`

Do not add root `AGENTS.md`, editor-specific instruction files, or agent metadata unless explicitly requested.

For target projects, generate agent instructions only when requested or when the project convention requires it.

## Agent Instructions Template

When generating a target project's `AGENTS.md`, include only project-relevant sections:

```markdown
# AGENTS.md instructions

## Project
- Architecture summary.
- Main apps/libs.
- Important boundaries.

## Commands
- Install.
- Build.
- Test.
- Lint.
- Codegen.

## Git
- Do not stage/commit unless explicitly asked.

## Patterns
- Config.
- Contracts.
- Persistence.
- Deployment.

## Local Instructions
- Read additional instruction files only when relevant.
```

Rules:

- Keep instructions concise and operational.
- Avoid duplicating long architecture docs.
- Prefer links to local docs when they exist.
- Do not include tool-specific instructions unless the target project asks for that tool.

## Command Policy

Before running commands:

- Prefer project scripts over ad-hoc commands.
- Avoid destructive commands unless explicitly approved.
- Do not stage, unstage, commit, amend, reset, or checkout user work unless asked.
- Keep generated changes reviewable.
- Run narrow verification first, then broader checks when needed.

## Nx Policy

Use `nx` directly, not `npx nx`.

Set env when running Nx:

```bash
NX_ISOLATE_PLUGINS=false NX_DAEMON=false nx <target>
```

When running Jest through Nx:

```bash
NX_ISOLATE_PLUGINS=false NX_DAEMON=false nx test <project> --max-workers=50%
```

When running affected/run-many in parallel:

```bash
NX_ISOLATE_PLUGINS=false NX_DAEMON=false nx run-many -t test --parallel=3 --max-workers=25%
```

Rules:

- Keep parallelism bounded to avoid overloading shared machines.
- Prefer project-specific targets for changed areas.
- Use affected commands only when git base/head are clear.

## Package Manager

Detect the package manager from lockfiles:

| Lockfile | Command |
| --- | --- |
| `pnpm-lock.yaml` | `pnpm` |
| `package-lock.json` | `npm` |
| `yarn.lock` | `yarn` |

Do not mix package managers in one repo unless the repo already does.

## Generated Code

Rules:

- Do not hand-edit generated clients.
- Regenerate from the source contract.
- Keep generated output in the path expected by the repo.
- Verify generated code compiles.
- If generated output changes unexpectedly, inspect the generator version and source spec.

## Verification Ladder

Use the smallest useful check first:

1. Typecheck or build changed project.
2. Unit tests for changed project.
3. Contract/codegen validation when APIs changed.
4. Integration/e2e tests only when behavior crosses process boundaries.
5. Manifest rendering/validation when GitOps changed.

## Final Response Norms

When reporting work:

- State changed outcome, not every edit.
- List verification commands run.
- Mention checks not run.
- Mention risks or follow-ups only when real.
