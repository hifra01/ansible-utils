# Phase 0 Research: Node.js via NVM Role (`nodejs`)

**Feature Branch**: `016-nodejs-nvm-role`
**Date**: 2026-12-31
**Spec**: [spec.md](spec.md)

## Research Decisions

### 1. NVM Installation & In-Place Upgrade Mechanism

- **Decision**: Install and upgrade NVM in `nodejs_nvm_dir` (default `/usr/local/nvm`) using `ansible.builtin.git` (`repo: "{{ nodejs_nvm_repo_url }}"`, `version: "{{ nodejs_nvm_version }}"`, `depth: 1`, `force: false`).
- **Rationale**:
  - `ansible.builtin.git` is natively idempotent (`changed: false` when already checked out at `nodejs_nvm_version`) and cleanly switches tags when `nodejs_nvm_version` is updated.
  - Upstream `nvm-sh/nvm`'s `.gitignore` ignores `versions/`, `alias/`, `.cache/`, and `current/`, so checking out a newer NVM release tag in place preserves all previously installed Node.js runtimes and aliases.
  - Unlike upstream's `curl | bash` (`install.sh`), `ansible.builtin.git` never touches `/root/.bashrc` or user dotfiles, avoids piping remote scripts to a shell, and directly honors `nodejs_nvm_repo_url` for internal Git mirrors.
- **Alternatives considered**:
  - *Official `install.sh` with `PROFILE=/dev/null`*: Still invokes `git` under the hood, requires custom idempotency checks for upgrades, and executes a remote shell script.
  - *GitHub release tarball extraction*: Avoids requiring `git`, but loses native `nodejs_nvm_repo_url` Git mirror support and requires a synthetic version marker file to track installed NVM releases idempotently.

### 2. Multi-User Command Availability Across All Shell & Execution Contexts

- **Decision**: Combine three complementary layers:
  1. **Stable runtime pointer**: Maintain `{{ nodejs_nvm_dir }}/current` as a symlink to `{{ nodejs_nvm_dir }}/versions/node/<resolved_default_version>`.
  2. **System-wide `PATH` symlinks (`nodejs_manage_symlinks: true`)**: Symlink every executable in `{{ nodejs_nvm_dir }}/current/bin/` (`node`, `npm`, `npx`, `corepack`, Corepack shims, and global package binaries) into `nodejs_symlink_dir` (default `/usr/local/bin`), pruning stale symlinks whose targets start with `{{ nodejs_nvm_dir }}/` and refusing to overwrite unmanaged binaries unless `nodejs_force_symlinks: true`.
  3. **Global shell initialization (`nodejs_configure_profile: true`, `nodejs_configure_interactive_shells: true`)**:
     - Deploy `{{ nodejs_profile_script_path }}` (default `/etc/profile.d/nvm.sh`, mode `'0644'`) exporting `NVM_DIR`, optional `NVM_NODEJS_ORG_MIRROR`, sourcing `"$NVM_DIR/nvm.sh"` normally (without `--no-use`, so `nvm current` immediately reports the active default), and sourcing `"$NVM_DIR/bash_completion"` in `bash`.
     - Add an idempotent guarded `ansible.builtin.blockinfile` block in the OS-family global interactive bash rc (`/etc/bash.bashrc` on Debian, `/etc/bashrc` on RedHat) and global zsh rc (`/etc/zsh/zshrc` on Debian, `/etc/zshrc` on RedHat, when present) that sources `{{ nodejs_profile_script_path }}` only if `nvm` is not already defined.
- **Rationale**:
  - `/etc/profile.d/` covers login shells (`ssh`, `su -`) for all users, while global interactive rc hooks cover non-login interactive shells (`bash`, `su user`, `docker exec -it bash`) without touching per-user dotfiles.
  - `/usr/local/bin` is in the default `PATH` and `sudo` `secure_path` on all 8 Debian/Ubuntu and Rocky Linux distributions, ensuring `node`, `npm`, `npx`, and global CLI tools work in non-interactive SSH commands, `sudo`, `cron`, and `systemd` services.
  - Pointing `/usr/local/bin/<bin>` through `{{ nodejs_nvm_dir }}/current/bin/<bin>` makes default-version switches atomic and keeps stale-symlink detection deterministic (target prefix `{{ nodejs_nvm_dir }}/`).
- **Alternatives considered**:
  - *`/etc/profile.d/nvm.sh` only*: Fails for non-interactive shells, `sudo`, `cron`, and `systemd` units.
  - *Sourcing `nvm.sh --no-use`*: Slightly faster shell startup, but causes `nvm current` to report `system` instead of the active NVM version until the user manually runs `nvm use`.

### 3. Idempotent Node.js Version Management & Opt-In Upgrades

