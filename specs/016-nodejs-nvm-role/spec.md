# Feature Specification: Node.js via NVM Role (`nodejs`)

**Feature Branch**: `016-nodejs-nvm-role`

**Created**: 2026-12-31

**Status**: Draft

**Input**: User description: "create ansible role to install nodejs using nvm, command should be available to all user. create branch name based on constitution"

## Clarifications

### Session 2026-12-31

- Q: Which default Node.js version should the role install when `nodejs_default_version` and `nodejs_versions` are not explicitly overridden? (FR-005, FR-012) → A: Pin `nodejs_default_version` to `"24"` and `nodejs_versions` to `["24"]` (Node.js 24 LTS) for deterministic major-version provisioning, while still supporting any NVM version specifier (such as `"22"`, `"26"`, exact semantic versions, or `"lts/*"`).
- Q: When a major-version or alias specifier (such as `"24"` or `"lts/*"`) is already satisfied by an installed Node.js release, how should subsequent role runs behave when a newer minor or patch release exists upstream? (FR-005, SC-005) → A: Keep already-installed matching versions untouched by default for fast, strictly idempotent runs, and expose an opt-in boolean `nodejs_upgrade_versions` (default `false`) to check upstream and install newer matching releases on demand.
- Q: How should system-wide shell initialization load the `nvm` command for all users across login and interactive non-login shells? (FR-006) → A: Deploy `/etc/profile.d/nvm.sh` and add a guarded source block to global interactive non-login rc files (`/etc/bash.bashrc` and `/etc/zsh/zshrc` on Debian, `/etc/bashrc` and `/etc/zshrc` on RedHat, when present) by default (`nodejs_configure_interactive_shells: true`), sourcing `nvm.sh` normally (without `--no-use`) so `nvm current` immediately reports the active default version.
- Q: When multiple Node.js versions are installed via `nodejs_versions`, which Node.js environment(s) should `nodejs_global_packages` and `nodejs_enable_corepack` apply to? (FR-009, FR-010) → A: Apply `nodejs_global_packages` and `nodejs_enable_corepack` to the active `nodejs_default_version` environment only (aligned 1-to-1 with `/usr/local/bin` symlinks).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Install NVM and Node.js with System-Wide Command Availability for All Users (Priority: P1)

Infrastructure operators need to install Node Version Manager (NVM) and a default Node.js runtime on supported `Debian`-family and `RedHat`-family Linux hosts such that `node`, `npm`, `npx`, and `nvm` are immediately available to `root` and every non-root user—not just the installing account—across both interactive login shells and non-interactive execution contexts (such as remote non-login SSH commands, `sudo`, scheduled jobs, and background services).

**Why this priority**: Installing NVM into a shared system location, provisioning the default Node.js runtime, and exposing its commands to all users in every shell context is the core requirement and delivers an immediately usable multi-user Node.js environment.

**Independent Test**: Can be fully tested by applying the `nodejs` role with default settings to a clean supported Linux host, verifying that both `root` and a newly created unprivileged standard user can run `node -v`, `npm -v`, and `npx -v` in non-interactive shells and `nvm --version`, `nvm current`, and `nvm ls` in interactive login shells without permission errors, and confirming that a second consecutive run produces zero changes.

**Acceptance Scenarios**:

1. **Given** a clean supported Linux host (`Debian`-family or `RedHat`-family), **When** the operator applies the `nodejs` role with default settings, **Then** OS prerequisites are installed, NVM is installed into the shared system directory (`nodejs_nvm_dir`, default `/usr/local/nvm`) with world-readable and traversable permissions, the configured default Node.js version (`nodejs_default_version`, default `"24"`) is installed and set as NVM's default alias, system-wide shell initialization exposes `NVM_DIR` and the `nvm` command to all login shells, and managed symlinks in the standard system binary directory (`nodejs_symlink_dir`, default `/usr/local/bin`) expose `node`, `npm`, and `npx` on the default `PATH` for all users.
2. **Given** a host provisioned by the `nodejs` role and an unprivileged non-root local user, **When** that user runs `node -v`, `npm -v`, and `npx -v` in a non-login / non-interactive shell (including under `sudo` or a minimal default `PATH`), **Then** all commands resolve to the active NVM-managed default Node.js runtime and execute successfully.
3. **Given** a host provisioned by the `nodejs` role and an unprivileged non-root local user, **When** that user starts an interactive login shell and runs `nvm --version`, `nvm ls`, and `nvm current`, **Then** `NVM_DIR` is automatically set to the shared NVM directory and all read-only NVM commands succeed without requiring per-user dotfiles.
4. **Given** an already provisioned host, **When** the operator re-runs the role with identical variables, **Then** NVM is not re-downloaded, installed Node.js versions are not reinstalled, shell profile scripts and symlinks remain unmodified, and the run completes with zero changes.

