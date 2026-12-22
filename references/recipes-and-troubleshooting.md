# Workflow Recipes & Troubleshooting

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
