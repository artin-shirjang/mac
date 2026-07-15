# CLORE.AI Hosting Installer

```
   ██████╗██╗      ██████╗ ██████╗ ███████╗
  ██╔════╝██║     ██╔═══██╗██╔══██╗██╔════╝
  ██║     ██║     ██║   ██║██████╔╝█████╗
  ██║     ██║     ██║   ██║██╔══██╗██╔══╝
  ╚██████╗███████╗╚██████╔╝██║  ██║███████╗
   ╚═════╝╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝
```

One-shot installer that turns a vanilla Ubuntu + NVIDIA box into a node on the
**CLORE.AI** decentralized GPU marketplace. Run it once, register the host with
a token from your dashboard, and the machine starts taking paying rentals.

## Install

As root (`sudo -i`):

```bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/main/install.sh)
```

Or, if you already have a 48-character init token from your dashboard, install
and register in one shot:

```bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/main/install.sh) --init-token <token>
```

Both commands track the **`stable`** update channel. To run the beta channel
instead, install from the `dev` branch and pass `--channel beta` (see
[Update channels](#update-channels)):

```bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/dev/install.sh) --channel beta
```

See [Ways to run the installer](#ways-to-run-the-installer) for re-runs, the
driver-install reboot loop, and the deferred-registration flow.

## Why you need this

CLORE.AI is a decentralized GPU computing marketplace. Customers rent your
hardware for AI training, inference, rendering, and other compute-intensive
workloads, and you get paid per-minute.

To take rentals, a host needs a very specific stack:

- An up-to-date NVIDIA driver and the NVIDIA container runtime
- Docker, configured to use the NVIDIA runtime by default
- A dedicated Docker bridge network for tenant containers
- A pinned Python toolchain and the **clore-hosting** agent
- A persistent systemd service that keeps the agent talking to CLORE.AI
- Sleep, suspend, and hibernate disabled so the host actually stays online

This installer does all of that idempotently in a single command, then prints
the exact follow-up command you need to register the host. Re-running upgrades
everything in place — hosting agent, Docker, NVIDIA toolkit, pinned Python env
— without touching your registration or rental state.

## Requirements

| Component   | Minimum                | Recommended            |
|-------------|------------------------|------------------------|
| OS          | Ubuntu Server 22.04 / HiveOS (22.04-based) | Ubuntu Server 24.04+ |
| GPU         | NVIDIA                 | NVIDIA, CUDA 13.0+     |
| RAM         | 4 GB                   | 16 GB+                 |
| Disk        | 64 GB                  | 128 GB+ NVMe           |
| Architecture| x86_64                 | x86_64                 |
| Access      | root (`sudo -i`)       | root                   |

Higher CPU, RAM, and disk specs let you command a higher rental price on the
marketplace — you're not required to upgrade, but the spec column is the price
column.

The preflight also verifies outbound HTTPS to the endpoints the install pulls
from — Docker apt repo, NVIDIA apt repo, GitHub (uv), GitLab (hosting agent),
Docker Hub, and the clore.ai API — and aborts with per-host diagnostics if any
are unreachable (these hosts are commonly blocked or throttled in CN and some
RU networks).

We also recommend:

- Installing `openssh-server` so you can manage the box remotely.
- Enabling **Power on after AC power loss** in BIOS so the host recovers
  automatically from outages.

## What gets installed and changed

Everything under `/opt/clore-hosting/` is created and owned by this installer.
Everything else is global and shared with the rest of the system.

| Change                                            | Location                                                                                       |
|---------------------------------------------------|------------------------------------------------------------------------------------------------|
| Checks the NVIDIA driver — never installs/upgrades it. Succeeds when `nvidia-smi` is present and reports at least one GPU; warns (non-fatal) if `ubuntu-drivers` recommends a newer major version. Aborts if `nvidia-smi` is missing or sees no GPUs — detecting the open-vs-proprietary kernel-module mismatch and printing the exact reinstall command when that's the cause. Prints MOK-enrollment steps when Secure Boot is on and the local MOK isn't enrolled. | — |
| Switches the system-wide iptables backend to legacy — only when the kernel's nftables backend can't create the NAT table Docker needs (common on HiveOS) | `update-alternatives --set iptables /usr/sbin/iptables-legacy` |
| Adds Docker apt repo + keyring                    | `/etc/apt/sources.list.d/docker.list`, `/etc/apt/keyrings/docker.gpg`                          |
| Installs Docker CE + containerd                   | `apt install docker-ce docker-ce-cli containerd.io`                                            |
| Adds NVIDIA container-toolkit apt repo + keyring  | `/etc/apt/sources.list.d/nvidia-container-toolkit.list`, `/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg` |
| Installs `nvidia-container-toolkit`               | apt                                                                                            |
| Registers `nvidia` runtime with Docker            | `/etc/docker/daemon.json`                                                                      |
| Creates Docker bridge `clore-br0` (172.18.0.0/16) | Docker daemon                                                                                  |
| Pre-pulls baseline images                         | `cloreai/jupyter:ubuntu24.04-v2`, `cloreai/openvpn-proxy:0.1`                                  |
| Installs uv (SHA-256 pinned)                      | `/opt/clore-hosting/.uv/`                                                                      |
| Installs Python 3.13 + creates venv via uv        | `/opt/clore-hosting/.uv-python/`, `/opt/clore-hosting/.venv/`                                  |
| Clones the hosting agent                          | `/opt/clore-hosting/hosting/`                                                                  |
| Installs the agent's deps from `uv.lock`          | inside the venv via `uv sync --frozen --no-dev`                                                |
| Writes launcher scripts                           | `/opt/clore-hosting/clore.sh`, `/opt/clore-hosting/service.sh`                                 |
| Writes the systemd unit                           | `/etc/systemd/system/clore-hosting.service`                                                    |
| Masks sleep / suspend / hibernate targets         | `sleep.target`, `suspend.target`, `hibernate.target`, `hybrid-sleep.target`                    |
| Writes the auto-update check script                | `/opt/clore-hosting/check-update.sh`                                                           |
| Writes + enables the auto-update service and timer (3 min after boot, then every 30 min) | `/etc/systemd/system/clore-update.service`, `/etc/systemd/system/clore-update.timer` |
| Records the update channel                         | `/opt/clore-hosting/.channel` (`stable` or `beta`)                                             |
| Records the installed versions                     | `/opt/clore-hosting/.agent-version`, `/opt/clore-hosting/.installer-version` (written after every successful install/update) |
| Writes the auto-update log                         | `/var/log/clore-update.log`                                                                    |
| Writes the install log (mode 0600, rotated)       | `/var/log/clore-install.log` (previous run rotated to `clore-install.log.prev`)                |

On re-runs the installer also:

- Re-checks the NVIDIA driver. The installer never touches the driver itself
  — if `nvidia-smi` is missing or reports no GPUs the installer aborts with
  hints. If a newer driver major version is available it prints a soft
  "consider updating" warning and proceeds.
- Upgrades Docker, the NVIDIA container toolkit, and base apt packages.
- Re-pulls the baseline container images (a pull that stalls with no progress
  for 5 minutes is abandoned; an already-present local copy is kept).
- Refreshes the hosting agent (`git fetch` + `git reset --hard` to the agent
  tag published in the channel manifest).
- Reinstalls uv and the Python venv at `/opt/clore-hosting/.venv` if their
  pinned versions changed.
- Restarts `clore-hosting.service` if a registration is already on disk.

## Update channels

`--channel` selects which release channel the host tracks, and is written to
`/opt/clore-hosting/.channel`:

- **`stable`** (default) — the stable channel. A plain install uses this.
- **`beta`** — the beta channel, a few releases ahead of `stable`.

The legacy channel names `main` and `dev` are still accepted (both as
`--channel` values and in an existing `.channel` file) and are normalized to
`stable` and `beta`.

Each channel is described by a manifest — a small JSON document served by the
CLORE.AI platform at `https://api.clore.ai/channels/<channel>` — pinning the
agent and installer release tags **and their commit SHAs**. Tags are single
monotonic integers per release (`v<int>`: agent `v21`, `v22`, …; installer
`v1`, `v2`, …), with each channel simply pointing at one of them (`beta` is
usually ahead of `stable`):

```json
{"agent": "v22", "agent_commit": "<40-hex>", "installer": "v2", "installer_commit": "<40-hex>"}
```

Two integrity guards protect what runs as root on the host:

- **Anti-rollback** — a component is applied only when the manifest tag is
  *strictly newer* than the installed one; a manifest naming an older tag is
  refused, so the fleet can't be downgraded to a known-vulnerable release.
  One deliberate exception: an explicit channel switch (`--channel` naming a
  different channel than the recorded one) warns and applies the target
  channel's pinned release even when it is older — that's what makes a
  beta → stable switch possible.
- **Commit pinning** — after fetching a tag the installer verifies the
  checked-out commit equals the manifest's pin and refuses (scrubbing the
  checkout) if a tag was moved to different code.

Cutting a release is a platform-side act: the channel's manifest is updated to
point at the new tags **and their commit SHAs** (`git rev-parse <tag>^{commit}`),
and the fleet converges on the next update ticks. The installer is downloaded
from this repo at the pinned installer commit, and the agent from its repo at
the pinned agent tag+commit.

Release checklist: when tagging a new installer release, bump the
`INSTALLER_VERSION` constant in `install.sh` to the tag being cut (e.g. `v3`
when cutting the release after `v2`). The auto-updater stamps
`.installer-version` with the manifest tag it just applied (authoritative), so
the constant is informational — but a stale constant misreports the version on
manual installs.

A systemd timer (`clore-update.timer` — first check 3 minutes after boot, then
every 30 minutes with up to 15 minutes of random jitter) runs
`check-update.sh`, which compares the channel manifest against the version
stamps in `/opt/clore-hosting/.agent-version` and
`/opt/clore-hosting/.installer-version`:

- **Installer tag newer** — downloads `install.sh` at the manifest's
  installer commit and re-runs the full installer (`--updater` mode), which
  stamps both versions on success.
- **Agent tag newer** — updates only the agent checkout to the manifest's
  agent tag, verifies it matches the pinned commit, re-syncs its Python
  dependencies, restarts the service, and stamps the agent version.
- **Same or older tag** — nothing to do. An older tag is refused, not applied
  (anti-rollback).

Updates never interrupt a paying rental: any check that finds a rental
container running defers the update — including the final service restart —
to a later tick.

### Pausing updates (kill-switch)

Two ways to stop auto-updates:

- **This host** — create the flag file; the updater then does nothing until you
  remove it. It does **not** block a manual `install.sh` re-run, so you can still
  fix or recover the box:
  ```bash
  touch /opt/clore-hosting/.updates-disabled   # pause auto-updates here
  rm    /opt/clore-hosting/.updates-disabled   # resume
  ```
- **A whole channel** — the platform can set `"paused": true` on the channel
  manifest, freezing auto-updates for every host on that channel until it's
  cleared (used to halt a bad rollout).

Because of anti-rollback, "rolling back" is **not** pointing the manifest at an
older tag (hosts refuse that) — the platform cuts a new, higher-numbered release
carrying the corrected code, optionally freezing the channel first.

The channel resolves as `--channel` flag > existing `.channel` file > `stable`,
so re-running the installer without the flag never changes an existing channel —
a beta box stays on beta. To put a box on the beta channel, install from the
`dev` one-liner and pass the flag:

```bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/dev/install.sh) --channel beta
```

## Ways to run the installer

The installer is self-contained — you don't have to clone anything. Always
switch to root first:

```bash
sudo -i
```

### Options

Also available via `install.sh --help`:

| Option | Description |
|--------|-------------|
| `--init-token <token>` | Register the host using the given 48-char token (from the [dashboard](https://clore.ai/my-servers)). Omit to register later via `clore.sh --init-token`. |
| `--channel <stable\|beta>` | Auto-update channel to track (default: `stable`). Legacy values `main`/`dev` are accepted as aliases. See [Update channels](#update-channels). |
| `--updater` | Internal — passed by the auto-updater. If a rental container is active at restart time, the service restart and version stamps are skipped and the installer exits with code `42` (see [Exit codes](#exit-codes-for-automation-wrappers)). |
| `-h, --help` | Show usage and exit. |

Logs are written to `/var/log/clore-install.log` on every run.

### Install and register in one shot

If you already have a 48-character init token from the CLORE.AI dashboard:

```bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/main/install.sh) --init-token <token>
```

The host registers and the service starts automatically. The machine will
show up as **Running** in your dashboard.

### Install first, register later

```bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/main/install.sh)
```

When the installer finishes you'll see `INSTALLATION COMPLETE` followed by:

```
/opt/clore-hosting/clore.sh --init-token <token>
```

Generate the token in the dashboard, run that command, and the service starts.

### Re-running (upgrade in place)

Just run the same command again. The installer is idempotent — it detects
existing state and upgrades only what's drifted. Pass `--init-token` only if
you want to replace the existing registration with a new one.

### NVIDIA driver missing or broken

The installer never installs or upgrades the NVIDIA driver itself. It
trusts `nvidia-smi`: if `nvidia-smi` reports at least one GPU, the driver
is considered fine and installation continues.

If `nvidia-smi` is missing, install a driver yourself and re-run, e.g.:

```bash
ubuntu-drivers install --gpgpu
# or pick one explicitly from `ubuntu-drivers devices`
apt install -y nvidia-driver-595-open
reboot
```

If `nvidia-smi` is present but reports zero GPUs, the driver loaded but no
cards came up — check `dmesg | grep -iE 'nvrm|nvidia'`, Secure Boot MOK
enrollment (`mokutil --list-enrolled`), and PCIe/PSU/riser seating. When the
cause is an open-vs-proprietary kernel-module mismatch (some GPUs require one
flavor and refuse the other), the installer detects it from `dmesg` and
prints the exact purge-and-reinstall command for the right flavor.

If `ubuntu-drivers` recommends a newer major version than what's installed,
the installer prints a non-fatal "consider updating" warning and continues.

If Secure Boot is enabled and the local MOK isn't enrolled, the installer
also prints the blue-screen MOK enrollment walkthrough — useful when the
next `apt install nvidia-driver-*` will pull a DKMS-signed module.

### Exit codes (for automation wrappers)

When running this installer non-interactively (Ansible, cloud-init, CI,
fleet-management scripts), treat the exit codes as follows:

| Code | Meaning                                                                                   |
|------|-------------------------------------------------------------------------------------------|
| `0`  | Success — installer completed (and registered the host if a token was supplied).          |
| `1`  | Failure — see `/var/log/clore-install.log` for the failing step.                          |
| `42` | Restart deferred — only from `--updater` runs: a rental container was active at restart time, so the service restart and version stamps were skipped; the auto-updater retries next tick. |

The previous run's log is preserved at `/var/log/clore-install.log.prev` so a
post-reboot re-run can still see what the pre-reboot run did.

## Turning the host off temporarily

Use this when you want to take the box offline for maintenance, move it, or
upgrade hardware — without uninstalling anything.

First, set the host's availability to **Not available** in the dashboard and
wait until no rental is active. Then:

```bash
# Stop the service for this session
systemctl stop clore-hosting.service

# Keep it stopped across reboots
systemctl disable clore-hosting.service
```

Re-enable later with:

```bash
systemctl enable --now clore-hosting.service
```

> Do **not** power off a machine that is currently rented. Set availability to
> "Not available" first and wait until no rental is active — otherwise you
> cancel a paying customer's session mid-job.

## Uninstalling

To remove everything this installer added:

```bash
# 1. Stop and remove the systemd service
systemctl disable --now clore-hosting.service
rm /etc/systemd/system/clore-hosting.service
systemctl daemon-reload

# 2. Remove the auto-updater timer and service
systemctl disable --now clore-update.timer
rm -f /etc/systemd/system/clore-update.timer /etc/systemd/system/clore-update.service
systemctl daemon-reload

# 3. Remove the install directory (hosting agent, uv, venv, auth, scripts,
#    check-update.sh, .channel, .agent-version, .installer-version)
rm -rf /opt/clore-hosting

# 4. Remove the Docker network and the pre-pulled images
docker network rm clore-br0
docker rmi cloreai/jupyter:ubuntu24.04-v2 cloreai/openvpn-proxy:0.1

# 5. Re-enable sleep targets (only if you actually want them back)
systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target

# 6. Drop the install + update logs (current + rotated previous run)
rm -f /var/log/clore-install.log /var/log/clore-install.log.prev /var/log/clore-update.log /var/log/clore-update.log.prev
```

If you also want to remove Docker, the NVIDIA container toolkit, or the
NVIDIA driver itself, do it with `apt purge` — those are global system
packages and the installer treats them as shared with the rest of the host.

## Uptime is the product

Customers care about uptime above everything else. Avoidable downtime cancels
rentals, hurts your reputation on the marketplace, and is the single fastest
way to lose recurring revenue. Use the dashboard's availability toggle for
planned maintenance, and let the host run continuously the rest of the time.

## Links

- Marketplace: [https://clore.ai](https://clore.ai)
- Documentation: [https://docs.clore.ai](https://docs.clore.ai)
- Hosting agent source: [https://gitlab.com/cloreai-public/hosting-agent](https://gitlab.com/cloreai-public/hosting-agent)
