# `hifra01.utils.nodejs`

Install Node.js via a shared system-wide [NVM](https://github.com/nvm-sh/nvm) installation so `node`, `npm`, `npx`, `nvm`, global package CLI tools, and optional Corepack shims are available to all users across interactive and non-interactive contexts.

## Features

- Installs NVM into a shared directory (`/usr/local/nvm`) using Git (safe in-place upgrades preserve installed Node.js runtimes and aliases without touching user dotfiles).
- Exposes `node`, `npm`, `npx`, Corepack shims, and global npm package executables via managed symlinks in `/usr/local/bin` (works in non-interactive SSH commands, `sudo`, `cron`, and `systemd`).
- Configures `/etc/profile.d/nvm.sh` and guarded global interactive shell rc blocks (`/etc/bash.bashrc` / `/etc/bashrc`, plus `/etc/zsh/zshrc` / `/etc/zshrc` when installed) so every user can run `nvm` and independently switch between pre-installed Node.js versions using `nvm use <version>`.
- Supports multiple concurrent versions (`nodejs_versions`), deterministic pinned default (`nodejs_default_version: "24"`), opt-in patch upgrades (`nodejs_upgrade_versions`), and safe removal of retired versions (`nodejs_absent_versions`).
- Supports declarative global npm packages (`nodejs_global_packages`), custom npm registry (`nodejs_npm_registry`), custom Node.js binary mirror (`nodejs_nvm_node_mirror`), and optional Corepack enablement (including automatic `npm install -g corepack` fallback on Node.js 25+).
- Locks down `/usr/local/nvm` as read-only for non-root users by default (`root:root`, `0755`), with optional group-writable setgid mode (`nodejs_nvm_group_writable: true`).
- Refuses to overwrite pre-existing unmanaged binaries in `/usr/local/bin` unless `nodejs_force_symlinks: true`, and prunes stale managed symlinks automatically.

## Supported Platforms

- **Debian family**: Ubuntu 22.04, 24.04, 26.04; Debian 12, 13
- **RedHat family**: Rocky Linux / AlmaLinux / RHEL 8, 9, 10

## Requirements

- `ansible-core >= 2.21.0`
- Outbound network access to GitHub (for NVM) and `nodejs.org` / `registry.npmjs.org` (or configured custom mirrors/registries).

## Role Variables

| Variable | Default | Description |
| --- | --- | --- |
| `nodejs_nvm_version` | `"v0.42.0"` | NVM Git release tag or ref to install or upgrade to |
| `nodejs_nvm_dir` | `"/usr/local/nvm"` | Shared installation directory for NVM and Node.js runtimes |
| `nodejs_nvm_repo_url` | `"https://github.com/nvm-sh/nvm.git"` | Git repository URL for NVM |
| `nodejs_nvm_owner` | `"root"` | Owner user for `nodejs_nvm_dir` |
| `nodejs_nvm_group` | `"root"` | Owner group for `nodejs_nvm_dir` |
| `nodejs_nvm_group_writable` | `false` | Grant group write + setgid (`2775`/`g+w`) on `nodejs_nvm_dir` |
| `nodejs_nvm_node_mirror` | `""` | Optional Node.js binary mirror URL (`NVM_NODEJS_ORG_MIRROR`) |
| `nodejs_versions` | `["24"]` | List of Node.js version specifiers or NVM aliases to install |
| `nodejs_default_version` | `"24"` | Node.js version specifier or alias set as system-wide default |
| `nodejs_upgrade_versions` | `false` | Query upstream and install newer matching minor/patch releases |
| `nodejs_absent_versions` | `[]` | Non-default Node.js versions to uninstall |
| `nodejs_global_packages` | `[]` | Global npm packages for the default runtime (`"pkg"` or `{name, version, state}`) |
| `nodejs_enable_corepack` | `false` | Ensure Corepack is installed (if unbundled) and enabled for the default runtime |
| `nodejs_npm_registry` | `""` | Optional custom global npm registry URL |
| `nodejs_manage_symlinks` | `true` | Manage symlinks in `nodejs_symlink_dir` for default runtime executables |
| `nodejs_symlink_dir` | `"/usr/local/bin"` | Directory for managed system-wide symlinks |
| `nodejs_force_symlinks` | `false` | Allow overwriting pre-existing unmanaged files/symlinks in `nodejs_symlink_dir` |
| `nodejs_configure_profile` | `true` | Deploy `nodejs_profile_script_path` for login shells |
| `nodejs_configure_interactive_shells` | `true` | Add guarded loader block to global interactive bash/zsh rc files |
| `nodejs_profile_script_path` | `"/etc/profile.d/nvm.sh"` | Path to the system-wide NVM profile script |

## Multi-User Behavior

- Every user gets `nodejs_default_version` by default across login shells, interactive non-login shells, non-interactive SSH commands, `sudo`, `cron`, and `systemd`.
- Any unprivileged user can switch to another pre-installed version from `nodejs_versions` in their own shell session using `nvm use 22` without affecting other users or the system-wide default.
- Users wanting a different persistent version per account or project can add `nvm use 22` to their own `~/.bashrc` or use a project `.nvmrc`.
- Under default read-only permissions, unprivileged users cannot run `nvm install` or `nvm alias default`. Enable `nodejs_nvm_group` and `nodejs_nvm_group_writable: true` if you want a trusted group to manage shared versions.
- On RHEL/Rocky Linux 8, 9, and 10, the default `sudo` `secure_path` excludes `/usr/local/bin`. Invoke commands via `sudo env PATH=/usr/local/bin:$PATH node` or set `nodejs_symlink_dir` / update `sudoers` `secure_path` if passwordless `sudo node` without a full path is required.

## Example Playbook

```yaml
---
- name: Install Node.js via shared NVM for all users
  hosts: all
  become: true
  roles:
    - role: hifra01.utils.nodejs
      vars:
        nodejs_versions:
          - "22"
          - "24"
        nodejs_default_version: "24"
        nodejs_global_packages:
          - name: pm2
            state: present
          - name: typescript
            version: "5.8.3"
            state: present
        nodejs_enable_corepack: true
```

## License

MIT