---

### User Story 2 - Manage Multiple Node.js Versions and System Default Switching (Priority: P2)

Platform and application engineers running multiple JavaScript or TypeScript workloads, build agents, or migration stages on the same Linux host need to install multiple Node.js versions concurrently (`nodejs_versions`), designate which version serves as the system-wide default (`nodejs_default_version`), switch the system-wide default cleanly by changing configuration, and remove retired Node.js versions (`nodejs_absent_versions`) without disrupting active runtimes.

**Why this priority**: Managing multiple concurrent Node.js versions and cleanly switching defaults is the primary reason operators choose NVM over single-version OS packages.

**Independent Test**: Can be independently tested by provisioning a host with two Node.js versions (for example, `["22", "24"]`) and default `"24"`, verifying both versions are installed and any non-root user can switch to `"22"` in an interactive login shell via `nvm use 22`, then changing `nodejs_default_version` to `"22"`, re-applying the role, confirming system-wide `node -v` updates to `22.x` for all users, and finally removing `"24"` via `nodejs_absent_versions` and verifying it is uninstalled cleanly.

**Acceptance Scenarios**:

1. **Given** a supported Linux host configured with multiple entries in `nodejs_versions` (such as major versions, exact semantic versions, or NVM LTS aliases) and a designated `nodejs_default_version`, **When** the role converges, **Then** all specified versions are installed under the shared NVM directory, the designated default version is active system-wide for all users, and any user in an interactive login shell can switch their session to another pre-installed version using `nvm use <version>`.
2. **Given** a host with multiple installed Node.js versions, **When** the operator changes `nodejs_default_version` to another version and re-applies the role, **Then** NVM's `default` alias and all managed system-wide binary symlinks update to the newly selected default version for all users, and a subsequent run with unchanged variables produces zero changes.
3. **Given** a host with a retired non-default Node.js version listed in `nodejs_absent_versions`, **When** the role converges, **Then** the retired version is uninstalled cleanly while the active default version and all other configured versions remain intact.

---

### User Story 3 - Manage Global Packages and Optional Corepack Support for All Users (Priority: P3)

Developers and operations teams frequently require global Node.js command-line tools (such as process managers, alternative package managers, or build tools) or Corepack-managed package managers (`yarn`, `pnpm`) to be available across all users on the host. Operators need to declare global npm packages (`nodejs_global_packages`) and optionally enable Corepack (`nodejs_enable_corepack`) so those executables are installed in the default Node.js environment and exposed system-wide alongside `node`, `npm`, and `npx`.

**Why this priority**: Production and CI servers commonly rely on global Node.js CLI utilities and package managers; exposing their binaries system-wide ensures non-root service accounts and build users can invoke them without manual `PATH` adjustments.

**Independent Test**: Can be independently tested by configuring `nodejs_global_packages` with a sample package (including version pinning and removal via `state: absent`) and toggling `nodejs_enable_corepack: true`, verifying that installed CLI binaries and Corepack shims are executable by both `root` and non-root users in non-interactive shells, that removing a package cleans up its managed symlink, and that repeated runs produce zero changes.

**Acceptance Scenarios**:

1. **Given** entries declared in `nodejs_global_packages` (supporting package name, optional version, and `present`/`absent` state), **When** the role converges, **Then** each package marked `present` is installed globally in the default Node.js environment and its executable binaries are exposed in `nodejs_symlink_dir` so all users can invoke them in interactive and non-interactive shells.
2. **Given** a previously installed global package later marked `state: "absent"` in `nodejs_global_packages`, **When** the role converges, **Then** the package is uninstalled from the default Node.js environment and any managed symlinks pointing exclusively to its removed binaries are cleaned up without disturbing unrelated binaries in `nodejs_symlink_dir`.
3. **Given** `nodejs_enable_corepack: true`, **When** the role converges, **Then** Corepack is available (installed via npm if not bundled with the selected Node.js release) and enabled for the active default Node.js version, and Corepack-provided binaries are exposed in `nodejs_symlink_dir` for all users.

