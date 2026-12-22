# Kubernetes, Backup, Migration & Helpers

## Kubernetes

```bash
opsvault k8s get pods|nodes|services
opsvault k8s status
opsvault k8s doctor
opsvault k8s log <pod-name>
opsvault k8s dashboard
opsvault k8s pod [pod-name]       # inspect a single pod
opsvault k8s install              # deploy opsvault-managed k8s agent
opsvault k8s uninstall            # remove the agent
opsvault k8s register             # register external service into k8s dns
opsvault k8s delete               # delete a k8s resource (L3 — confirm first)
```

`k8s delete` removes arbitrary k8s resources — **L3**: name the exact resource kind/name/namespace, never use label selectors or `--all` without the user spelling them out, and always confirm first.

## Config backup & restore

```bash
opsvault bak create [service]           # snapshot one service (or all if omitted)
opsvault bak list                       # show existing snapshots
opsvault bak restore <backup_name> [service]
opsvault bak delete <backup_name>
```

`bak restore` overwrites the current config — run `opsvault bak create <service>` first so the restore itself can be rolled back. `bak delete` removes a rollback point; never delete the most recent backup of a service.

## Host/engine migration

```bash
opsvault migrate host           # move service data+configs to another host group (L3)
opsvault migrate engine         # convert running service between binary and docker modes (L3)
opsvault migrate status         # show in-flight migration tasks (L0)
```

`migrate engine` is the supported path for switching a service from binary to docker (or vice versa) without data loss — do NOT manually uninstall+reinstall to change modes.

## Top-level helpers

- `opsvault doctor` — host environment health check
- `opsvault init` — first-run config wizard (`--config-only --force` backs up existing configs before overwriting)
- `opsvault reconfig` — safely reconcile `default.yaml` with the latest embedded template (auto-backups first, preserves existing passwords/settings; supports `--dry-run` and `--force`)
- `opsvault upgrade` — self-upgrade the opsvault binary and auto-run `reconfig` (`--force` only forces binary reinstall)
- `opsvault version` — print version + platform info
- `opsvault completion [bash|zsh|fish|powershell]` — generate shell completion
