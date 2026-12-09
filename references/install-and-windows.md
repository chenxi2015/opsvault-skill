# First-time Install, Preflight & Windows Support

## First-time install

If `opsvault` is not on the target host (`command -v opsvault` on Linux/macOS, or Windows fallback check fails), install it before doing anything else.

> **Installing is L2.** It pipes a remote script into a shell (the same `curl | bash` pattern the safety gate blocks remotely). Show the user the command and get confirmation first. Prefer the official GitHub URL and a pinned `--version`; `ghfast.top` is a third-party proxy — only use it when the user is on a CN network and agrees. If the user wants extra assurance, download the script first, let them review it, then run it.

### Linux / macOS (bash)

```bash
# Global
curl -fsSL https://raw.githubusercontent.com/chenxi2015/opsvault/main/scripts/install.sh | bash

# China mirror (only with user consent on CN networks)
curl -fsSL https://ghfast.top/https://raw.githubusercontent.com/chenxi2015/opsvault/main/scripts/install.sh | bash

# Pin a version or override install dir
curl -fsSL https://raw.githubusercontent.com/chenxi2015/opsvault/main/scripts/install.sh \
  | bash -s -- --version v0.1.0 --install-dir /data/opsvault
```

### Windows 10/11 (PowerShell, `windows/amd64`)

```powershell
# Global (latest release)
irm https://raw.githubusercontent.com/chenxi2015/opsvault/main/scripts/install.ps1 | iex

# China mirror (only with user consent on CN networks)
irm https://ghfast.top/https://raw.githubusercontent.com/chenxi2015/opsvault/main/scripts/install.ps1 | iex

# Pin a version or override install dir
$env:OPSVAULT_VERSION="v0.1.0"; $env:OPSVAULT_INSTALL_DIR="D:\opsvault"; irm https://raw.githubusercontent.com/chenxi2015/opsvault/main/scripts/install.ps1 | iex
```

### Install layout

- **Linux (root)** → `/data/opsvault` (binary at `/data/opsvault/bin/opsvault`, config at `/data/opsvault/configs/default.yaml`, symlinked to `/usr/local/bin/opsvault`)
- **macOS / non-root** → `~/.opsvault` (config at `~/.opsvault/configs/default.yaml`)
- **Windows (amd64)** → `%USERPROFILE%\.opsvault` (binary at `%USERPROFILE%\.opsvault\bin\opsvault.exe`, config at `%USERPROFILE%\.opsvault\configs\default.yaml`, automatically added to User `PATH` and initialized with default YAML configs)

After install, verify with `opsvault version`, then proceed to Preflight. For upgrades on a host that already has opsvault, prefer `opsvault upgrade` over re-running the install script (`opsvault upgrade` automatically runs `reconfig` afterward to back up `default.yaml` and merge new schema fields without overwriting existing passwords/settings; `--force` only forces binary reinstall).

## Windows support & boundaries

- **Supported natively**: CLI/TUI, config management (`init`, `reconfig`, `bak`, `upgrade`, `doctor`, `completion powershell`), Docker-mode middleware (`mysql`, `redis`, `rabbitmq`, `kafka`, `postgres`, `minio`, etc.) backed by **Docker Desktop**, and **native SSH/SFTP cluster ops (`opsvault cluster ...`)** powered by `k0sproject/rig` (zero Python/Ansible dependency). Default storage root falls back to `.\opsvault_data` unless `docker.data_root` is set in `default.yaml`.
- **Linux-only / WSL2**: `nginx` (source-compiled + systemd), `k8s`, and Linux-specific checks (`ulimit`, `sysctl`) target Linux servers. **Ansible (`opsvault ansible ...`) does not run natively on Windows** — prefer `opsvault cluster` on Windows, or run `opsvault ansible` inside **WSL2**.
- **PowerShell quoting & encoding tips**:
  - Set `chcp 65001 | Out-Null; [Console]::OutputEncoding = [System.Text.Encoding]::UTF8` when parsing Chinese output.
  - For `--cmd` containing Go templates (`{{...}}`), semicolons, or nested quotes, assign the remote command using a single-quoted PowerShell Here-String (`$cmd = @' ... '@`) or pass a local script via `cluster exec -f <script.sh>` so PowerShell does not strip or truncate arguments.
  - `opsvault cluster` writes headers/diagnostics to `stderr`; PowerShell may surface `NativeCommandError` even when the remote command succeeded — check the actual stdout/host status lines before treating it as a failure.

## Preflight (fresh host or broken env only)

Skip this section for routine commands when `opsvault` is already installed and working. Run it only on a fresh host or when diagnosing local Docker/systemd/port/config failures:

```bash
opsvault --version
opsvault doctor
```

`opsvault doctor` checks docker, systemd, ports, and config health.

Config search order (first match wins): `--config <path>` → `./configs/default.yaml` → exe-adjacent `configs/` → `~/.opsvault/configs/default.yaml` → `/data/opsvault/configs/default.yaml` → `/etc/opsvault/default.yaml`. To see which file is active, run any command with `--debug` and read the viper load log. First run on a fresh host: `opsvault init` (interactive wizard) or write a yaml and pass `--config`.
