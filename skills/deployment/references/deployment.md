# Deployment Reference

Use this for release versioning, promotion, and app-to-GitOps handoff. Helm/ArgoCD manifests belong in `$gitops`.

## Principles

- Build artifacts are immutable.
- Promotion changes desired state, not artifact contents.
- Version changes are explicit and reviewable.
- Rollback uses a previous known-good artifact version.
- Application repos should not require manual manifest edits for routine promotion.

## Version Sources

Common version inputs:

- Git tag.
- CI build number.
- Semantic version.
- Image digest.
- Commit SHA.

Prefer image digests for runtime immutability, optionally paired with human-readable tags.

## Handoff Pattern

Application pipeline:

1. Build and test app.
2. Build image.
3. Push image with immutable tag/digest.
4. Trigger GitOps repository update.
5. GitOps pipeline updates desired version.
6. ArgoCD reconciles target environment.

## Marker-Based Version Updates

Use explicit markers in values files or generated version maps.

```yaml
image:
  tag: "1.2.3" #! version:catalog-service
```

Rules:

- Marker names must match deployable app names.
- Update scripts should fail if the marker is missing or duplicated.
- Preserve unrelated YAML formatting when possible.
- Do not update more services than requested.
- Commit messages should identify app, environment, and version.

## Promotion Flow

Recommended environments:

```text
dev -> staging -> prod
```

Rules:

- Promote the same artifact forward.
- Do not rebuild for higher environments unless policy explicitly requires it.
- Require stronger checks for production.
- Keep environment-specific config outside the artifact.

## Rollback

Rules:

- Roll back by setting desired state to a previous artifact version.
- Ensure database/schema migrations are rollback-aware before deployment.
- Keep release notes or deployment metadata sufficient to identify previous versions.
- Avoid destructive migrations in the same release as risky code changes.

## CI/CD Checks

Before version update:

- Tests pass.
- Image exists.
- Image vulnerability policy passes if required.
- OpenAPI/generated clients are current when relevant.
- Migration risk reviewed when schema changes exist.

After version update:

- GitOps repo validates manifests.
- ArgoCD sync health is monitored.
- Smoke tests run where available.

## Review Checklist

- Is the artifact immutable?
- Is the target environment explicit?
- Is config environment-specific and artifact-independent?
- Is rollback safe after migrations?
- Does the update touch only intended services?
- Are version markers present and unique?
