# DERP Deployment Guide with IP-based Self-signed Certificate (User Guide · Detailed Reference)

> For configuration, compatible CLI, local import, JSON, H0–H3, certificate prepare/apply/cancel and conditional auto-renewal, see [the maintenance guide](MAINTENANCE_EN.md).

> This is the detailed English user guide (technical reference). For the simplified Chinese quickstart now used as the main README, go to `../README.md`. For the Chinese user guide, see `REFERENCE_CN.md` in this folder.

> **Script File**: `deploy_derper_ip_selfsigned.sh`  
> **Current Version**: 0.3.3 (2026-12-12)\
> **Show version**: `bash scripts/deploy_derper_ip_selfsigned.sh --version`

![Linux](https://img.shields.io/badge/OS-Linux-blue?logo=linux&logoColor=white)
![systemd](https://img.shields.io/badge/Service-systemd-orange?logo=systemd&logoColor=white)
![Public IPv4 Required](https://img.shields.io/badge/Network-Public%20IPv4%20Required-red?logo=cloudflare&logoColor=white)
![Bash](https://img.shields.io/badge/Shell-Bash-green?logo=gnu-bash&logoColor=white)

This solution automatically deploys Tailscale DERP relay service (`derper`) on Linux servers with only a public IP (no domain required), auto-generates "IP-based self-signed certificates", configures `systemd` service, and outputs a `derpMap` configuration snippet that can be directly pasted into Tailscale admin console (using certificate fingerprint `CertName` for better security).

**Features**:
- ✅ Idempotent and reentrant, supports check, repair, and force reinstall modes
- ✅ Auto-detects new/old derper parameters (`-a` vs `-https-port`)
- ✅ Enables `-verify-clients` by default for client verification (security first)
- ✅ Built-in health check and Prometheus metrics export
- ✅ Supports uninstall and cleanup

**Use Cases**: Testing environments, temporary deployments, home small-scale relay. For production, we recommend using trusted CA certificates + port 443.

---

## Prerequisites

### Operating System Requirements (Mandatory)

> ⚠️ **Important Notice**: This script **ONLY supports Linux systems**, NOT compatible with macOS or WSL environments

**✅ Supported Deployment Environments**:
- **Cloud Servers**: Alibaba Cloud, Tencent Cloud, AWS, DigitalOcean, Vultr, etc.
- **VPS/Dedicated Servers**: Any Linux server with public IPv4 access
- **Home Linux Devices**: Raspberry Pi, soft routers, NAS (with port forwarding and public IP)

**❌ Unsupported Environments**:
- **macOS**: Desktop systems typically behind NAT, lack public accessibility, unsuitable for 24/7 online DERP relay nodes
- **WSL (Windows Subsystem for Linux)**: Behind double NAT, incomplete network stack, cannot provide stable public services
- **Devices without public IP**: DERP relay services must be accessible from other devices on the internet

**Local Development Testing**:
If you need to test the `derper` program itself on macOS/WSL (not for production deployment), you can manually run it in foreground:
```bash
derper -c ./derper.json -hostname 127.0.0.1 -certmode manual -certdir ./certs \
  -http-port -1 -a :30399 -stun
```
Note: This mode is only for local functional verification and cannot serve as a relay node for Tailscale network.

---

### Hardware & Network
- A Linux host with **public IPv4** (cloud server or home broadband device accessible from the internet)
- Ports must be accessible: `DERP_PORT/tcp` (default 30399), `STUN_PORT/udp` (default 3478)
- Optional: `41641/udp` (tailscaled's WireGuard/disco port, not derper's). Leaving it closed does not affect relaying; open it only when this host needs direct paths to peers
- Use `--derp-port` to choose another unused TCP port. Keep the cloud security group, host firewall, and derpMap `DERPPort` in sync. Port 443 can work better on restricted networks, but may conflict with an HTTPS service.
- Outbound network access to Go module proxy (for China mainland, configure `GOPROXY` and `GOSUMDB`)

### Permissions & System
Management uses ordinary OpenSSH (`sshd`), optionally over Tailnet addresses. It does not require or enable Tailscale SSH; the script does not change RunSSH or sshd configuration.

See [operator workflow](INSTALL_WORKFLOW_EN.md) and [Agent preparation](AGENT_INSTALL_EN.md) for staged checks and a shared target configuration. Merge node fragments into the existing policy, preserving rules and other Regions.

`netcheck` is region discovery, not relay proof. `debug derp` uses a temporary identity that default `verify-clients` may reject. Follow the [H3 procedure](ACCEPTANCE_EN.md) with an independent authorized client, the specified Region, certificate pin, actual relay round trip and STUN response.

- Requires **root privileges** to run the script (or use `sudo`)
- Recommended to use **systemd** as service manager (script will auto-detect and provide manual run examples if incompatible)

### Security Settings (Important)
- **`-verify-clients` enabled by default**: Script checks if local `tailscaled` is running and logged in before installation
  - ✅ If not ready, script will abort and show login instructions
  - ⚠️ To skip verification, use `--no-verify-clients` (**testing only**)
  - 🔒 **Version alignment (v0.2.8 / v0.2.10)**: `-verify-clients` requires derper and tailscaled to be built from the same git revision. When `--derper-version` is not specified, the script first aligns the *target* to the `tailscale commit` reported by `tailscale version` (true same-source); it falls back to a semver tag with a warning when the commit is unavailable. Matching uses the trailing 12-character pseudo-version revision, or `go list -m` to resolve a commit to its canonical tag, so `--repair` does not rebuild on every run. **If an installed derper binary does not match that target, it is reinstalled** (no extra `--force` required). Override with `--derper-version`. Before replacing the live binary, the candidate module version is compared with the running tailscaled daemon commit by the same rule; a mismatch or an unresolved identity does not switch derper and does not upgrade or downgrade tailscaled.
  - 📝 Detection logic:
    - If `tailscale` CLI detected, checks via `tailscale ip` whether Tailnet IP is assigned
    - If CLI not detected, only checks `tailscaled` running status

### Additional Notes
- Auto-detection of public IP relies on `curl`/`dig` tools
- If system lacks these tools, use `--ip <your-public-ip>` to specify explicitly

---

## Quick Start

1) Login to server and start `tailscaled` (recommended)

```bash
sudo systemctl enable --now tailscaled
sudo tailscale up            # First run will output authorization link, login via browser
# Or use pre-generated key:
# sudo tailscale up --authkey tskey-xxxx
```

2) Pre-check (check only, no system changes)

```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --check
```

Note: Pre-check won't modify system or open ports, only outputs current environment and parameter check results, plus suggested next actions. If it shows tailscaled not logged in, port conflicts, or missing dependencies, handle them first as instructed.

> 💡 **v0.2.2 Improvement**: Even if public IP detection fails, `--check` mode will continue to output complete diagnostic information for easier troubleshooting.

3) Run deployment script (formal installation/repair; example for China mainland, with `-verify-clients` enabled by default)

**Default: Use current user (simple); for production add `--dedicated-user`**
```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <your-public-ip> \
  --derp-port 30399 --stun-port 3478 --auto-ufw \
  --goproxy https://goproxy.cn,direct \
  --gosumdb sum.golang.google.cn \
  --gotoolchain auto
```

**Alternative: Dedicated `derper` user (most secure, recommended for production)**
```bash
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <your-public-ip> \
  --dedicated-user \
  --derp-port 30399 --stun-port 3478 --auto-ufw
```

**Advanced: Specify a different user**
```bash
# Use existing system user (e.g., nobody, www-data)
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <your-public-ip> \
  --user nobody \
  --derp-port 30399
```

After completion, the script will (made idempotent, will skip if already ready; dependencies installed "on-demand", won't access package repositories if all present):
- Install dependencies (`git/curl/openssl/golang/netcat` etc.)
- Install/build `derper` (using `GOTOOLCHAIN=auto` to auto-fetch matching version)
- Generate "IP-based self-signed certificate" as `/opt/derper/certs/<public-ip>.crt` and `.key` (upstream derper manual mode reads these names; `fullchain.pem`/`privkey.pem` compatibility symlinks are also created)
- Write and start `systemd` service `/etc/systemd/system/derper.service`
- Print port opening instructions and run self-check
- Output `derpMap` snippet with `CertName` (certificate fingerprint) - directly paste to Tailscale ACL

### Common Abort Reasons & Solutions (with Login Flow Diagram)

```text
Login Flow (Diagram):
  sudo systemctl enable --now tailscaled    # Or other service manager to start tailscaled
  sudo tailscale up                         # Terminal prints login URL
        │
        ├──> Open URL in browser to authorize
        │
        └──> tailscaled obtains login state (connects to Tailnet)
               │
               └──> Re-run script, pre-check passes (-verify-clients)
```

- tailscaled not running/not logged in (most common)
  - Solution: `sudo systemctl enable --now tailscaled && sudo tailscale up`
  - Non-systemd environments: OpenRC (`rc-service tailscaled start`), SysV (`service tailscaled start`).
- Cannot auto-detect public IP:
  - Solution: Manually specify `--ip <your-public-ip>`; or confirm outbound network is available (curl/dig). Minimal systems may lack `curl/dig`, install them first or explicitly pass `--ip`.
- Port occupied:
  - Solution: `ss -tulpn | grep -E ':30399|:3478'` to check occupying process, or use different ports. Script will pre-check port conflicts before writing service and abort with prompt if found.
- Missing dependencies/network restrictions causing installation failure:
  - Solution: Configure China mainland mirrors for Go: `--goproxy https://goproxy.cn,direct --gosumdb sum.golang.google.cn`.
- systemd not detected:
  - Solution: Script cannot write systemd service; use other service manager or manually run `derper` in foreground.
- Insufficient permissions:
  - Solution: Use `sudo` to run script.

Tip: The "pre-check" step can also use `--dry-run`, equivalent to `--check`.

---

## Pre-check Results Interpretation & Common Solutions

Pre-check outputs several key items, their meanings and solutions (in order of appearance):

- Public IP
  - Empty/incorrect: Use `--ip <your-public-ip>` to specify; if detecting private IP, need to bind public IP to host or do port forwarding (and confirm external accessibility).
- DERP Port / STUN Port
  - Port conflict: Use `ss -tulpn | grep -E ':<DERP_PORT>|:<STUN_PORT>'` to troubleshoot occupation, release process or change `--derp-port/--stun-port`; also open cloud security groups/UFW/iptables.
- tailscale status (installed/running/version/meets threshold)
  - Installed=0: Install tailscale via distro package manager (or official one-liner: `curl -fsSL https://tailscale.com/install.sh | sh`).
  - Running=0: `sudo systemctl enable --now tailscaled`.
  - Meets=false: Upgrade to `REQUIRED_TS_VER` or higher.
  - Not logged in: `sudo tailscale up` to complete login (or use `--authkey`).
- derper components (binary/service file/running)
  - Binary=0: Formal installation auto-builds. A prebuilt artifact can be imported with `--binary FILE --binary-sha256 HEX --derper-version VER`, but the default same-origin gate may still need to resolve mappings online; this is not an unconditional offline promise.
  - When a build is needed, the script resolves the actual target module and prints the requested value, canonical module version, original revision, final full source commit, and resolution state. The original revision may be a tag-object SHA and must not be presented as the peeled source commit; unconfirmed fields remain unknown.
  - The Go build line separates the base Go, target-module Go requirement, and build toolchain supported by actual evidence. The Go verification path shows effective GOPROXY/GOSUMDB. Reaching a proxy homepage does not replace target-module and toolchain verification.
  - An interactive terminal refreshes the animated dots and elapsed time every second. Module resolution has a 60-second limit, and download and compilation have a 900-second limit. Progress goes to stderr. Redirected output, `TERM=dumb` and JSON mode retain only static start and end messages. Build failures include error details.
  - Download and build progress is estimated from elapsed time. The script keeps the last successful local build per estimated parallelism, provided it took 10 to 900 seconds, and uses the sample whose parallelism matches. Otherwise it estimates from CPU and memory. For example, 2 vCPUs and 2 GiB give a 180-second estimate, advancing 10% every 18 seconds. A matching 240-second sample advances 10% every 24 seconds. Progress stops at 90% until the build command succeeds, then reaches 100%.
  - If Go is missing or base Go is older than 1.21, the build target is `unavailable`: the old toolchain is not used for an Origin query, and other read-only checks do not fail solely for this reason. Formal installation prepares Go before resolution and stops if resolution still fails afterward.
  - Service file=0: Formal installation will auto-write to systemd; for non-systemd see "Service Manager" below.
  - Running=0: `journalctl -u derper -f` to check logs, mostly port conflicts or cert path/permission issues.
- Port listening (TLS / STUN)
  - Is 0: Service not running, blocked by firewall/security groups, or listening port doesn't match expected; open `${DERP_PORT}/tcp` and `${STUN_PORT}/udp`, for UFW execute `ufw allow <port>/tcp|udp`.
- Pure IP configuration detection (based on unit)
  - Is 0: Current unit is not "pure IP mode" (e.g., HostName is not IP). Execute `--repair` to rewrite, or `--force` for full reinstall; if public IP changed, sync `--ip`.
- Certificate (exists/SAN matches IP/not expiring within 30 days)
  - Any is 0: Re-run script (or `--repair`) to re-sign certificate; if IP changed ensure `--ip` points to new IP; if missing openssl, install first.
- Client verification mode
  - on: Enables `-verify-clients`, requires local tailscaled to be logged in (recommended). Merged systemd configuration, actual process arguments, and LocalAPI access as the derper service user are checked separately; unreadable process arguments produce unknown rather than a healthy result. For testing only, use `--no-verify-clients` temporarily (not recommended long-term).
- Running user (user and group for service execution)
  - Shows which user/group will run derper service (e.g., `derper (group: derper)`)
  - Default is the current login user; for production, prefer `--dedicated-user` (or customize with `--user`)
  - If user doesn't exist yet, group name shows as username placeholder
- Critical executable checks
  - Missing items (like curl/openssl/git/go): Formal installation will fill on-demand; for offline/restricted networks, install via package manager first.
- Service manager
  - systemd not detected: Cannot write service. Can run manually in foreground (example):
    `derper -c /var/lib/derper/derper.json -hostname <your-public-ip> -certmode manual -certdir /opt/derper/certs -http-port -1 -a :30399 -stun -stun-port 3478 -verify-clients -socket /run/tailscale/tailscaled.sock`
    Note: For older versions that do not support `-a`, use `-https-port 30399`. If `-stun-port` is unsupported, only the default STUN port 3478 can be used; the script rejects custom STUN ports that cannot take effect.
- Non-systemd environments will show manual run examples, installation process will abort.
- Suggestions (summary of recommended actions)
  - `<Ready: can skip directly>`: No action needed.
  - `Install derper (missing binary)`: Execute formal installation command from "Quick Start".
  - `--repair`: Only fix config/certificates, don't interrupt available dependencies (reinstalls derper if the binary drifts from the aligned target).
  - `--force`: Full reinstall (binary/certificates/service).

Common paths:
- Pre-check no fatal issues → Directly proceed to formal installation (or `--repair`).
- Pre-check shows "not logged in/port conflict/missing dependencies" → Handle first as above, then execute formal installation.

---

## Script Parameters

```text
--ip <IPv4>               Server public IP (recommended explicit; defaults to auto-detect)
--derp-port <int>         DERP TLS port, default 30399/TCP
--stun-port <int>         STUN port, default 3478/UDP
--cert-days <int>         Self-signed cert validity (days), default 365, range 1–365000
--auto-ufw                If UFW detected, auto-open ports

--goproxy <URL>           Go module proxy, e.g.: https://goproxy.cn,direct
                          Actual target resolution/build determines success; no homepage gate or auto-switch
--gosumdb <VALUE>         Go checksum database, e.g.: sum.golang.google.cn
--gotoolchain <MODE>      go toolchain policy, default auto (fetches the target-required toolchain)
                          Missing/old base Go falls back to official Go 1.27.5 with a pinned SHA-256
                          Later sudo calls discover /usr/local/go/bin/go without reinstalling a suitable version

--no-verify-clients       Disable client verification (not enabled by default; testing only)
--force-verify-clients    Force enable client verification (default behavior)
--region-id               ACL derpMap RegionID (default 900)
--region-code             ACL derpMap RegionCode (default my-derp)
--region-name             ACL derpMap RegionName (default "My IP DERP")
--allow-region-id-conflict
                          Explicitly allow sharing/replacing an occupied RegionID; other-node conflicts block by default
                          deploy/check read tailscale debug derp-map with python3; the same single target remains idempotent
                          Multi-node policy must still be merged manually without dropping existing Nodes
--user <username>         Specify which user runs derper (default: current login user)
                          Can specify existing users (e.g., nobody, www-data)
--use-current-user        Use the current login user to run derper (under sudo this is $SUDO_USER; default)
                          An explicit flag is never overridden by the non-interactive root default
--dedicated-user          Force a dedicated derper system account (recommended for production)
--security-level LEVEL    Hardening level: basic|standard|paranoid (default standard)
--accept-cert-rotation    Acknowledge fingerprint change and ACL cutover (--yes does not replace this)
prepare | apply | cancel | maintain
                          Candidate prepare / confirmed switch / discard / on-host maintain; see the maintenance guide
--enable-auto-maintain    Record automatic renewal and install the independent timer when write scope and a Tailnet target are ready
--disable-auto-maintain   Return to manual mode and remove the maintain timer
--lead-days <int>         Days before expiry to rotate; default 10% of lifetime (min 1, max 30); explicit values must fit the lifetime; judged on actual remaining seconds, and must be below the lifetime when auto-maintenance is enabled (1-day certificates cannot use it)
--policy-credential FILE  Root credential file, default /etc/derper/policy-api.env
--tailnet NAME            Target Tailnet, required for auto-maintain; a local login is not write permission
--relax-socket-perms      Temporarily chmod tailscaled socket to 0666 (emergency only; restored on exit)
--tls-connlimit N         Cap concurrent DERP TLS connections per source IP (nft covers IPv4/IPv6; iptables fallback covers IPv4 only)
                          Explicit 0 removes installed rules; omit the flag to leave existing rules
                          A failed install keeps the previous rules and returns non-zero; a failed or partial removal with explicit 0 also returns non-zero
                          Incompatible with --health-check/--check/--dry-run
--install-healthcheck-cron  Install a health check every 5 minutes. With systemd, write an oneshot timer and remove the old cron; otherwise write a cron that invokes a stable copy with bash
                          Any failed step rolls back to the previous schedule and returns non-zero; pass it during deploy or --repair, or run it alone against an existing deployment (idempotent)
                          Incompatible with --uninstall/--health-check/--check/--dry-run
--yes, --non-interactive  Non-interactive mode; does not confirm certificate rotation
--derper-version VER      Pin derper version (default latest); also accepts a Git commit
-V, --version             Print script version and exit
-h, --help                Show help and exit
--check / --dry-run       Only perform status and parameter checks, no install/write service/open ports
                          (prints both target and deployed User=)
--repair                  Only fix/rewrite config (systemd/certificates etc.); by default no derper reinstall
                          (reinstalls when the installed binary drifts from the aligned target version;
                          inherits deployed User= unless a user flag is given)
--force                   Force full reinstall (reinstall derper, re-sign certs, rewrite service)
                          Replacing an existing cert in non-interactive mode requires --accept-cert-rotation
--allow-non-global-ip     Allow private/reserved/documentation IPs (intranet testing only;
                          deployment mode rejects non-globally-routable addresses by default)

# Operations & Maintenance
--health-check            Only output health check summary (no system changes, for cron/monitoring)
                          Exit codes: 0 healthy, 1 confirmed fault; 2 is reserved for unknown and is never reported as healthy. Any non-zero means not healthy
                          If --metrics-textfile cannot be written, the summary is still printed but the exit code is 1 and the old metrics file is left unchanged
                          Cannot be combined with --check/--dry-run/--repair/--force/--uninstall/--recover-interrupted
--metrics-textfile <P>    Export health check as Prometheus text metrics to path P
                          Scheduler installation makes metric/state/probe paths absolute and escapes % for cron
                          (requires --health-check or --install-healthcheck-cron; use with node_exporter)
--uninstall               Stop and uninstall derper systemd service (keep binary and certificates; also removes the health-check timer/cron, certificate-maintain service/timer, and --tls-connlimit rules;
                          the health-check stable copy under /usr/local/lib/derper-deploy is kept and can be removed manually).
                          Remaining maintain unit files, enabled state, or running state exit non-zero and do not report completion
--purge                   With --uninstall: additionally delete installation directory (/opt/derper)
--purge-all               With --uninstall: on top of --purge, also delete binary, /etc/derper/derper.env, the health-check stable program/status, the maintenance script copy and target.conf, and the script-created tailscaled socket drop-in; firewall rules and user/group accounts require manual confirmation
--recover-interrupted     Explicitly recover an unfinished upgrade/migration. Interrupted steps are never continued automatically.
                          While an incomplete marker exists, ordinary install/repair/rotation/uninstall are blocked; the recovery
                          set and marker live under /var/lib/derper-deploy (root-owned). Not with install, repair, check, or uninstall.
```

> Compatibility: Script prioritizes new `-a :<PORT>` for listening; falls back to old parameter `-https-port <PORT>` if unsupported. If the installed derper does not support `-stun-port`, the script only permits the default port 3478; any other STUN port causes an explicit error and abort.

> Idempotency note: The script skips installation only when the existing pure-IP derper unit matches the requested parameters (IP, DERP/STUN ports, run user, security level, client verification), ports are healthy, the certificate uses upstream `<ip>.crt/.key` naming, matches the IP, is currently valid (including notBefore), live fingerprint matches disk, and (when the target is not `latest`) the installed derper version matches the target; otherwise it repairs on demand (including reinstalling derper when needed).

---

## Idempotency / Reentrant & Repair

- Default behavior: First perform status detection, skip if "pure IP mode" requirements met; otherwise repair on-demand (install missing components, regenerate certificates, rewrite service).
- Check mode:
  - Check only, no system changes: `bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --check`
  - Outputs tailscale/derper/ports/certificates/config status and suggested actions.
- Repair mode (don't interrupt available dependencies):
  - `sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --repair`
  - Behavior: Re-sign certificates if needed, rewrite systemd unit and enable+restart. Inherits deployed `User=` unless `--user`/`--use-current-user`/`--dedicated-user` is given.
  - Replacing an existing cert previews the new fingerprint ACL; type `rotate` interactively, or pass `--accept-cert-rotation` when non-interactive.
- Force reinstall:
  - `sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --force`
  - Behavior: Reinstall derper, re-sign certificates, rewrite and restart service. Non-interactive re-sign also requires `--accept-cert-rotation`.
- Version threshold (optional):
  - Specify tailscale minimum version via environment variable `REQUIRED_TS_VER` (default 1.66.3), visible in `--check/--dry-run` output.

---

## Configure derpMap in Tailscale Admin Console

Script auto-calculates SHA256 of certificate DER raw bytes and outputs ACL snippet like below (example, RegionID customizable):

```json
{
  "derpMap": {
    "OmitDefaultRegions": false,
    "Regions": {
      "900": {
        "RegionID": 900,
        "RegionCode": "my-derp",
        "RegionName": "My IP DERP",
        "Nodes": [
          {
            "Name": "900a",
            "RegionID": 900,
            "HostName": "<your-public-ip>",
            "DERPPort": 30399,
            "CertName": "sha256-raw:<fingerprint-from-script-output>"
          }
        ]
      }
    }
  }
}
```

Paste this snippet to Tailscale admin console → Access Controls (ACL) and save, wait 10–60 seconds to propagate to clients.

> Note: Using `CertName` fixes certificate fingerprint, no need for `InsecureForTests`. If port changed to 443, change `DERPPort` to 443.

### How to Retrieve Certificate Fingerprint Again

```bash
# Get from logs (printed when service starts)
journalctl -u derper --no-pager | grep sha256-raw | tail -1

# Preferred: fingerprint of the cert derper actually loads
openssl x509 -in /opt/derper/certs/<your-public-ip>.crt -outform DER | sha256sum | awk '{print $1}'

# Compatibility symlink (points at the .crt above)
openssl x509 -in /opt/derper/certs/fullchain.pem -outform DER | sha256sum | awk '{print $1}'
```

> Auto re-signing changes `CertName`. The script prints the pending ACL before switching, but it does not update the Tailscale admin console for you. Plan a change window: update ACL before restarting, or accept a brief outage and paste the new fingerprint. Non-interactive re-sign requires `--accept-cert-rotation` (`--yes` is not enough). Idempotent repair migrates legacy filenames in place when possible to avoid unnecessary fingerprint churn.

---

## Security Best Practices

The script implements several security hardening measures by default:

### Flexible User Configuration

**You can choose who runs derper** - the script supports three modes:

1. **Current user (default, simple)**
   - No user creation needed; best for personal or small-scale setups
   - Still protected by systemd hardening and least capability

2. **Dedicated `derper` user (`--dedicated-user`)**
   - Automatically created system user with no login shell, no home directory
   - Minimal permissions, isolated from other system activities
   - Best practice for production environments
   - Simpler deployment, no user creation needed
   - Suitable for testing or personal servers
   - Still secure with systemd hardening (see below)

3. **Specific user (`--user <username>`)**
   - Use existing system users like `nobody`, `www-data`, etc.
   - Flexible for integration with existing setups

**Technical details:**
- **Port ≥ 1024 (default 30399)**: Any non-root user can run derper without special capabilities
- **Port < 1024 (e.g., 443)**: Script automatically grants `CAP_NET_BIND_SERVICE` via systemd, regardless of which user you choose
- **Cross-distro compatibility**: Automatically detects `nologin` path (`/sbin/nologin` for RHEL/CentOS, `/usr/sbin/nologin` for Debian/Ubuntu, falls back to `/bin/false`)
- **Robust user creation**: Validates user/group existence before and after creation, with clear error messages on failure
- **Non-interactive root default**: When running non-interactively as root (no `SUDO_USER`) **and** no `--user`/`--use-current-user`/`--dedicated-user` is given, a first-time deploy defaults to `--dedicated-user`. An existing unit's `User=` is inherited so `--repair` does not silently change ownership.

### systemd Security Hardening

The following `[Service]` excerpt shows hardening for the default node-state directory at the `standard` security level. The complete unit also includes the run user, `ExecStart`, and other settings:

```ini
[Service]
# Prevent privilege escalation
NoNewPrivileges=true

# Read-only filesystem by default; hide home directories and isolate temporary files
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

# systemd manages writable node state; the installation tree and certificates stay read-only
StateDirectory=derper
StateDirectoryMode=0700
ReadWritePaths=/var/lib/derper

# AF_UNIX is needed for the local tailscaled authentication socket
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6

# Allow service system calls; return EPERM when denied
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
```

The default unit stores node identity with `-c /var/lib/derper/derper.json`. With a custom `NODE_STATE_DIR`, follow the generated unit's `ReadWritePaths` and `-c` paths. `-verify-clients -socket /run/tailscale/tailscaled.sock` requires `AF_UNIX`.

Migration may leave `/opt/derper/derper.json` as a copy of the node's private key. Confirm the current unit's `-c` path, readability by the run user, and service health before manually archiving or removing the old file under your backup policy. Its presence alone is not a reason to delete it.

### Certificate Security

- **Private key protection**: key file mode `640` (root + service group readable)
- **Directory isolation**: Certificate directory (`/opt/derper/certs`) mode `750`, owned by `root:<service group>` (service account read-only)
- **SHA256 verification**: Go toolchain downloads are integrity-checked before extraction

### Network Security

- **Client verification**: `-verify-clients` enabled by default (requires local tailscaled authentication)
- **Firewall guidance**: Script provides instructions for UFW, firewalld, and iptables
- **Port restriction**: Only opens necessary ports (DERP TLS + STUN UDP)

### Additional Recommendations

For production deployments, consider:

1. **Use trusted CA certificates** instead of self-signed (via Let's Encrypt/ACME or your organization's CA)
2. **Deploy on port 443** for better firewall traversal: `--derp-port 443`
3. **Enable automatic updates** for derper binary and system packages
4. **Monitor with Prometheus**: Use `--health-check --metrics-textfile` for alerting
5. **Regular certificate rotation**: Default lifetime is 365 days. Use prepare/apply/cancel for a planned fingerprint change; see the maintenance guide. Isolated Tailnet writes remain outstanding.

---

## Common Verification Commands

```bash
# Service status and logs
systemctl status derper
journalctl -u derper -f

# Port listening (TCP 30399, UDP 3478)
ss -tulpn | grep -E ':30399|:3478'

# TLS handshake (self-signed will warn untrusted, normal)
openssl s_client -connect <your-public-ip>:30399 -servername <your-public-ip>

# STUN port reachability (client/external host)
nc -zvu <your-public-ip> 3478

# Client observe DERP:
tailscale netcheck

# Check if "via DERP(my-derp)"
tailscale ping -c 5 <peer-tailscale-ip>
```

---

## Firewall Configuration (Multi-platform)

The script automatically detects and provides instructions for your firewall solution:

### UFW (Ubuntu/Debian)

```bash
# Manual execution
ufw allow 30399/tcp
ufw allow 3478/udp

# Or use --auto-ufw flag for automatic configuration
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --auto-ufw
```

### firewalld (RHEL/CentOS/Fedora)

```bash
firewall-cmd --permanent --add-port=30399/tcp
firewall-cmd --permanent --add-port=3478/udp
firewall-cmd --reload
```

### iptables (Direct rules)

```bash
# Add rules
iptables -I INPUT -p tcp --dport 30399 -j ACCEPT
iptables -I INPUT -p udp --dport 3478 -j ACCEPT

# Save rules (Debian/Ubuntu with netfilter-persistent)
netfilter-persistent save

# Or save rules (RHEL/CentOS with iptables-services)
service iptables save
```

**Note**: Don't forget to also open these ports in your cloud provider's security groups (AWS, Alibaba Cloud, etc.).

### The third port: 41641/udp (optional, closed by default)

`41641` is tailscaled's default port (`--port` changes it) and carries the WireGuard data plane and disco probes. It is **not a derper port**, so it never appears in the DERP/STUN rules above. With `-verify-clients` enabled by default, a local tailscaled runs on the deploy host, so this UDP listener is normally present.

- Closed: DERP TCP relaying still works, and this server may still form direct paths through NAT traversal and outbound UDP. Check actual paths with `tailscale status`.
- Open: this can improve the success rate of direct paths to the server, at the cost of one more public UDP endpoint that answers probes. A blocked STUN/UDP probe does not imply that DERP/TCP relaying is unavailable.
- Neither the script nor `--auto-ufw` adds this rule. Add it by hand and append `UDP 41641` to the cloud security group inbound rules when you need it:

```bash
# UFW
ufw allow 41641/udp

# firewalld
firewall-cmd --permanent --add-port=41641/udp && firewall-cmd --reload

# iptables
iptables -I INPUT -p udp --dport 41641 -j ACCEPT
```

---

## Troubleshooting

### Get Certificate Fingerprint (logs/online handshake quick reference)

When need to fill `CertName` (sha256-raw:<hex>) in ACL or suspect certificate mismatch, use these two methods to quickly get current fingerprint:

1) Extract from systemd logs (derper prints on service start)

```bash
journalctl -u derper --no-pager | grep -oE 'sha256-raw:[0-9a-f]+' | tail -1
```

2) Online TLS handshake capture current certificate and calculate (no need to login server filesystem)

Linux (using sha256sum):

```bash
openssl s_client -connect <your-public-ip>:<DERP_PORT> -servername <your-public-ip> -showcerts </dev/null \
  | sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' \
  | openssl x509 -outform DER \
  | sha256sum | awk '{print $1}'
```

macOS (using shasum):

```bash
openssl s_client -connect <your-public-ip>:<DERP_PORT> -servername <your-public-ip> -showcerts </dev/null \
  | sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' \
  | openssl x509 -outform DER \
  | shasum -a 256 | awk '{print $1}'
```

Additional: If certificate file generated locally, can also directly calculate from file (same as "How to Retrieve Certificate Fingerprint Again"):

```bash
openssl x509 -in /opt/derper/certs/<your-public-ip>.crt -outform DER | sha256sum | awk '{print $1}'
# or compatibility symlink
openssl x509 -in /opt/derper/certs/fullchain.pem -outform DER | sha256sum | awk '{print $1}'
```

Tip: Replace `<DERP_PORT>` with actual port (default 30399). If handshake fails, check cloud security groups/local firewall opening, `derper` running status, and port occupation.

---

## Monitoring & Alerting (Health Check + Prometheus)

### Health Check (for cron/timer periodic execution)

```bash
# Only output health summary (no system changes)
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --health-check

# Also export Prometheus text metrics (for node_exporter textfile collector to scrape)
sudo bash scripts/deploy_derper_ip_selfsigned.sh \
  --ip <your-public-ip> \
  --health-check \
  --metrics-textfile /var/lib/node_exporter/textfile_collector/derper.prom
```

Exit code semantics (for shell/monitoring decision):

```text
0  All key health items normal (service, listeners, desired configuration, and certificates are healthy, the live certificate matches the on-disk certificate; with -verify-clients on, tailscaled is running and a LocalAPI request as the derper service user succeeds)
1  At least one critical health check is a confirmed failure, or --metrics-textfile could not be written
2  Result unknown: the caller cannot read the certificate directory, or it cannot be confirmed that the derper service user can request tailscaled LocalAPI; unknown is never reported as healthy
```

Any non-zero status means not healthy, so an existing `if ! --health-check` guard keeps working unchanged.

> 💡 **v0.2.2 Improvement**: `--metrics-textfile` write failure no longer causes script abort; outputs warning and continues execution.
>
> 💡 **v0.2.5 Improvement**: Health checks connect to the DERP TLS port and compare the live certificate fingerprint with the on-disk certificate, preventing false positives when a renewed certificate has not been loaded.
>
> 💡 **v0.2.14 Improvement**: Exit codes distinguish confirmed fault (1) from unknown (2); with `-verify-clients` on, tailscaled running state and LocalAPI authorization are part of the verdict; a mismatched certificate/key pair is detected and blocks restart; new `derper_check_unknown` and `derper_metrics_unixtime` metrics.

Example (alert only on anomaly):

```bash
if ! sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --health-check >/tmp/derper_health.txt 2>&1; then
  echo "[ALERT] DERP health check failed" >&2
  tail -n +1 /tmp/derper_health.txt >&2
fi
```

Example output (excerpt):

```text
✅ Service: derper is running
✅ Port: TLS 30399/tcp is listening
✅ Port: STUN 3478/udp is listening
✅ Configuration: current unit uses pure IP mode
✅ Configuration: current unit matches requested parameters
✅ Certificate: live service matches the on-disk certificate
✅ Certificate: naming is compatible with derper manual mode (<hostname>.crt/.key)
✅ Client verification runtime arguments: -verify-clients confirmed
✅ LocalAPI: access as the derper service user confirmed
✅ Certificate: 287 days remaining
ℹ️  Resource: derper memory RSS ~3 MiB
```

An unknown result is shown as a ⚠️ line (for example "Certificate: no permission to confirm" or "Client verification runtime arguments: unable to read actual process arguments; state unknown") and returns exit code 2. After the caller (often root) succeeds, the script switches to the unit `User=` and actually requests LocalAPI; socket ownership, permission bits, or the caller's own access are only hints, not substitutes. If that identity switch cannot be performed, the result is unknown.

Prometheus metrics sample (text file content):

```text
derper_up 1
derper_healthy 1
derper_tls_listen 1
derper_stun_listen 1
derper_cert_days_remaining 287
derper_verify_clients 1
derper_pure_ip_config_ok 1
derper_desired_config_ok 1
derper_cert_live_match 1
derper_metrics_unixtime 1792540800
derper_check_unknown 0
derper_process_rss_bytes 3145728
```

Notes:
- This script's built-in is "textfile export" method, recommended with `node_exporter`'s `--collector.textfile`;
- If you've deployed `node_exporter` (default listens 9100), Prometheus directly scrapes its 9100 port, while enabling textfile collection of above file;
- To change file path, adjust `node_exporter`'s `--collector.textfile.directory` parameter accordingly;
- `derper_healthy` is 0 on any failed check or unknown result; `derper_check_unknown 1` means the result is unknown rather than a confirmed fault; a `derper_metrics_unixtime` that stops advancing means the scheduler is not running.

Hands-off scheduling (recommended):

```bash
# Pass it during deploy or --repair; running it alone against an already healthy deployment only updates the schedule (idempotent)
sudo bash scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --install-healthcheck-cron \
  --metrics-textfile /var/lib/node_exporter/textfile_collector/derper.prom
```

- With systemd it writes `derper-healthcheck.timer` + `derper-healthcheck.service` (every 5 minutes) and removes any old `/etc/cron.d/derper-healthcheck`; without systemd it writes that cron file instead.
- The schedule calls a root-owned stable copy via `bash` (default `/usr/local/lib/derper-deploy/deploy_derper_ip_selfsigned.sh`), so a source script without the executable bit, or one moved away later, does not break it; re-running only updates this single schedule, so cron and timer never coexist.
- Any failed install or migration step rolls back to the previous schedule and returns non-zero; a timer that was stopped or disabled before is not started.
- Inspect with `systemctl list-timers derper-healthcheck.timer` and `journalctl -u derper-healthcheck.service`.

Manual crontab example (refresh metrics every 1 minute):

```cron
* * * * * root bash /path/scripts/deploy_derper_ip_selfsigned.sh --ip <your-public-ip> --health-check --metrics-textfile /var/lib/node_exporter/textfile_collector/derper.prom >/var/log/derper_health.log 2>&1
```

---

## Running `tailscaled` (for client verification)

If script/service enables `-verify-clients`, local machine needs `tailscaled` running and logged into Tailnet:

```bash
sudo systemctl enable --now tailscaled
sudo tailscale up
# Or: sudo tailscale up --authkey tskey-xxxx
```

If temporarily unable to login, can append `--no-verify-clients` when running script (testing only).

---

## Uninstall

```bash
# Stop and uninstall systemd service (keep binary and certificates; also removes the health-check timer/cron, certificate-maintain service/timer, and --tls-connlimit rules)
sudo bash scripts/deploy_derper_ip_selfsigned.sh --uninstall

# Uninstall and cleanup installation directory (certificates etc.)
sudo bash scripts/deploy_derper_ip_selfsigned.sh --uninstall --purge

# Complete cleanup (including binary, /etc/derper/derper.env, and the script-created tailscaled socket drop-in; firewall rules and user/group accounts are not auto-deleted)
sudo bash scripts/deploy_derper_ip_selfsigned.sh --uninstall --purge-all
```

Note: Uninstall doesn't affect Tailscale itself (tailscaled, clients etc.). To remove together, use the distro's normal method. Ordinary uninstall and `--purge` keep the health-check stable copy and the maintenance script copy. `--purge-all` removes the stable program and status (default directory `/usr/local/lib/derper-deploy/`, including the cron fallback directory), plus the maintenance script copy and `target.conf`, and removes empty directories. Unrelated user files remain; a symlink program directory or failed deletion returns non-zero. Cleanup continues after failures, but any remaining health or maintenance scheduler, firewall rule, main unit, binary, or managed directory makes the command exit non-zero without reporting completion.

---

## Common Issues & Troubleshooting

- Go proxy timeout:
  - Use China mainland proxy and checksum mirror, e.g.:
    ```bash
    --goproxy https://goproxy.cn,direct --gosumdb sum.golang.google.cn
    ```
- Go module proxy cannot resolve a commit/revision (error contains `invalid version`, followed by direct-source `git ls-remote` or `git fetch` with `exit status 128`):
  - Cause: with `-verify-clients` enabled and no explicit `--derper-version`, the script first resolves tailscaled's reported revision to a canonical module version and installs that version on success. If the proxy temporarily cannot complete the mapping, Go falls back along `GOPROXY` to `direct`, and direct access to GitHub is normally blocked from mainland networks.
  - Solution: retry the same command first; proxy-side resolution failures are usually transient. If it persists, use a proxy that supports revision queries, e.g. `--goproxy https://proxy.golang.com.cn,direct --gosumdb sum.golang.google.cn`. Do not disable `-verify-clients` or the checksum database just to get past this failure.
  - Scope: the failure happens before a candidate binary is published, so the existing derper is not replaced.
- Go version and toolchain:
  - Base Go ≥1.21 only enables automatic toolchain selection; it does not prove compatibility with the target derper. The script resolves the actual target module, reports its Go requirement, and by default uses `--gotoolchain auto` to download and verify the required toolchain through the current GOPROXY/GOSUMDB.
  - Once base Go meets the bootstrap threshold, go.dev being unreachable does not prevent toolchain acquisition through the module proxy. go.dev is checked only when the base Go distribution still needs downloading. Target resolution or verification failure exits nonzero without disabling verification or publishing an unconfirmed candidate.
  - For transient GOSUMDB `unexpected EOF` or TLS handshake timeout, retry the same command and reuse verified caches. Never bypass this with `--gosumdb off`, disabled verification, or an unknown source.
  - Root builds persist `GOPATH`, `GOMODCACHE`, and `GOCACHE` under `/var/cache/derper-deploy/go-build` for reuse across runs; exit cleanup does not remove them. `DERPER_GO_BUILD_CACHE_DIR` can select another cache satisfying the ownership and path checks. Independent non-root queries/tests use the run's secure temporary cache. Query/build `GOTMPDIR` and `TMPDIR` use the preflighted temporary directory and are cleaned on exit. The caller's existing `~/go` is neither written to nor deleted. See [Go build cache and disk space](MAINTENANCE_EN.md#go-build-cache-and-disk-space).
- `derper --version` shows `ERR-BuildInfo`:
  - This is only a missing upstream release stamp when building with `go install tailscale.com/cmd/derper@version`, not a module-version or service failure. Check the actual module with `go version -m /usr/local/bin/derper` or the script's `status`; without Go, the script also falls back to embedded module metadata.
- derper parameter incompatibility:
  - New version removes `-https-port`, uses `-a :<PORT>`. Script auto-adapts, no manual changes needed.
- `-verify-clients` failure:
  - Check tailscaled and request LocalAPI as the actual derper service user. Do not disable verification merely to pass diagnostics; `--no-verify-clients` is for explicitly isolated tests only.
- IPv6 health warning (`ip6tables MARK`):
  - Try: `sudo modprobe xt_mark && sudo systemctl restart tailscaled`
  - Or switch to legacy backend:
    ```bash
    sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
    sudo update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
    sudo systemctl restart tailscaled
    ```
- Port blocked:
  - Confirm "cloud security groups + local firewall (like UFW)" opened `DERP_PORT/tcp` and `3478/udp`.

---

## Change Port to 443 (Optional)

Some networks are friendlier to `443/tcp`:

1) Modify service listening port: Run script with `--derp-port 443`.
2) In ACL, change `DERPPort` to `443`.
3) Open cloud security groups/local firewall's `443/tcp`.

> Note: Still uses "IP-based self-signed certificate + CertName fingerprint" for verification.

---

## Maintenance & Upgrade

```bash
# View/restart service
systemctl status derper
systemctl restart derper

# Upgrade derper binary (keep existing service and certificates)
GOTOOLCHAIN=auto go install tailscale.com/cmd/derper@latest
systemctl restart derper

# Backup certificates (fingerprint change requires ACL update)
tar -C /opt/derper -czf derper-certs-backup.tgz certs/
```

Uninstall (use with caution):

```bash
sudo systemctl disable --now derper
sudo rm -f /etc/systemd/system/derper.service
sudo systemctl daemon-reload
sudo rm -rf /opt/derper
sudo rm -f /usr/local/bin/derper
```

---

## Checklist

- [ ] Server opens `DERP_PORT/tcp` and `3478/udp` (cloud security groups + local firewall).
- [ ] Run script and record output `CertName` fingerprint.
- [ ] Merge this node fragment into the latest policy, preserving grants, SSH rules and other Regions; verify the distributed map and CertName.
- [ ] On clients, run `tailscale netcheck`, `tailscale ping` to verify "via DERP(my-derp)".
- [ ] Backup `/opt/derper/certs/` to prevent fingerprint change from certificate changes.
