# Runbooks

> These are target runbooks, not executable procedures yet. The implementation files
> are introduced phase by phase.

| Runbook                             | Purpose                                 |
|-------------------------------------|-----------------------------------------|
| [bootstrap](bootstrap.md)           | first install: Talos to Argo to DNS/TLS |
| [add-app](add-app.md)               | onboard an application                  |
| [postgres](postgres.md)             | shared CNPG cluster, app DBs and dumps  |
| [argocd-upgrade](argocd-upgrade.md) | self-upgrade and recovery               |
| [renovate](renovate.md)             | dependency update bot and version gaps  |
| [restore](restore.md)               | control plane, etcd, QNAP data          |

Keep these current. A runbook that has never been executed is a guess.
