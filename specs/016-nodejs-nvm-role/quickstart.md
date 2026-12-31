# Quickstart Validation Guide: `hifra01.utils.nodejs`

**Feature Branch**: `016-nodejs-nvm-role`
**Date**: 2026-12-31
**Role Contract**: [contracts/role-interface.md](contracts/role-interface.md)

## Prerequisites

- Python virtual environment with collection test dependencies installed:
  ```bash
  python3 -m venv .venv && source .venv/bin/activate
  pip install -r requirements.txt
  ```
- Running Docker daemon with outbound network access to `github.com`, `nodejs.org`, and `registry.npmjs.org`.

## 1. Lint Validation

Run both repository linters from the repository root:

```bash
yamllint .
ansible-lint
```

**Expected outcome**: Both commands exit `0` with zero errors.

## 2. Single-Distro Molecule Iteration

Run a fast end-to-end check on Ubuntu 24.04 or Rocky Linux 9:

```bash
./test-matrix.sh -r nodejs -o ubuntu2404
./test-matrix.sh -r nodejs -o rockylinux9
```

Or step through phases interactively inside `roles/nodejs/`:

```bash
cd roles/nodejs
MOLECULE_DISTRO=geerlingguy/docker-ubuntu2404-ansible:latest molecule converge
MOLECULE_DISTRO=geerlingguy/docker-ubuntu2404-ansible:latest molecule idempotence
MOLECULE_DISTRO=geerlingguy/docker-ubuntu2404-ansible:latest molecule verify
MOLECULE_DISTRO=geerlingguy/docker-ubuntu2404-ansible:latest molecule destroy
```

## 3. Full 8-Distro Multi-OS Matrix Verification

Run the full CI matrix in parallel across all 8 supported distributions (`ubuntu2204`, `ubuntu2404`, `ubuntu2604`, `debian12`, `debian13`, `rockylinux10`, `rockylinux9`, `rockylinux8`):

```bash
./test-matrix.sh -r nodejs
```

## 4. What Verification Asserts

The Molecule `verify.yml` suite validates all core user stories and edge cases against the converged container:

1. **All-user non-interactive availability**: Both `root` and an unprivileged user (`nodeuser`) execute `node -v`, `npm -v`, `npx -v`, global package binaries, and Corepack shims using a minimal `PATH=/usr/local/bin:/usr/bin:/bin`.
2. **All-user interactive shell availability**: `nodeuser` executes `nvm --version`, `nvm current`, and `nvm ls` in both a login shell (`su - nodeuser -c ...`) and an interactive non-login `bash` shell (`bash -ic ...`).
3. **Per-user version switching**: `nodeuser` runs `nvm use 22` in their own session and sees `v22.x`, while the system-wide default remains `v24.x` for all other shells.
4. **Shared directory security**: `nodeuser` is denied write access to `/usr/local/nvm` under default read-only ownership (`root:root`, `0755`).
5. **Default switching & stale symlink cleanup**: Switching `nodejs_default_version` or removing a global package updates `/usr/local/nvm/current` and prunes stale managed symlinks without touching unmanaged binaries in `/usr/local/bin`.
6. **Strict idempotency**: Molecule's built-in `idempotence` phase confirms `changed=0` on a second consecutive converge across all 8 distributions.
