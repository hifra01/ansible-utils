# Data Model: Node.js via NVM Role (`nodejs`)

**Feature Branch**: `016-nodejs-nvm-role`
**Date**: 2026-12-31
**Spec**: [spec.md](spec.md)

## Entities & Schemas

### 1. Shared NVM Installation

Represents the system-wide NVM checkout and runtime root on a target Linux host.

| Field / Variable | Type | Default | Constraints & Validation |
|---|---|---|---|
| `nodejs_nvm_version` | string | `"v0.42.0"` | Non-empty Git tag or ref in `nodejs_nvm_repo_url` |
| `nodejs_nvm_dir` | string (path) | `"/usr/local/nvm"` | Absolute path starting with `/`, non-empty |
| `nodejs_nvm_repo_url` | string (URL) | `"https://github.com/nvm-sh/nvm.git"` | Non-empty Git repository URL |
| `nodejs_nvm_owner` | string | `"root"` | Existing system user |
| `nodejs_nvm_group` | string | `"root"` | Existing system group |
| `nodejs_nvm_group_writable` | boolean | `false` | `false` → `0755` dirs / world-readable files; `true` → `2775` (setgid) dirs / `g+w` files |
| `nodejs_nvm_node_mirror` | string (URL) | `""` | Optional Node.js binary mirror URL exported as `NVM_NODEJS_ORG_MIRROR` |

**Derived filesystem paths**:
- `{{ nodejs_nvm_dir }}/nvm.sh` — NVM shell loader script
- `{{ nodejs_nvm_dir }}/bash_completion` — NVM Bash completion script
- `{{ nodejs_nvm_dir }}/versions/node/<vX.Y.Z>/bin/` — Per-version executables
- `{{ nodejs_nvm_dir }}/alias/default` — NVM default version alias file
- `{{ nodejs_nvm_dir }}/current` — Managed symlink pointing to `{{ nodejs_nvm_dir }}/versions/node/<resolved_default>`

---

### 2. Managed Node.js Runtime Set

Represents the desired and retired Node.js versions managed under `nodejs_nvm_dir`.

| Field / Variable | Type | Default | Constraints & Validation |
|---|---|---|---|
| `nodejs_versions` | list[string] | `["24"]` | List of non-empty NVM version specifiers (`"24"`, `"22.14.0"`, `"v24.0.0"`, `"lts/*"`, `"lts/krypton"`) |
| `nodejs_default_version` | string | `"24"` | Non-empty NVM version specifier; automatically merged into the install set if omitted from `nodejs_versions` |
| `nodejs_upgrade_versions` | boolean | `false` | When `false`, existing local matches are untouched; when `true`, upstream is queried for newer minor/patch releases |
| `nodejs_absent_versions` | list[string] | `[]` | List of non-empty NVM version specifiers to uninstall; MUST NOT conflict with `nodejs_default_version` or `nodejs_versions` (both pre-flight string check and resolved-version guard) |

**State Transitions**:
1. `Absent` → `Installed`: Specifier not satisfied locally (`nvm version <spec>` returns `N/A`) → `nvm install <spec>`.
2. `Installed` → `Upgraded`: `nodejs_upgrade_versions: true` and `nvm version-remote <spec> != nvm version <spec>` → `nvm install <spec>`.
3. `Installed` → `Default Active`: `nvm alias default <resolved>` + `{{ nodejs_nvm_dir }}/current` symlink updated + `{{ nodejs_symlink_dir }}` symlinks synchronized.
4. `Installed (Non-Default)` → `Absent`: Listed in `nodejs_absent_versions` and resolved version `!= _nodejs_resolved_default` → `nvm uninstall <resolved>`.

---

### 3. Global Package Entry (`nodejs_global_packages` item) & Corepack

Represents a declaratively managed global npm package in the active `nodejs_default_version` environment.

| Field | Type | Required | Default | Constraints & Validation |
|---|---|---|---|---|
| `name` | string | Yes | — | Non-empty npm package name (supports scoped packages like `@angular/cli`); bare string entries normalize to `{name: "<str>", version: "", state: "present"}` |
| `version` | string | No | `""` | Optional exact/range version specifier (e.g., `"7.6.3"`). When omitted and package is already installed, keeps installed version for idempotency |
| `state` | string | No | `"present"` | Must be `"present"` or `"absent"` |

**Related Environment Variables**:
- `nodejs_enable_corepack` (boolean, default `false`): Ensures `corepack` is installed (via npm if not bundled on Node 25+) and enabled in `{{ nodejs_nvm_dir }}/current/bin`.
- `nodejs_npm_registry` (string, default `""`): Optional custom global npm registry URL applied to the default Node.js runtime.

---

### 4. System-Wide Command Exposure

Represents how Node.js and NVM commands are exposed to all local users across shell and non-shell contexts.

| Field / Variable | Type | Default | Constraints & Validation |
|---|---|---|---|
| `nodejs_manage_symlinks` | boolean | `true` | Enables/disables managed symlinks in `nodejs_symlink_dir` |
| `nodejs_symlink_dir` | string (path) | `"/usr/local/bin"` | Absolute path starting with `/`, non-empty |
| `nodejs_force_symlinks` | boolean | `false` | When `false`, fails before overwriting pre-existing unmanaged files/symlinks outside `nodejs_nvm_dir`; when `true`, replaces them |
| `nodejs_configure_profile` | boolean | `true` | Enables/disables deploying `nodejs_profile_script_path` |
| `nodejs_profile_script_path` | string (path) | `"/etc/profile.d/nvm.sh"` | Absolute path starting with `/`, non-empty |
| `nodejs_configure_interactive_shells` | boolean | `true` | Enables/disables guarded source blocks in OS global interactive rc files (`/etc/bash.bashrc` or `/etc/bashrc`, plus `/etc/zsh/zshrc` or `/etc/zshrc` when present) |

**Symlink Lifecycle Rules**:
- **Managed ownership boundary**: A symlink in `nodejs_symlink_dir` is considered managed by this role if and only if its link target starts with `{{ nodejs_nvm_dir }}/`.
- **Create / Update**: Every executable in `{{ nodejs_nvm_dir }}/current/bin/` gets a symlink `{{ nodejs_symlink_dir }}/<name> -> {{ nodejs_nvm_dir }}/current/bin/<name>`.
- **Conflict protection**: If `{{ nodejs_symlink_dir }}/<name>` exists as a regular file or symlink pointing outside `{{ nodejs_nvm_dir }}/`, fail fast unless `nodejs_force_symlinks: true`.
- **Stale cleanup**: Any symlink in `{{ nodejs_symlink_dir }}` pointing inside `{{ nodejs_nvm_dir }}/` whose basename is no longer present in `{{ nodejs_nvm_dir }}/current/bin/` is removed.

---

### 5. OS-Family Variables (`vars/Debian.yml` & `vars/RedHat.yml`)

| Variable | `Debian` Value | `RedHat` Value |
|---|---|---|
| `nodejs_prerequisite_packages` | `[ca-certificates, curl, git, gzip, tar, xz-utils]` | `[ca-certificates, git, gzip, tar, xz]` (+ `curl` only if `/usr/bin/curl` is absent) |
| `nodejs_global_bashrc_path` | `"/etc/bash.bashrc"` | `"/etc/bashrc"` |
| `nodejs_global_zshrc_path` | `"/etc/zsh/zshrc"` | `"/etc/zshrc"` |
