# Quickstart Validation Guide: `cloudflare_firewall`

**Feature**: `015-cloudflare-firewall-role` | **Date**: 2026-12-29

## Prerequisites

- Python virtual environment with collection dev/test dependencies:
  ```bash
  python3 -m venv .venv && source .venv/bin/activate
  pip install -r requirements.txt
  ```
- Docker daemon running locally (for Molecule container tests).

## 1. Static Linting

From the repository root:

```bash
yamllint .
ansible-lint
```

Expected outcome: zero errors from both linters.

## 2. Multi-Distro Molecule Verification

Test across all 8 CI distributions (Ubuntu 22.04/24.04/26.04 with UFW, Debian 12/13 with `nftables`, Rocky Linux 8/9/10 with `firewalld`):

```bash
./test-matrix.sh -r cloudflare_firewall
```

Or test a single distribution during iteration:

```bash
./test-matrix.sh -r cloudflare_firewall -o ubuntu2404
./test-matrix.sh -r cloudflare_firewall -o debian13
./test-matrix.sh -r cloudflare_firewall -o rockylinux9
```

## 3. What the Molecule Scenario Validates

1. **Pre-existing manual rules (`prepare.yml`)**: Installs the native firewall and adds manual rules (`9100/tcp` and source `198.51.100.10`) prior to role convergence.
2. **Role convergence (`converge.yml`)**: Applies `hifra01.utils.cloudflare_firewall` with custom SSH port (`2222`), enabled private IP allowlisting, and enabled `systemd` auto-update timer.
3. **Idempotence (`molecule idempotence`)**: Re-runs `converge.yml` and asserts `changed=0`.
4. **System verification (`verify.yml`)**:
   - Native firewall service (`ufw` / `nftables` / `firewalld`) is active and enabled with default-deny inbound policy.
   - `cloudflare-firewall-update.timer` is active and enabled.
   - TCP ports `80` and `443` allow all fetched Cloudflare IPv4 and IPv6 CIDRs under role-owned rules/sets.
   - Custom SSH port `2222` is allowed (and on `firewalld`, OS-default `ssh` service is removed).
   - Configured private IP CIDRs are allowed.
   - Pre-existing manual rules (`9100/tcp` and `198.51.100.10`) remain 100% intact.
   - Simulated Cloudflare IP feed update adds a new CIDR and prunes a retired CIDR cleanly while preserving manual rules.
   - Simulated empty/malformed feed aborts non-zero and leaves active Cloudflare rules untouched.