- **Decision**: Compute the deduplicated desired version list as the union of `nodejs_versions` and `[nodejs_default_version]`. For each specifier:
  - When `nodejs_upgrade_versions: false` (default), check `nvm version "<spec>"` locally first; only run `nvm install "<spec>"` if the output is `N/A`.
  - When `nodejs_upgrade_versions: true`, compare `nvm version "<spec>"` against `nvm version-remote "<spec>"` and run `nvm install "<spec>"` only if the remote version is newer/different.
  - Resolve the exact installed version for `nodejs_default_version`, update `nvm alias default <resolved>` only when the current default alias differs, and point `{{ nodejs_nvm_dir }}/current` to `{{ nodejs_nvm_dir }}/versions/node/<resolved>`.
  - For `nodejs_absent_versions`, check local `nvm version "<spec>"`, assert it does not resolve to the active default version, and run `nvm uninstall "<resolved>"` only when installed.
- **Rationale**:
  - Local-first resolution makes repeated runs fast, offline-tolerant once installed, and strictly idempotent (`changed=0`) even for major-version specifiers like `"24"` or aliases like `"lts/*"`.
  - Comparing remote vs local when `nodejs_upgrade_versions: true` keeps upgrade runs idempotent as well.
- **Alternatives considered**:
  - *Running `nvm install` unconditionally*: Queries `nodejs.org` on every run and causes unexpected patch upgrades during routine playbook executions.

### 4. Shared Permissions & Group-Writable Mode

- **Decision**: Run NVM and npm operations under a controlled `umask` (`0022` when `nodejs_nvm_group_writable: false`, `0002` when `true`), enforce directory ownership `{{ nodejs_nvm_owner }}:{{ nodejs_nvm_group }}`, set directory mode `'0755'` (or `'2775'` with setgid when `nodejs_nvm_group_writable: true`), and run an idempotent `find`-based permission/ownership reconciliation pass that only modifies entries that deviate from the target state.
- **Rationale**:
  - Keeps `/usr/local/nvm` read-only to unprivileged users by default (preventing tampering) while ensuring every file unpacked by NVM/npm is world-readable and traversable.
  - Avoids recursive `ansible.builtin.file` `recurse: true` performance penalties and spurious changed states across large `node_modules` trees.
- **Alternatives considered**:
  - *`ansible.builtin.file` with `recurse: true`*: Slow on deep `node_modules` trees and can unintentionally alter executable bits on binaries if file/dir modes are not split carefully.

### 5. Global npm Packages, Custom Registry, and Corepack Across Node.js 24/25/26+

- **Decision**:
  - Apply `nodejs_npm_registry`, `nodejs_global_packages`, and `nodejs_enable_corepack` to the active `nodejs_default_version` environment (`{{ nodejs_nvm_dir }}/current/bin/npm`).
  - Query currently installed global packages once via `npm list -g --depth=0 --json` and only invoke `npm install -g` / `npm uninstall -g` for entries whose state or pinned version differs from the desired state.
  - When `nodejs_enable_corepack: true`, check if `{{ nodejs_nvm_dir }}/current/bin/corepack` exists; if absent (Node.js 25/26+), install `corepack` globally via `npm install -g corepack`, then run `corepack enable --install-directory "{{ nodejs_nvm_dir }}/current/bin"` if shims (`yarn`/`pnpm`) are not yet present.
  - Run the symlink synchronization step **after** global packages and Corepack are configured so all resulting CLI binaries and shims are immediately linked into `nodejs_symlink_dir`.
- **Rationale**:
  - Single JSON inventory query keeps global package checks O(1) and strictly idempotent.
  - Explicitly handling missing `corepack` ensures compatibility with both Node.js 22/24 (bundled Corepack) and Node.js 25/26+ (unbundled Corepack).

### 6. Multi-OS Prerequisites & Rocky Linux 8/9/10 Quirks

- **Decision**:
  - Isolate OS-specific variables in `vars/Debian.yml` and `vars/RedHat.yml`:
    - `Debian`: `ca-certificates`, `curl`, `git`, `gzip`, `tar`, `xz-utils`; bash rc `/etc/bash.bashrc`; zsh rc `/etc/zsh/zshrc`.
    - `RedHat`: `ca-certificates`, `git`, `gzip`, `tar`, `xz` (omitting `curl` because Rocky 9/10 ship `curl-minimal`, which provides `/usr/bin/curl` and conflicts with `curl`); conditionally install `curl` only if `/usr/bin/curl` does not exist; bash rc `/etc/bashrc`; zsh rc `/etc/zshrc`.
  - Use `ansible_facts[...]` syntax throughout for `ansible-core >= 2.21.0` compatibility.
  - Keep the standard RHEL/Rocky 8 `python39` bootstrap at the top of `molecule/default/prepare.yml`.
- **Rationale**:
  - Prevents `dnf` conflict errors on Rocky Linux 9 and 10 minimal containers while guaranteeing `/usr/bin/curl` is available on all 8 CI distributions.
  - All 8 target distributions provide `glibc >= 2.28`, which satisfies official prebuilt Node.js 22, 24, and 26 Linux binaries without requiring compilers or source builds.
