# Role Interface Contract: `hifra01.utils.nodejs`

**Feature Branch**: `016-nodejs-nvm-role`
**Date**: 2026-12-31
**Spec**: [spec.md](spec.md)

## Role Invocation Contract

```yaml
- name: Provision Node.js via NVM for all users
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

## Public Input Variables (`defaults/main.yml`)

| Variable | Type | Default | Description |
|---|---|---|---|
| `nodejs_nvm_version` | `string` | `"v0.42.0"` | NVM Git release tag to install or upgrade to |
| `nodejs_nvm_dir` | `string` | `"/usr/local/nvm"` | Shared installation directory for NVM and installed Node.js runtimes |
| `nodejs_nvm_repo_url` | `string` | `"https://github.com/nvm-sh/nvm.git"` | Git repository URL for NVM |
| `nodejs_nvm_owner` | `string` | `"root"` | Owner user for `nodejs_nvm_dir` |
| `nodejs_nvm_group` | `string` | `"root"` | Owner group for `nodejs_nvm_dir` |
| `nodejs_nvm_group_writable` | `bool` | `false` | Grant group write + setgid (`2775`/`g+w`) on `nodejs_nvm_dir` |
| `nodejs_nvm_node_mirror` | `string` | `""` | Optional Node.js binary mirror URL (`NVM_NODEJS_ORG_MIRROR`) |
| `nodejs_versions` | `list[string]` | `["24"]` | Node.js versions or NVM aliases to install |
| `nodejs_default_version` | `string` | `"24"` | Node.js version or NVM alias set as system-wide default |
| `nodejs_upgrade_versions` | `bool` | `false` | Query upstream and install newer matching minor/patch releases for already-installed specifiers |
| `nodejs_absent_versions` | `list[string]` | `[]` | Non-default Node.js versions to uninstall |
| `nodejs_global_packages` | `list[str\|dict]` | `[]` | Global npm packages for the default Node.js version (`"pkg"` or `{name, version, state}`) |
| `nodejs_enable_corepack` | `bool` | `false` | Ensure Corepack is installed (if unbundled) and enabled for the default Node.js version |
| `nodejs_npm_registry` | `string` | `""` | Optional custom global npm registry URL for the default Node.js version |
| `nodejs_manage_symlinks` | `bool` | `true` | Manage system-wide symlinks for default Node.js and global package executables |
| `nodejs_symlink_dir` | `string` | `"/usr/local/bin"` | Directory where managed symlinks are created and pruned |
| `nodejs_force_symlinks` | `bool` | `false` | Allow replacing pre-existing unmanaged files/symlinks in `nodejs_symlink_dir` |
| `nodejs_configure_profile` | `bool` | `true` | Deploy system-wide shell profile initialization script |
| `nodejs_configure_interactive_shells` | `bool` | `true` | Add guarded source block to OS global interactive bash/zsh rc files |
| `nodejs_profile_script_path` | `string` | `"/etc/profile.d/nvm.sh"` | Path for the system-wide NVM profile initialization script |

## Observable System Contract (Post-Convergence)

1. **Non-interactive & `sudo` / `cron` / `systemd` execution (all users)**:
   - `node -v`, `npm -v`, `npx -v` resolve from `{{ nodejs_symlink_dir }}` (default `/usr/local/bin`) to `{{ nodejs_nvm_dir }}/current/bin/*` and execute cleanly as `root` and any unprivileged user.
   - Any CLI binaries installed via `nodejs_global_packages` or `nodejs_enable_corepack: true` are likewise symlinked into `{{ nodejs_symlink_dir }}` and executable by all users.
2. **Interactive login shells (all users)**:
   - `{{ nodejs_profile_script_path }}` exports `NVM_DIR` (and `NVM_NODEJS_ORG_MIRROR` if configured) and sources `nvm.sh` normally so `nvm --version`, `nvm current`, `nvm ls`, and `nvm use <installed_version>` work out of the box.
3. **Interactive non-login shells (all users, when `nodejs_configure_interactive_shells: true`)**:
   - OS global interactive rc files source `{{ nodejs_profile_script_path }}` via a guarded block (`if ! command -v nvm ...`) without modifying per-user dotfiles.
4. **Permissions**:
   - Default (`nodejs_nvm_group_writable: false`): unprivileged users can execute all binaries and run read-only `nvm` commands (`nvm ls`, `nvm current`, `nvm use`), and receive `EACCES` / permission denied if attempting to write inside `nodejs_nvm_dir`.
   - Opt-in (`nodejs_nvm_group_writable: true`): members of `nodejs_nvm_group` have write permissions with setgid directory inheritance.
5. **Pre-Flight Failure Conditions**:
   - Unsupported OS family (outside `Debian`, `RedHat`).
   - Relative paths for `nodejs_nvm_dir`, `nodejs_symlink_dir`, or `nodejs_profile_script_path`.
   - Empty `nodejs_nvm_version` or `nodejs_default_version`.
   - Overlap between `nodejs_absent_versions` and `nodejs_default_version` or `nodejs_versions` (both string-level pre-flight and resolved-version guard).
   - Invalid `nodejs_global_packages` entry structure or invalid `state` (must be `"present"` or `"absent"`).
   - Pre-existing unmanaged file/symlink in `nodejs_symlink_dir` colliding with a managed executable when `nodejs_force_symlinks: false`.
6. **Idempotency Contract**:
   - A second consecutive run with unchanged variables MUST report `changed=0` across all 8 CI matrix distributions.
