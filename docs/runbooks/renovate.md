# Renovate

> Status: implemented. Runs in-cluster as a CronJob using a GitHub App.

Renovate watches dependency versions in `home-gitops` and `home-infra` and opens
pull requests when upstream releases appear. Merging a PR is the only way it
changes Git; Argo CD then deploys the merged manifest. It has no cluster
credentials and can only touch the two repositories it is installed on.

## How it runs

- `platform/renovate/` holds the ConfigMap with the token-minting and runner
  scripts, the ExternalSecret for the GitHub App private key, and the CronJob.
- `clusters/home/platform/renovate.yaml` is the Argo Application.
- Every 4 hours the init container signs a GitHub App JWT with the private key
  from Bitwarden/ESO and exchanges it for a one-hour installation token. The
  main container exports that token as `RENOVATE_TOKEN` and runs Renovate.
- The image is pinned by tag and digest; Renovate bumps it like any other
  Docker dependency.
- Per-repo policy lives in `renovate.json` at the root of each repository.

## GitHub App

- App: `Ionas208-Renovate` (`ionas208-renovate[bot]`), app ID `6327523`
- Installation ID: `195639171` (only `home-gitops` and `home-infra`)
- Private key: Bitwarden Secrets Manager key `RENOVATE_GITHUB_APP_PRIVATE_KEY`,
  synced into Secret `renovate/renovate-github-app` as `private-key.pem`
- Granted repo permissions: contents, pull requests, issues, checks and commit
  statuses (read/write), Dependabot alerts (read), metadata (read). Workflows
  (read/write) is not granted yet; add it before Renovate manages
  `.github/workflows` files, or workflow bumps will be rejected.

To rotate the key, generate a new private key in the app settings, store it in
Bitwarden, wait for ESO to refresh, then delete the old key in GitHub. To add a
new repository, grant the app access in its installation settings and add it
to `RENOVATE_REPOSITORIES` in `platform/renovate/cronjob.yaml`.

## Triggers and policy

- CronJob: every 4 hours (`0 */4 * * *`, `Europe/Berlin`). Runs are skipped
  while the single node is down; the next run catches up.
- Each repo gets a Dependency Dashboard issue listing pending updates and their
  checkboxes.
- `minimumReleaseAge: 3 days` is used when the source provides a timestamp.
- Digest, pin, patch and minor updates automerge using GitHub native auto-merge
  (`platformAutomerge: true`; repo setting `allow_auto_merge` is enabled), then
  Argo syncs. They rebase only on conflicts, so one merge does not stall the
  other open auto-merge PRs. Major updates are PRs only after ticking their
  checkbox on the Dependency Dashboard. Talos is never automerged. Manually
  reviewed PRs can be rebased from the Dependency Dashboard.
- There is no branch protection or CI workflow in these repos, so native
  auto-merge does not wait on external checks. `internalChecksAsSuccess: true`
  keeps Renovate's own minimum-release-age check green. If CI or required
  reviews are added later, configure branch protection and note that Renovate
  cannot approve its own PRs.

## Manual run

```bash
kubectl -n renovate create job --from=cronjob/renovate "renovate-manual-$(date +%s)"
kubectl -n renovate logs -f job/<job-name>
```

Check the issue/PR activity in both repos and the Argo Application:

```bash
kubectl -n argocd get application renovate
kubectl -n renovate get cronjob,job,pods
kubectl -n renovate get externalsecret renovate-github-app
```

If the token mint fails, it logs the GitHub HTTP status without printing the
key or token. Verify the Secret exists and contains a valid PEM:

```bash
kubectl -n renovate get secret renovate-github-app \
  -o jsonpath='{.data.private-key\.pem}' | base64 -d | head -1
```

## What Renovate updates

- Argo CD `Application` Helm chart `targetRevision` values
  (`argocd` manager on `clusters/**/*.yaml`)
- Argo CD git-tag sources: Gateway API and the Traefik CRDs
- Container images in manifests and Helm values
- CloudNativePG `Cluster.imageName` (regex manager), grouped with the backup
  CronJob image
- local-path-provisioner chart and image (grouped)
- snmp-exporter Deployment and generator command (grouped)
- In `home-infra`: OpenTofu providers and `required_version`, and
  `TALOS_VERSION` in `talos/generate.sh`
- GitHub Actions workflow versions, automatically, once workflows are added

## Not managed by Renovate

These need manual attention when they go stale:

- Talos installs on the node: `TALOS_VERSION` PRs only bump the generator.
  Downloading the matching Image Factory ISO, updating `iso_file` in
  `tofu/envs/proxmox/terraform.tfvars`, updating the schematic/doc comments,
  and running `talosctl upgrade` are manual.
- Kubernetes version: follows Talos; there is no separate pin in Git.
- Debian genericcloud image URL and checksum for the agent VM in
  `tofu/envs/proxmox/terraform.tfvars`.
- Host/network firmware and packages: Proxmox OS packages, QTS firmware,
  FRITZ!Box, and the Debian agent VM's OS packages.
- Local workstation CLI versions (`tofu`, `talosctl`, `kubectl`, `helm`).
- Regenerating `snmp.yml` after an exporter config schema change (the version
  link is updated, the rendered config is not).
- Versions quoted in prose/docs (intentionally ignored to avoid noisy PRs).
- Application repositories not yet granted to the GitHub App; add them to the
  installation and `RENOVATE_REPOSITORIES` when they get a `renovate.json`.