---

### User Story 4 - Configure Shared Directory Permissions and Custom Download Mirror Settings (Priority: P4)

Security-conscious operators need the shared NVM installation directory locked down as read-only for unprivileged users by default so regular users cannot tamper with system-wide runtimes, while operators managing shared development or CI machines need an optional opt-in to grant write permissions to a designated Unix group (`nodejs_nvm_group`, `nodejs_nvm_group_writable`) and to point NVM at an internal or regional Node.js binary mirror (`nodejs_nvm_node_mirror`) or custom npm registry (`nodejs_npm_registry`).

**Why this priority**: Secure-by-default permissions protect production servers against unauthorized runtime modification, while group-writable mode and custom mirrors support enterprise networks and shared developer environments.

**Independent Test**: Can be independently tested by verifying that with default ownership settings a non-root user cannot write into `nodejs_nvm_dir`, then testing with a custom group and `nodejs_nvm_group_writable: true` to confirm group members have write permissions, and verifying that setting `nodejs_nvm_node_mirror` or `nodejs_npm_registry` persists the configured environment/settings cleanly.

**Acceptance Scenarios**:

1. **Given** default permission settings (`nodejs_nvm_owner: "root"`, `nodejs_nvm_group: "root"`, `nodejs_nvm_group_writable: false`), **When** an unprivileged user attempts to create or modify files inside `nodejs_nvm_dir`, **Then** the operating system denies the write while allowing read and execution of all installed Node.js binaries and read-only NVM commands (`nvm ls`, `nvm current`, `nvm use`).
2. **Given** an existing system group assigned to `nodejs_nvm_group` with `nodejs_nvm_group_writable: true`, **When** the role converges, **Then** `nodejs_nvm_dir` is owned by `nodejs_nvm_owner:nodejs_nvm_group` with group-writable permissions (including setgid on directories so newly created files inherit the group).
3. **Given** a custom `nodejs_nvm_node_mirror` URL or `nodejs_npm_registry` URL, **When** the role converges, **Then** NVM downloads Node.js binaries from the configured mirror, persists `NVM_NODEJS_ORG_MIRROR` in the system-wide profile script, and configures the global npm registry accordingly.

---

### Edge Cases

