# Ansible Cluster Ops (Legacy / Playbook Mode)

Only use `opsvault ansible` when the user explicitly requests Ansible Playbooks. Otherwise default to `opsvault cluster`.

## Prerequisites (check BEFORE running or retrying)

1. **Local `ansible` binary required.** `opsvault ansible` shells out to `ansible` / `ansible-playbook` and reads `configs/ansible.yaml` (template: `configs/ansible.example.yaml` in the opsvault repo). If `ansible` is not installed on the control host, `opsvault ansible` cannot work:
   - Installing Ansible is L2 (sudo + package install) — give the user the command; only run it after confirmation.
   - **CentOS / RHEL / Rocky**: `sudo yum install -y epel-release && sudo yum install -y ansible` (or `dnf install -y ansible`)
   - **Ubuntu / Debian / WSL2**: `sudo apt update && sudo apt install -y ansible`
   - **macOS**: `brew install ansible`
2. **Windows native PowerShell is NOT supported for `opsvault ansible`** (Ansible control node does not run natively on Windows).
   - When the current shell is Windows PowerShell/CMD, do **NOT** run `opsvault ansible ...` directly in PowerShell.
   - Instead, check WSL2 in one command: `wsl bash -lc "command -v opsvault ansible"`.
     - If both exist in WSL2, run via `wsl bash -lc "opsvault ansible ..."`.
     - If WSL2 or either binary is missing, **stop immediately** and route to `opsvault cluster` or tell the user to install WSL2 + `ansible` + `opsvault` inside WSL2.

## Fast query flow & commands

1. If the exact group name is uncertain (e.g. `web_server` vs `web_servers`), run `opsvault ansible list` once to confirm inventory groups.
2. Run the target command (`ping` / `doctor` / `exec`). All commands take `[-e test|prod]` to pick the environment.
3. If it fails with a generic error (like `Error: ping command failed`), run **once** with `--debug` to expose the real `ansible` / SSH / inventory error, then report the root cause directly.

```bash
opsvault ansible ping      --group db_servers [-e test]
opsvault ansible exec      --group db_servers --cmd "uptime"
opsvault ansible exec      --group db_servers -f ./scripts/check.sh
opsvault ansible doctor    --group db_servers
opsvault ansible list
opsvault ansible deploy    --service mysql --group db_servers
opsvault ansible uninstall --service mysql --group db_servers [--purge]
opsvault ansible push      --group db_servers --bin ./bin/opsvault-linux-amd64 --config-path ./configs/default.yaml
```

`ansible deploy` auto-generates a 20-char strong password when credentials aren't set — tell the user it was generated and where it is persisted rather than echoing secrets repeatedly.

For `ansible exec` safety rules, banned patterns, and canary flow, also read [remote-exec-safety.md](remote-exec-safety.md).
