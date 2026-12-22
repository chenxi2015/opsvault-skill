# Remote Shell Safety (`cluster exec` & `ansible exec`)

Detailed flags, banned patterns, checklist, examples, and refusal template shared by both `opsvault cluster exec` and `opsvault ansible exec`.

## Useful `exec` flags

```bash
-c, --cmd <shell>      # shell command to execute (mutually exclusive with -f)
-f, --file <path>      # path to local shell script to execute
--dry-run              # print parsed command/script + risk level, do not ssh
--limit <host>         # run on one host first (canary)
--timeout <sec>        # command execution timeout in seconds
--yes, -y              # skip interactive confirm (still blocked for dangerous)
--allow-destructive    # permit dangerous commands (still needs confirm / --yes)
```

## Banned patterns (L3 — refuse unless exact change described AND 二次确认 done)

This list is not exhaustive; use judgment.

- **File destruction**: `rm -rf`, `rm -fr`, `rm -r /`, `find ... -delete`, `shred`, `wipefs`, `mkfs.*`, `dd of=/dev/...`, `truncate -s 0` on data files, `> file` on logs/DB files
- **Privilege/identity**: `useradd`, `userdel`, `passwd`, `chpasswd`, edits to `/etc/sudoers`, `visudo`, `chmod 777`, `chown -R` on `/` or `/etc`
- **Service/disruption**: `shutdown`, `reboot`, `halt`, `poweroff`, `init 0|6`, `systemctl stop docker|sshd|network*`, `kill -9 -1`, `pkill -9 -u`, `docker rm -f` / `docker system prune` / `docker volume rm`
- **Network/fork bombs**: `:(){ :|:& };:`, `while true; do ... done` without a clear exit, `iptables -F`, `nft flush ruleset`, `ufw disable`, `setenforce 0`
- **Persistence/backdoors**: writing to `crontab`, `/etc/rc.local`, `~/.ssh/authorized_keys`, systemd unit drop-ins, unless the user explicitly described that exact change
- **Mass package ops**: `yum remove`, `yum update -y`, `apt remove`, `dnf autoremove` (use `opsvault cluster deploy/uninstall` instead — it's idempotent and audited)
- **Obfuscation that hides intent**: base64-decoded payloads, `${IFS}` tricks, hex/unicode-escaped commands, `eval "$(curl ...)"`. If you can't read the command aloud safely, don't send it.
- **Exfiltration**: sending host data off-box (`curl -d @file`, `nc`, `scp` to unknown hosts), reading keys/passwords

## Mutating routine ops checklist (L2)

- Prefer the dedicated opsvault subcommand if one exists (`opsvault cluster deploy/uninstall/reload`, `opsvault <svc> restart`) — those are idempotent, logged, and roll back cleaner than ad-hoc shell.
- Quote all paths, avoid globbing outside the intended directory, and add a guard like `test -d /data/opsvault/mysql && ...` when touching app data. Never build a delete path from an unchecked variable (`rm -rf "$DIR/"*` with empty `$DIR` = `rm -rf /*`).
- **Capture output locally, not remotely.** Redirect on the local side (`opsvault cluster exec ... > ./cluster_out.log`), never inside `--cmd` (that turns the remote command into `mutating`).

## Safe (L0) examples

```bash
opsvault cluster exec --group db  -c "uptime"
opsvault cluster exec --group db  -c "df -h / && free -m"
opsvault cluster exec --group web -c "systemctl is-active nginx || true"
opsvault cluster exec --group db  -c "docker ps --format 'table {{.Names}}\t{{.Status}}'"
opsvault cluster exec --group db  -c "tail -n 50 /data/opsvault/logs/opsvault.log"
opsvault cluster exec --group db  -c "du -sh /data/opsvault/* | sort -hr | head"   # investigate disk first; propose cleanup separately
opsvault cluster exec --group db  -f ./scripts/read_only_healthcheck.sh          # only if the script is reviewed and read-only
```

## Confirm + canary (L2) examples

```bash
# restarting a service — canary first, then widen after another confirmation
opsvault cluster exec --group web --limit web01 -c "systemctl restart nginx" --timeout 60

# executing a mutating local script (show script content first)
opsvault cluster exec --group web --limit web01 -f ./scripts/rotate_logs.sh

# clearing a specific, known tmp dir (note the guard and bounded depth)
opsvault cluster exec --group app --limit app01 -c "test -d /data/opsvault/app/tmp && find /data/opsvault/app/tmp -mindepth 1 -maxdepth 1 -mtime +7 -delete"
```

## Refusal template

When the user asks for something on the banned list, say no concretely and offer the safer path:

> "我不会用 `cluster exec` 跑 `rm -rf /data/opsvault/mysql` —— 这会绕过 opsvault 的驱动层直接删数据，audit 只能记录命令本身，救不回来。安全路径是先 `opsvault bak create mysql`，再 `opsvault cluster uninstall --service mysql --group db --purge`（先在一台上验证），它会先停容器、再卸载、最后清数据，每一步都可追溯。要不要走这条？"