- **Unsupported operating system family**: When executed on an OS family outside `Debian` and `RedHat`, the role fails immediately during pre-flight validation with a clear error message before installing packages or modifying files.
- **Non-interactive shells, `sudo`, `cron`, and `systemd`**: System-wide profile scripts (`/etc/profile.d/`) are only loaded by login shells and are ignored by non-interactive SSH executions, `sudo` (`secure_path`), `cron`, and `systemd` services. Exposing `node`, `npm`, `npx`, `corepack`, and global package executables via managed symlinks in `nodejs_symlink_dir` (default `/usr/local/bin`) guarantees system-wide availability across all execution contexts.
- **Default version omitted from `nodejs_versions`**: When an operator overrides `nodejs_default_version` (for example, to `"22"`) without also adding `"22"` to `nodejs_versions`, the role automatically ensures `nodejs_default_version` is included in the versions to install so the host never ends up with a missing or broken default runtime.
- **Active default version listed in `nodejs_absent_versions`**: When `nodejs_default_version` matches an entry in `nodejs_absent_versions`, pre-flight validation fails fast with an actionable error message rather than uninstalling the active system default.
- **Version specifier normalization and idempotency**: Operators may pass versions with or without a leading `v` (`"22.14.0"` or `"v22.14.0"`), as major-only numbers (`"24"`), or as NVM aliases (`"lts/*"`, `"lts/krypton"`). When `nodejs_upgrade_versions` is `false` (default), repeated runs treat any specifier already satisfied by a locally installed version as present without querying upstream or reinstalling; when `nodejs_upgrade_versions` is `true`, the role checks upstream and installs newer matching minor/patch releases when available.
- **Switching default version or removing global packages with stale symlinks**: When `nodejs_default_version` changes or a global package is removed, stale symlinks previously pointing into `nodejs_nvm_dir` are updated or pruned automatically, while unmanaged files or symlinks in `nodejs_symlink_dir` (not pointing into `nodejs_nvm_dir`) are never deleted or silently overwritten unless explicitly allowed (`nodejs_force_symlinks: true`).
- **Pre-existing non-NVM `node` binary in `nodejs_symlink_dir`**: If a regular file or foreign symlink already exists at `/usr/local/bin/node` (or another managed executable name) and does not point inside `nodejs_nvm_dir`, the role fails safely by default (`nodejs_force_symlinks: false`) rather than silently destroying an unmanaged binary; setting `nodejs_force_symlinks: true` explicitly allows replacement.
- **Upgrading NVM in place**: When NVM is already installed at `nodejs_nvm_dir` and `nodejs_nvm_version` is updated to a newer release, NVM is upgraded in place while preserving all previously installed Node.js versions under `nodejs_nvm_dir`.
- **Corepack availability across Node.js major versions**: Starting with Node.js 25 (including Node.js 26 Active LTS), Corepack is no longer bundled in the upstream Node.js distribution. When `nodejs_enable_corepack: true` is configured on a Node.js release that does not bundle `corepack`, the role installs the `corepack` package globally via npm before enabling it.
- **Minimal container or cloud images lacking download or archive prerequisites**: Minimal `Debian`-family and `RedHat`-family hosts may lack standard download, TLS certificate, archive extraction, or repository transfer utilities required by NVM to fetch and unpack Node.js binaries. The role installs OS-family-appropriate prerequisites before installing NVM or Node.js.
- **Interactive non-login shells (e.g., local terminal emulators or `bash -i`)**: In addition to `/etc/profile.d/` for POSIX login shells, optional global interactive shell integration (`nodejs_configure_interactive_shells`, default `true`) ensures interactive non-login `bash` (and `zsh` if present) sessions also load `NVM_DIR` and `nvm` for all users without overwriting user dotfiles.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The role MUST validate at the beginning of execution that the target host belongs to a supported OS family (`Debian` or `RedHat`) and validate input variables before modifying packages or files, including:
  - Non-empty `nodejs_nvm_version`, `nodejs_nvm_dir` (must be an absolute path), `nodejs_symlink_dir` (must be an absolute path), and `nodejs_default_version`;
  - `nodejs_versions` and `nodejs_absent_versions` are lists of non-empty strings, and entries in `nodejs_absent_versions` do not conflict with `nodejs_default_version` or `nodejs_versions`;
  - `nodejs_global_packages` entries are valid non-empty strings (treated as `state: "present"`) or mappings containing a non-empty `name`, optional `state` (`"present"` or `"absent"`, defaulting to `"present"`), and optional `version`;
  - Boolean flags (`nodejs_upgrade_versions`, `nodejs_manage_symlinks`, `nodejs_force_symlinks`, `nodejs_configure_profile`, `nodejs_configure_interactive_shells`, `nodejs_enable_corepack`, `nodejs_nvm_group_writable`) are valid booleans.
