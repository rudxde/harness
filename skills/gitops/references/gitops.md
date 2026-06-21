# GitOps Reference

Use this for Helm charts, values, ArgoCD applications, Kubernetes manifests, probes, metrics, external secrets, and environment overlays.

## Repository Shape

Recommended shape:

```text
helm/
  charts/
    <service>/
      Chart.yaml
      values.yaml
      templates/
  environments/
    dev/
    prod/
argocd/
  applications/
  projects/
```

Keep generated or rendered manifests out of source unless the repository convention requires committing them.

## Values Strategy

Use base values plus environment overrides.

```text
values.yaml
values-dev.yaml
values-prod.yaml
```

Rules:

- Base values hold common non-secret defaults.
- Environment values hold replica counts, hosts, resource sizes, and feature toggles.
- Secrets are referenced, not embedded.
- Image tags/digests are updated by deployment automation.
- Keep chart values aligned with `$config` env names.

## Standard Templates

Typical service chart templates:

- `deployment.yaml`
- `service.yaml`
- `configmap.yaml`
- `externalsecret.yaml`
- `httproute.yaml` or `ingress.yaml`
- `serviceaccount.yaml`
- `podmonitor.yaml`
- `kafka-topic.yaml`
- `kafka-user.yaml`
- `networkpolicy.yaml`

Add only resources the service actually needs.

## Labels And Selectors

Use consistent labels:

```yaml
app.kubernetes.io/name: catalog-service
app.kubernetes.io/instance: catalog-service
app.kubernetes.io/component: backend
app.kubernetes.io/part-of: platform
```

Rules:

- Selectors must be stable after creation.
- Use labels for ownership, component, and environment.
- Do not put high-cardinality values in labels.

## ConfigMap And Env

Rules:

- Put non-secret env values in ConfigMaps.
- Put secret refs in ExternalSecrets or Secret references.
- Keep env var names identical to app config names.
- Quote string values to avoid YAML coercion surprises.
- Do not put secret defaults in values files.

## External Secrets

Rules:

- Reference secret-store keys by environment.
- Keep refresh intervals intentional.
- Use clear target Secret names.
- Avoid mixing unrelated app secrets in one Secret when rotation differs.
- Validate required secret references before production rollout.

## Networking

For Gateway API or ingress:

- Keep hostnames environment-specific.
- Route only required paths.
- Configure TLS at the platform-approved layer.
- Avoid wildcard routes unless necessary.
- Keep WebSocket upgrade support explicit when required.

## Probes

Use separate endpoints when available:

- Startup probe for slow boot and migrations.
- Readiness probe for dependency readiness.
- Liveness probe for process deadlock.

Rules:

- Do not make liveness fail because a dependency is temporarily down.
- Readiness may fail when dependencies required for serving are unavailable.
- Startup probe should cover migration-heavy startup.

## Metrics

Use `PodMonitor` or platform equivalent when metrics are exposed.

Rules:

- Label monitors for the monitoring stack selector.
- Keep scrape path and port explicit.
- Avoid high-cardinality metrics in app code.

## Kafka Resources

If using an operator:

- Define topics with partitions, replicas, retention, and cleanup policy.
- Define users with least-required ACLs.
- Keep topic names aligned with `$api`.
- Version topics intentionally when breaking event contracts.

## ArgoCD

Rules:

- Use one Application per deployable unit or a clear app-of-apps pattern.
- Keep sync waves only where ordering matters.
- Use automated sync/prune/self-heal based on environment policy.
- Define ignore differences only with a reason.
- Keep project RBAC scoped by namespace and cluster.

## Review Checklist

- Values contain no secrets.
- Version marker exists for deployable images.
- ConfigMap keys match validated config.
- ExternalSecret references exist for all required secrets.
- Probes match app health semantics.
- Resource requests/limits are set.
- ServiceAccount/RBAC is least privilege.
- ArgoCD app points to the intended chart, path, and environment.
