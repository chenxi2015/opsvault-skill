# Services, Recipes & Troubleshooting

## Service-specific flags & interactive shells

```bash
opsvault mysql install [--root-pwd xxx]
opsvault redis install [--pwd xxx]
opsvault rabbitmq install [--admin-user admin --admin-pwd xxx]
opsvault minio install [--pwd xxx] [--random-pwd]   # --random-pwd generates + persists a strong password
```

When credential flags are omitted and a password is required, OpsVault auto-generates a strong password, persists it to config, and prints it once — tell the user it was generated and where it is stored; do not repeat it into notes, files, or later messages. Prefer this over passing `--*-pwd` on the command line.

Interactive shells / data-plane CLIs:

```bash
opsvault mysql cli        # mysql client inside the container
opsvault mysql exec ...   # run a one-off mysql command
opsvault redis cli        # redis-cli inside the container
opsvault rocketmq sh      # mqadmin shell
opsvault rocketmq version
opsvault rocketmq dlq stat
```

> These bypass the shell safety gate and hit live data directly. Read queries (`SELECT`, `SHOW`, `INFO`, `GET`, `SCAN`) are **L0**. Writes (`INSERT/UPDATE/ALTER/GRANT`, `SET/DEL/EXPIRE`, `CONFIG SET`) are **L2**. `DROP`, `TRUNCATE`, `DELETE`/`UPDATE` without `WHERE`, `FLUSHALL`, `FLUSHDB`, `mqadmin deleteTopic` are **L3** — take `opsvault bak create <svc>` (or a logical dump) first.

## Nginx (binary only)

Fixed paths (from config): program `/usr/local/nginx`, webroot `/data/wwwroot`, SSL `/data/ssl`, logs `/data/wwwlogs`.

```bash
opsvault nginx install            # source-compile nginx+pcre+openssl, register systemd
opsvault nginx start|stop|restart|reload|status|log
opsvault nginx log rotate         # force logrotate run
opsvault nginx module             # manage compiled-in modules
opsvault nginx upgrade
opsvault nginx uninstall [--purge]

opsvault nginx vhost add --domain example.com --root /data/wwwroot/example
opsvault nginx vhost add --domain api.example.com --proxy 8080
opsvault nginx vhost del --domain example.com [--delete-root]
opsvault nginx vhost list

opsvault nginx ssl apply  --domain example.com
opsvault nginx ssl renew  --domain example.com     # or renew all
opsvault nginx ssl delete --domain example.com
opsvault nginx ssl cron enable|disable|status      # auto-renew cron
```

## Kubernetes, Backup & Migration details

### Kubernetes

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

### Config backup & restore

```bash
opsvault bak create [service]           # snapshot one service (or all if omitted)
opsvault bak list                       # show existing snapshots
opsvault bak restore <backup_name> [service]
opsvault bak delete <backup_name>
```

`bak restore` overwrites the current config — run `opsvault bak create <service>` first so the restore itself can be rolled back. `bak delete` removes a rollback point; never delete the most recent backup of a service.

### Host/engine migration

```bash
opsvault migrate host           # move service data+configs to another host group (L3)
opsvault migrate engine         # convert running service between binary and docker modes (L3)
opsvault migrate status         # show in-flight migration tasks (L0)
```

`migrate engine` is the supported path for switching a service from binary to docker (or vice versa) without data loss — do NOT manually uninstall+reinstall to change modes.

### Top-level helpers

- `opsvault doctor` — host environment health check
- `opsvault init` — first-run config wizard (`--config-only --force` backs up existing configs before overwriting)
- `opsvault reconfig` — safely reconcile `default.yaml` with the latest embedded template (auto-backups first, preserves existing passwords/settings; supports `--dry-run` and `--force`)
- `opsvault upgrade` — self-upgrade the opsvault binary and auto-run `reconfig` (`--force` only forces binary reinstall)
- `opsvault version` — print version + platform info
- `opsvault completion [bash|zsh|fish|powershell]` — generate shell completion

## Workflow recipes

Deploy MySQL on a fresh host:

```bash
opsvault doctor
opsvault mysql install        # auto-creates opsvault-net bridge, maps 3306
opsvault mysql status
```

Stand up an HTTPS site behind Nginx:

```bash
opsvault nginx install                                    # one-time, source compile
opsvault nginx vhost add --domain app.example.com --proxy 8080
opsvault nginx ssl apply --domain app.example.com         # Let's Encrypt + force HTTPS
opsvault nginx ssl cron enable
```

Rolling upgrade a Docker middleware (L2 — confirm first; on prod, do one host before the rest):

```bash
opsvault <svc> status                 # record current tag + ports (rollback target)
opsvault bak create <svc>             # rollback point for config
opsvault <svc> upgrade --tag <new>    # stops old container, pulls new image, reuses data dir
opsvault <svc> log                    # verify clean startup; if broken → upgrade --tag <old> and report
```

Batch fleet health check (L0, read-only — fine on prod / `--group all`):

```bash
opsvault cluster ping   --group all -e prod
opsvault cluster doctor --group all -e prod
```

## Troubleshooting

- **Config not found** → `opsvault init` or pass `--config`.
- **Docker daemon unreachable** → `opsvault doctor` reports it; on CentOS the tool can auto-install docker-ce, or the user runs `systemctl start docker`; on Windows, ensure **Docker Desktop** is running.
- **Port already in use** → `opsvault doctor` lists occupied ports; stop the conflicting service via opsvault rather than `kill -9`.
- **Permission denied** → L0 commands may be re-run with `sudo` on Linux/macOS; anything else needs confirmation first.
- **Safety gate refused / classified higher than expected** → that is the gate working. Report the classification and reason to the user; do not rephrase the command, switch to raw ssh, or add `--allow-destructive` to get past it.
- **Ansible command failed (`ping command failed`, etc.)** → re-run once with `--debug` to see the underlying `ansible` stderr. On Windows, never run `opsvault ansible` in native PowerShell (use `opsvault cluster` or WSL2).
- **See what it's doing** → append `--debug`; audit log lives at `<log.storage_path>/opsvault.log` (default `/data/opsvault/logs/opsvault.log`).