- **FR-002**: The role MUST install required OS prerequisites (such as archive, transfer, certificate, and VCS utilities) using OS-family-isolated package lists (`Debian` and `RedHat`) without hardcoding OS-specific package names in shared tasks.
- **FR-003**: The role MUST install and maintain NVM at the configured release (`nodejs_nvm_version`, default `"v0.42.0"`) inside the shared directory `nodejs_nvm_dir` (default `"/usr/local/nvm"`) without modifying `/root/.bashrc` or individual user dotfiles, preserving existing installed Node.js runtimes across upgrades and producing zero changes when the target NVM version is already installed.
- **FR-004**: The role MUST manage permissions on `nodejs_nvm_dir` so all users can read and traverse NVM and installed Node.js runtimes (default owner `root`, group `root`, read-only for non-root users), and when `nodejs_nvm_group_writable` is `true`, grant group write permissions with setgid directory inheritance for `nodejs_nvm_group`.
- **FR-005**: The role MUST ensure every Node.js version in the union of `nodejs_versions` and `[nodejs_default_version]` is installed inside `nodejs_nvm_dir` (keeping already-installed matching versions untouched when `nodejs_upgrade_versions` is `false`, and querying upstream to install newer matching minor/patch releases when `nodejs_upgrade_versions` is `true`), set NVM's `default` alias to the resolved `nodejs_default_version`, maintain a stable current-runtime pointer inside `nodejs_nvm_dir`, and uninstall any non-default versions listed in `nodejs_absent_versions`.
- **FR-006**: When `nodejs_configure_profile` is `true` (default), the role MUST deploy a system-wide shell profile initialization script (`nodejs_profile_script_path`, default `/etc/profile.d/nvm.sh`) that exports `NVM_DIR` (and `NVM_NODEJS_ORG_MIRROR` when `nodejs_nvm_node_mirror` is configured), sources `nvm.sh` normally (without `--no-use`, so `nvm current` immediately reflects the active default runtime) for all login shells, and loads NVM shell completion when supported; when `nodejs_configure_interactive_shells` is `true` (default), the role MUST also add an idempotent guarded source block to OS-family global interactive non-login shell rc files (bash rc and zsh rc when zsh is installed) so interactive non-login sessions load the same initialization without touching user dotfiles. When either flag is `false`, the corresponding shell configuration is skipped.
- **FR-007**: When `nodejs_manage_symlinks` is `true` (default), the role MUST create and maintain system-wide symlinks in `nodejs_symlink_dir` (default `"/usr/local/bin"`) for `node`, `npm`, `npx`, and all executables present in the active default Node.js version's binary directory (including `corepack`, Corepack shims, and binaries installed by `nodejs_global_packages`), ensuring commands are available to all users in non-interactive shells, `sudo`, `cron`, and `systemd`.
- **FR-008**: When updating symlinks in `nodejs_symlink_dir` (for example, after switching `nodejs_default_version` or removing a global package), the role MUST prune stale symlinks whose targets point inside `nodejs_nvm_dir` to binaries that no longer exist in the active default Node.js version, MUST NOT remove or modify unrelated files or symlinks outside `nodejs_nvm_dir`, and MUST refuse to overwrite a pre-existing unmanaged file unless `nodejs_force_symlinks` is `true`.
- **FR-009**: The role MUST idempotently install, update (when pinned version changes), or remove global npm packages declared in `nodejs_global_packages` within the active default Node.js environment, and synchronize their executable symlinks into `nodejs_symlink_dir`.
- **FR-010**: When `nodejs_enable_corepack` is `true` (default `false`), the role MUST ensure Corepack is available in the active default Node.js environment (installing the `corepack` global package if not bundled with that Node.js version), enable Corepack shims, and expose the resulting executables in `nodejs_symlink_dir` for all users.
- **FR-011**: When `nodejs_nvm_node_mirror` is non-empty, the role MUST use it during Node.js downloads and export `NVM_NODEJS_ORG_MIRROR` in the system-wide profile script; when `nodejs_npm_registry` is non-empty, the role MUST configure the global npm registry for the default Node.js environment.
- **FR-012**: The role MUST expose user-tunable, `nodejs_`-prefixed variables with clear defaults and comments, including at minimum:
  - `nodejs_nvm_version` (default `"v0.42.0"`)
  - `nodejs_nvm_dir` (default `"/usr/local/nvm"`)
  - `nodejs_nvm_repo_url` (default `"https://github.com/nvm-sh/nvm.git"`)
  - `nodejs_nvm_owner` (default `"root"`)
  - `nodejs_nvm_group` (default `"root"`)
  - `nodejs_nvm_group_writable` (boolean, default `false`)
  - `nodejs_nvm_node_mirror` (default `""`)
  - `nodejs_versions` (list of Node.js version specifiers to install, default `["24"]`)
  - `nodejs_default_version` (Node.js version specifier set as system-wide default, default `"24"`)
  - `nodejs_upgrade_versions` (boolean to check upstream and install newer matching minor/patch releases for already-installed major/alias specifiers, default `false`)
  - `nodejs_absent_versions` (list of Node.js version specifiers to uninstall, default `[]`)
  - `nodejs_global_packages` (list of package names or `{name, version, state}` dicts, default `[]`)
  - `nodejs_enable_corepack` (boolean, default `false`)
  - `nodejs_npm_registry` (default `""`)
  - `nodejs_manage_symlinks` (boolean, default `true`)
  - `nodejs_symlink_dir` (default `"/usr/local/bin"`)
  - `nodejs_force_symlinks` (boolean, default `false`)
  - `nodejs_configure_profile` (boolean, default `true`)
  - `nodejs_configure_interactive_shells` (boolean, default `true`)
  - `nodejs_profile_script_path` (default `"/etc/profile.d/nvm.sh"`)
