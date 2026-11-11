# sec-audit

Bash scripts to provision and secure Ubuntu 24.04 LTS servers on Proxmox.

## Structure

Standalone bash scripts — no build system, no dependencies beyond curl + python3 on your Mac
and standard Ubuntu packages on the server.

```
create-vm.sh                # Create a VM on Proxmox with cloud-init
create-vm.conf.example      # VM creation config template
destroy-vm.sh               # Destroy a VM on Proxmox
server-init.sh              # Provisioning (Docker, Tailscale, gh, cloudflared, etc.)
server-init.conf.example    # Provisioning config template
sec-audit.sh                # Security hardening + audit
sec-audit.conf.example      # Security config template
```

## Workflow

1. `./create-vm.sh --name my-server --cpu 4 --memory 8192 --disk 100` — create + provision VM
   (downloads cloud image, creates VM, waits for SSH, runs server-init + sec-audit)
2. Or manually on an existing server:
   - `sudo ./server-init.sh` — install standard tooling
   - `sudo ./sec-audit.sh --harden` — apply security baselines

## Key Patterns

### create-vm.sh / destroy-vm.sh
- Target: Proxmox VE (API-based, no SSH to hypervisor needed)
- Auth: username + password → API ticket via `/access/ticket`
- API helpers: `pve_auth`, `pve_get`, `pve_post`, `pve_put`, `pve_delete`, `pve_wait_task`
- JSON parsing via python3 (available on macOS, no extra deps)
- Cloud image downloaded to Proxmox storage via `download-url` API
- VM disk imported via `import-from` parameter on creation
- Cloud-init configured via Proxmox's built-in cloud-init (no seed ISO)
- `$DRY_RUN` flag for preview mode
- Config sourced from `create-vm.conf` (shared between create and destroy)
- destroy-vm.sh supports both `--name` and `--id` for targeting VMs

### server-init.sh
- Each component is an `install_*` function
- Idempotent: checks if already installed before acting
- `$DRY_RUN` flag for preview mode
- Helpers: `ok`, `already`, `dry`, `err` for consistent output
- Uses official repos for Docker, GitHub CLI, Cloudflare

### sec-audit.sh
- Each security area is a `check_*` function that works in both audit and harden mode
- Mode determined by `$MODE` variable (`audit` or `harden`), with `$DRY_RUN` flag
- Helpers: `pass`, `fail`, `warn`, `changed`, `dry`, `skip` for consistent output
- SSH hardening writes the full managed set to `/etc/ssh/sshd_config.d/00-sec-audit.conf` (drop-in, not inline edits).
  `00-` because sshd keeps the FIRST value per keyword; read effective values with `sshd -T`
  (`ssh_effective_value`), never by grepping files
- Kernel hardening writes the full managed set to `/etc/sysctl.d/99-sec-audit.conf` (sysctl.d is last-wins,
  unlike sshd) and syncs matching keys in `/etc/ufw/sysctl.conf`, which UFW reapplies at boot
- Managed files are always rewritten with every setting, never only the failing ones (a partial
  rewrite drops settings that passed only because the file already set them)
- Config is sourced as bash — variables override defaults
- Tailscale/Docker awareness: adjusts `ip_forward` and `rp_filter` accordingly

### Shared
- Both configs are optional bash files sourced at startup
- `set -euo pipefail` — avoid `dpkg -l | grep` pipes (use `dpkg-query` or `command -v` instead)
- Counter variables use `$((x + 1))` not `((x++))` to avoid set -e exits

## Adding New Components

### server-init.sh
1. Write an `install_*` function with idempotent check
2. Add a config toggle (e.g., `INSTALL_THING=true`)
3. Add entry to `server-init.conf.example`
4. Call from `main`

### sec-audit.sh
1. Write a `check_*` function supporting audit + harden + dry-run
2. Add config variable with default
3. Add entry to `sec-audit.conf.example`
4. Call from `main`

## Testing

Run on a VM — never on a production machine without `--dry-run` first:
```bash
sudo ./server-init.sh --dry-run
sudo ./sec-audit.sh --harden --dry-run
sudo ./sec-audit.sh --audit
```
