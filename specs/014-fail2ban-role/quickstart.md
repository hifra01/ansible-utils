# Quickstart Validation Guide: `hifra01.utils.fail2ban`

**Feature**: `014-fail2ban-role`
**References**: [spec.md](spec.md) | [data-model.md](data-model.md) | [role-interface.md](contracts/role-interface.md)

## Prerequisites

- Python virtual environment with `requirements.txt` installed (`ansible-core`, `molecule`, `molecule-plugins[docker]`, `ansible-lint`, `yamllint`).
- Running Docker daemon accessible to the current user.

```bash
source .venv/bin/activate
```

## 1. Lint Validation

Run repository linters from the repository root:

```bash
yamllint .
ansible-lint
```

Expected outcome: both commands exit `0` with zero errors.

## 2. Single-Distro Molecule Iteration

Run the `fail2ban` Molecule scenario on Ubuntu 24.04 for fast feedback:

```bash
./test-matrix.sh -r fail2ban -o ubuntu2404
```

## 3. Full 8-Distro Matrix Verification

Run the complete supported OS matrix (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`):

```bash
./test-matrix.sh -r fail2ban
```

## Expected Verification Outcomes (`molecule/default/verify.yml`)

1. `fail2ban` is installed and its systemd service is `active` and `enabled`.
2. `/etc/fail2ban/jail.d/99-fail2ban.local` exists (`0644`, `root:root`) with configured `[DEFAULT]` and `[sshd]` settings (and any custom jail defined in `converge.yml`).
3. Vendor `/etc/fail2ban/jail.conf` exists and does not contain the role's managed header or custom overrides.
4. `fail2ban-client -t` exits `0`.
5. `fail2ban-client status` includes `sshd`, and `fail2ban-client get sshd bantime`, `maxretry`, `findtime`, and `ignoreip` match the converged variables.
6. Molecule's built-in idempotence step reports `changed=0` on the second converge pass.
7. Pre-flight validation rejects invalid inputs (e.g., `fail2ban_maxretry: 0`) before modifying any files.