- **FR-013**: All tasks MUST be strictly idempotent across repeated consecutive runs, follow the collection's lint, documentation, and CI registration standards, and pass verification across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`).

### Key Entities

- **Shared NVM Installation**: The system-wide Node Version Manager installation located at `nodejs_nvm_dir`, characterized by its release version, ownership/group permissions, installed Node.js runtimes, `default` alias, and optional custom download mirror.
- **Managed Node.js Runtime**: A specific Node.js version installed under the shared NVM directory (identified by semantic version or NVM alias), including its bundled `node`, `npm`, and `npx` binaries and its per-version global package tree.
- **System-Wide Command Exposure**: The dual exposure layer consisting of (a) global shell initialization (`/etc/profile.d/nvm.sh` and optional interactive shell hooks) that loads `NVM_DIR` and the `nvm` shell function for all users, and (b) managed symlinks in `nodejs_symlink_dir` (`/usr/local/bin`) that make default Node.js and global package executables available in non-interactive shells, `sudo`, `cron`, and services.
- **Global Package Entry (`nodejs_global_packages` item)**: A declaratively managed global npm package associated with the default Node.js runtime, characterized by package `name`, optional `version`, desired `state` (`present` or `absent`), and exposed CLI executables.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Operators can provision NVM and Node.js across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`) in a single automated execution with zero manual post-install steps.
- **SC-002**: 100% of tested user accounts (both `root` and newly created unprivileged non-root users) can execute `node -v`, `npm -v`, and `npx -v` in non-interactive shells (and `sudo`) as well as `nvm --version`, `nvm ls`, and `nvm current` in interactive login shells, reporting the configured default Node.js version with zero permission errors.
- **SC-003**: When multiple Node.js versions are configured, 100% of declared versions are available via `nvm use <version>` for any user in an interactive shell, changing `nodejs_default_version` updates the system-wide default for 100% of users on the next convergence, and 100% of versions listed in `nodejs_absent_versions` are removed cleanly.
- **SC-004**: 100% of global packages declared as present (and Corepack shims when enabled) are executable by both `root` and unprivileged non-root users in non-interactive shells, and 100% of removed packages have their stale managed symlinks cleaned up without affecting any unmanaged binaries in `nodejs_symlink_dir`.
- **SC-005**: Running the role a second consecutive time with identical variables produces 0 changed tasks across all 8 supported Linux distributions.
- **SC-006**: 100% of invalid or unsafe inputs (such as unsupported OS families, conflicting default and absent versions, relative installation paths, or unmanaged conflicting binaries when force-overwrite is disabled) are rejected during pre-flight or safety checks before altering active system binaries, and all repository lint and multi-distribution verification checks pass with zero errors.

## Assumptions

- Target hosts run 64-bit `Debian`-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) or `RedHat`-family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`, AlmaLinux, RHEL) Linux with superuser privileges and outbound network access to GitHub (for NVM) and `nodejs.org` / `registry.npmjs.org` (or configured custom mirrors/registries).
- All 8 target distributions provide `glibc >= 2.28`, which satisfies the runtime baseline for official prebuilt Node.js 22, 24, and 26 LTS binaries so source compilation is not required by default.
- The role is named `nodejs` (residing under `roles/nodejs/` with all variables prefixed `nodejs_`), consistent with other runtime roles in this collection such as `php` and `frankenphp`.
- The default NVM installation directory is `/usr/local/nvm` and the default system-wide symlink directory is `/usr/local/bin`, because `/usr/local/bin` is on the standard `PATH` and `sudo` `secure_path` across both Debian-family and RedHat-family Linux distributions and takes precedence over distribution-packaged `/usr/bin` binaries without removing OS packages.
- By default, `nodejs_nvm_dir` is owned by `root:root` and read-only (`0755` for directories, world-readable files) to non-root users; unprivileged users can run all installed Node.js versions and switch sessions via `nvm use`, while installing new Node.js versions or global packages remains an administrative action unless the operator explicitly enables `nodejs_nvm_group_writable: true` for a designated Unix group.
- `nodejs_global_packages` and `nodejs_enable_corepack` apply to the active `nodejs_default_version` environment in v1; per-version global package matrices, building Node.js from source on unsupported architectures, and managing Node.js application processes or systemd units (such as PM2 services) are out of scope for v1.
