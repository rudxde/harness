# Kubernetes Integration Reference

Use this for application code that calls the Kubernetes API. Static manifests and ArgoCD state belong in `$gitops`.

## Adapter Boundary

Kubernetes clients should sit behind application ports.

```ts
export abstract class WorkloadStatusPort {
  abstract getStatus(name: string, namespace: string): Promise<WorkloadStatus>;
}
```

Application code should not depend on raw Kubernetes client types.

## File Shape

```text
outbound/kubernetes/
  kubernetes.adapter.ts
  kubernetes.client.ts
  kubernetes.mapper.ts
  kubernetes.config.ts
  kubernetes.adapter.spec.ts
```

## Client Setup

Rules:

- Load in-cluster config in Kubernetes.
- Support kubeconfig only for local/dev tooling when policy allows.
- Read namespace, API group, and timeouts from validated config.
- Use least-privilege service accounts.
- Set request timeouts.
- Avoid cluster-wide watches unless required.

## Resource Operations

Rules:

- Use labels/selectors consistently.
- Prefer server-side apply or replace with resource version when appropriate.
- Handle `404` as missing resource, not unexpected failure.
- Handle `409` conflicts with explicit retry/read-refresh policy.
- Keep custom resource API versions explicit.
- Do not blindly overwrite unknown fields owned by other controllers.

## Watchers

For watch-based adapters:

- Filter by namespace and labels.
- Reconnect with backoff.
- Treat watch closure as normal.
- Resync periodically to recover missed events.
- Bound event handler work.

## Status Mapping

Map Kubernetes details to domain/application status.

Examples:

| Kubernetes state | Application status |
| --- | --- |
| Resource missing | Not created |
| Desired generation not observed | Reconciling |
| Ready condition true | Ready |
| Failed condition true | Failed |
| Timeout waiting for ready | Degraded |

Do not leak raw resource objects to use cases.

## Security

- Scope RBAC to required resources and verbs.
- Never log service-account tokens.
- Avoid accepting arbitrary resource names from users without validation.
- Validate namespace access for multi-tenant systems.

## Tests

Required tests:

- Client config selection.
- Resource mapping to application status.
- Create/update conflict behavior.
- Missing resource behavior.
- Watch reconnect behavior when implemented.
- RBAC-sensitive operations are covered by manifest review in `$gitops`.
