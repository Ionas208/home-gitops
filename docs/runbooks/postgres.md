# PostgreSQL (CloudNativePG)

> Status: implemented. One CNPG operator and one shared single-instance cluster
> for small personal apps.

## Layout

- Operator: `cnpg` Application, `cloudnative-pg` chart `0.30.0` (operator `1.31.0`),
  namespace `cnpg-system`
- Cluster: `postgres/pg`, PostgreSQL `19.0`, `instances: 1`, no replicas,
  `enablePDB: false`
- Resources: `512Mi` memory / `500m` CPU guaranteed; `10Gi` `local-path` PVC;
  low-memory Postgres tuning in `platform/postgres/cluster.yaml`
- App databases: one non-superuser role + one `Database` CR per app. `mindvault`
  is the first database.
- Password source of truth: Bitwarden Secrets Manager. ESO creates the
  `kubernetes.io/basic-auth` Secret `postgres/pg-<app>` (labelled
  `cnpg.io/reload: "true"`); CNPG reconciles the role password from it.

## Connect

```text
host: pg-rw.postgres.svc.cluster.local
port: 5432
user: <app>
database: <app>
sslmode: require
```

The `mindvault` password is BSM key `POSTGRES_MINDVAULT_PASSWORD`. Its Secret is
`postgres/pg-mindvault`. App namespaces need their own ExternalSecret reading the
same BSM key, because Kubernetes Secrets do not cross namespaces.

```bash
kubectl -n postgres get cluster pg,database
kubectl -n postgres get pods,secret,externalsecret,cronjob
kubectl -n argocd get application cnpg postgres
```

## Add an app

1. Generate a URL-safe password and store it in BSM as
   `POSTGRES_<APP>_PASSWORD`.
2. Add `platform/postgres/externalsecret-<app>.yaml` in namespace `postgres`,
   copying `pg-mindvault`; set the username, target name `pg-<app>`, and BSM key.
3. Add the role under `Cluster.spec.managed.roles` in
   `platform/postgres/cluster.yaml` with `login: true`, `superuser: false`,
   `createdb: false`, `createrole: false`, `connectionLimit: 10`, and
   `passwordSecret.name: pg-<app>`.
4. Add a `Database` CR for the app, owned by that role.
5. Add an ExternalSecret in the app namespace that reads the same BSM key and
   exposes the connection variables to the app.
6. Add the app to `platform/postgres/backup-config.yaml` and mount
   `pg-<app>` at `/secrets/<app>` in `platform/postgres/backup-cronjob.yaml`.
7. Commit and push; let Argo sync. Verify the managed role is reconciled and the
   app can connect.

## Backups

- CronJob `postgres/pg-backup`, daily at `03:30` `Europe/Berlin`
- Runs `pg_dump -Fc` once per app in `backup-config.yaml`, using that app's own
  role Secret (no superuser)
- Keeps 14 daily dumps in `/backups/<app>/`; the PVC mounts QNAP
  `192.168.178.254:/k8s-backups/postgres` directly, so files land in
  `/k8s-backups/postgres/<app>/`
- Alerts `PostgresBackupFailed` and `PostgresBackupStale` live in
  `platform/observability/config/40-rules.yaml`
- No WAL archiving / point-in-time recovery: RPO is the backup interval
  (up to 24 hours)
- QNAP must allow `192.168.178.239` on the `k8s-backups` NFS export

Manual backup run:

```bash
kubectl -n postgres create job --from=cronjob/pg-backup "pg-backup-manual-$(date +%s)"
kubectl -n postgres get jobs
kubectl -n postgres logs job/<job-name>
```

Check the NAS (from the Proxmox host, which mounts `qnap-backups`):

```bash
ls -lh /mnt/pve/qnap-backups/postgres/mindvault/
```

### Restore test

Restore into a scratch database so the live app is untouched:

```bash
kubectl -n postgres exec pg-1 -c postgres -- \
  psql -U postgres -c "CREATE DATABASE mindvault_restore_test OWNER mindvault;"
```

Create a one-off pod that mounts `pg-backups` and `pg-mindvault`, then run:

```bash
PGPASSWORD="$(tr -d '\r\n' < /creds/password)" \
  pg_restore \
  -h pg-rw.postgres.svc.cluster.local \
  -U "$(tr -d '\r\n' < /creds/username)" \
  -d mindvault_restore_test \
  --no-owner --no-privileges \
  /backups/mindvault/<timestamp>.dump
```

Verify the restored data, then clean up:

```bash
kubectl -n postgres delete pod pg-restore-test
kubectl -n postgres exec pg-1 -c postgres -- \
  psql -U postgres -c "DROP DATABASE mindvault_restore_test;"
```

If the whole cluster is lost, Argo recreates `pg` and `mindvault` from Git and
the role password comes back from BSM; restore each app dump into its empty
database with `pg_restore`.

## Password rotation

1. Update the BSM secret value.
2. Wait for ESO to refresh `postgres/pg-<app>`.
3. CNPG reconciles the role password because of the `cnpg.io/reload` label.
4. Restart/reload the app so it picks up the new Secret. Existing connections
   stay up, but new connections need the new password during the change.

## Argo notes

CNPG writes default values into `Cluster.spec` (including fixed
`postgresql.parameters`) and removes `storageClassName` after provisioning the
PVC. `clusters/home/platform/postgres.yaml` ignores those server-side defaults
so the Application stays Synced. If a CNPG upgrade adds another defaulted field,
add it to `ignoreDifferences`.
