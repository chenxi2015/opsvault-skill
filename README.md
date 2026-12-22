# opsvault-skill

[Agent Skill](https://agentskills.io) that teaches AI coding agents (Codex, Claude Code, Cursor, etc.) how to drive the [OpsVault](https://github.com/chenxi2015/opsvault) CLI across **Linux, macOS, and Windows** (Docker Desktop middleware + zero-dependency native SSH/SFTP cluster orchestration) to install, manage, and operate middleware and web services.

## What's inside

```
opsvault-skill/
├── SKILL.md                               # Core instructions (safety boundary, fast-path, cheatsheet)
├── references/
│   ├── install-and-windows.md             # First-time install, Windows/PowerShell tips, preflight
│   ├── remote-exec-safety.md              # Shared cluster/ansible exec flags, banned patterns, examples, refusal template
│   ├── ansible.md                         # Legacy Ansible mode (prerequisites, WSL2 routing, commands)
│   ├── middleware-and-nginx.md            # Middleware install flags, data-plane CLIs, Nginx vhost & SSL
│   ├── k8s-bak-migrate.md                 # Kubernetes, config backup/restore, host/engine migration, helpers
│   └── recipes-and-troubleshooting.md     # End-to-end workflow recipes and troubleshooting
└── agents/
    └── openai.yaml                        # UI metadata for Codex
```

`SKILL.md` covers:

- Safety boundary: L0–L3 risk tiers, single-use 二次确认 protocol, canary + backup + rollback flow, anti-gate-evasion / no side channels, untrusted-output (prompt injection) and secret-handling rules
- Golden rules (CLI over TUI, controlled sudo, Nginx binary-only, `--debug` fail-fast)
- Fast-path execution rules to avoid long probing chains and minimize Windows PowerShell round-trips
- First-time install & upgrade (`install.sh` / `install.ps1` / `opsvault upgrade`), plus Windows native vs WSL2 boundaries
- Per-service lifecycle cheatsheet (MySQL / Redis / Nginx / RocketMQ / RabbitMQ / Kafka / Postgres / MinIO / Nacos / ELK / GitLab / Jenkins / Prometheus / Grafana / Node Exporter / Qdrant / Milvus / Ollama)
- Nginx vhost + SSL workflows
- Zero-dependency native SSH/SFTP cluster ops (`opsvault cluster`: `list` / `ping` / `exec` / `doctor` / `status` / `push` / `pull` / `deploy` / `uninstall` / `reload`)
- Legacy Ansible Playbook cluster ops (`opsvault ansible`: Linux/macOS/WSL2)
- Kubernetes subcommands, config backup/restore (`bak`), and host/engine migration (`migrate`)
- Troubleshooting and "when NOT to use" boundaries

## Install the skill into your agent

Pick one of the standard skill roots; the agent scans them at startup.

```bash
# Linux / macOS — Codex (per-user)
git clone https://github.com/chenxi2015/opsvault-skill.git ~/opsvault-skill
ln -s ~/opsvault-skill ~/.codex/skills/opsvault

# Linux / macOS — cross-agent shared root (Antigravity / Claude Code / etc.)
ln -s ~/opsvault-skill ~/.agents/skills/opsvault
```

```powershell
# Windows (PowerShell) — cross-agent shared root (or ~/.codex/skills/opsvault)
git clone https://github.com/chenxi2015/opsvault-skill.git $HOME\opsvault-skill
Copy-Item -Recurse $HOME\opsvault-skill $HOME\.agents\skills\opsvault
# Or symlink (requires Developer Mode or Administrator PowerShell):
# New-Item -ItemType SymbolicLink -Path $HOME\.agents\skills\opsvault -Target $HOME\opsvault-skill
```

Prefer a symlink so the skill tracks repo updates. A plain `cp -r` also works.

## Verify

Restart your agent, then try:

- **"用 opsvault 部署一个 mysql"** — the agent should load this skill and follow the golden rules (CLI over TUI, no `--mode docker` for nginx, confirm before `--purge`).
- **"用 opsvault 查看 web_servers 集群状态"** — the agent should prefer `opsvault cluster ping/doctor` (works natively on Windows/macOS/Linux without Ansible) and avoid unnecessary `--help` / `doctor` preflight loops.

## Authoring conventions

- Frontmatter `name` must equal the installed skill directory name (`opsvault`).
- `description` is the trigger text the agent matches against; keep it keyword-rich and include an explicit "when NOT to use" boundary.
- Keep `SKILL.md` focused and action-oriented; link out to the [OpsVault README](https://github.com/chenxi2015/opsvault) for deep architecture detail instead of duplicating it here.

## License

Same as the upstream OpsVault project.
