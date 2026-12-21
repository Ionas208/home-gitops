# Agent access

> Status: implemented. The standalone agent VM uses a dedicated read-only
> Kubernetes identity and direct LAN API access.

## Resources

Managed by Argo CD Application `agent-access` (`clusters/home/platform/agent-access.yaml`),
path `platform/agent-access/`:

- Namespace `agent`
- ServiceAccount `agent/homelab-agent`
- ClusterRole/ClusterRoleBinding `homelab-agent-readonly` — get/list/watch on
  workloads, pods/log, events, nodes, Argo Applications, Gateways/HTTPRoutes,
  cert-manager Certificates, ExternalSecrets; no Secrets read.
- Role/RoleBinding `monitoring/homelab-agent-prometheus` — GET on
  `services/proxy` for `kube-prometheus-stack-prometheus` so the agent can query
  Prometheus without ingress access.
- Secret `agent/homelab-agent-token` (`kubernetes.io/service-account-token`) —
  long-lived token used to build `KUBECONFIG_AGENT` in Bitwarden.

The agent VM is outside the cluster, so it connects to
`https://192.168.178.239:6443` directly. It does **not** depend on the in-cluster
Tailscale API-server proxy, which is unavailable when the cluster is down.

## Seeding / rotation

From `home-infra` with cluster access and `BWS_ACCESS_TOKEN` set:

```bash
make agent-seed
```

`scripts/seed-agent-secrets.sh` reads `agent/homelab-agent-token` and stores the
finished kubeconfig in Bitwarden as `KUBECONFIG_AGENT`. The Kubernetes API
changes remain GitOps PRs; the agent has no write access.
