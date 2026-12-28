# Feature Specification: Fail2ban Intrusion Prevention Role (`fail2ban`)

**Feature Branch**: `014-fail2ban-role`

**Created**: 2026-12-28

**Status**: Draft

**Input**: User description: "create ansible role to install fail2ban and by default checks on ssh port. make user able to define ban time and how many attempts allowed. name branch based on constitution"

## Clarifications

### Session 2026-12-28

- Q: Where should the role write its managed Fail2ban configuration so operator settings reliably take precedence over distribution defaults? (FR-005) → A: Manage a single high-priority drop-in file (`/etc/fail2ban/jail.d/99-fail2ban.local`) that loads after vendor and distro configs.
- Q: What baseline defaults should the role ship with for ban time, observation window, and maximum failed attempts? (FR-007) → A: Upstream Fail2ban defaults (`bantime: "10m"`, `findtime: "10m"`, `maxretry: 5`).
- Q: How should the role handle Fail2ban's firewall ban action across Debian/Ubuntu and Rocky Linux hosts? (FR-007) → A: Preserve each OS distribution's native Fail2ban default ban action, with an optional `fail2ban_banaction` override.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Install Fail2ban with Default SSH Brute-Force Protection (Priority: P1)

System administrators managing Linux servers want to install and activate Fail2ban with out-of-the-box SSH brute-force protection so that repeated failed SSH login attempts on the SSH port are automatically detected and blocked without manual configuration.

**Why this priority**: Installing Fail2ban, activating its background service, and enabling SSH monitoring by default is the core security value of the role and immediately protects newly provisioned servers against automated SSH brute-force attacks.

**Independent Test**: Can be fully tested by applying the `fail2ban` role with default settings to a clean supported Linux host, verifying that Fail2ban is installed and running, confirming that the SSH jail is active on the default SSH port (`ssh`) with baseline ban duration and retry thresholds, and verifying that a second consecutive run makes zero changes (idempotent).

**Acceptance Scenarios**:

1. **Given** a clean supported Linux host (`Debian`-family or `RedHat`-family), **When** the operator applies the `fail2ban` role with default settings, **Then** Fail2ban is installed, its managed local configuration is written without altering vendor default files, the `sshd` jail is enabled on the default SSH port, and the Fail2ban service is enabled and running.
2. **Given** a host where Fail2ban is already installed and configured with the same settings, **When** the operator re-runs the `fail2ban` role, **Then** no configuration files are rewritten, the service is not needlessly restarted, and the run completes with zero changes.

---

### User Story 2 - Customize Ban Duration, Maximum Retry Attempts, and SSH Port (Priority: P2)

Security operators need to configure how long offending IP addresses remain banned, how many failed authentication attempts are allowed before a ban is triggered (and within what time window), and which SSH port is monitored so that protection matches each server's security policy and custom SSH configurations.

**Why this priority**: Different environments require different security tolerances (for example, stricter retry limits and longer ban durations on internet-facing bastion hosts, or monitoring a non-standard SSH port such as `2222`), and this configurability is explicitly required by the user.

**Independent Test**: Can be independently tested by applying the `fail2ban` role with custom values for ban time (e.g., `1h` or `3600`), maximum allowed attempts (e.g., `3`), find time (e.g., `15m`), and SSH port (e.g., `2222`), verifying that the active Fail2ban configuration and running `sshd` jail reflect all customized values, and confirming that invalid values are rejected before modifying the host.

**Acceptance Scenarios**:

1. **Given** a supported Linux host and operator-defined values for ban time (such as `1h` or `3600`) and maximum allowed failed attempts (such as `3`), **When** the operator applies the `fail2ban` role, **Then** the managed configuration and active `sshd` jail enforce the specified ban duration and retry limit.
2. **Given** a server running SSH on a non-standard port (such as `2222`) or multiple ports, **When** the operator sets the SSH port variable and applies the `fail2ban` role, **Then** the active `sshd` jail monitors the configured SSH port(s).
3. **Given** a host where ban time or maximum retry attempts are changed from previously deployed values, **When** the operator re-runs the `fail2ban` role, **Then** the configuration is validated before reload, the Fail2ban service reloads cleanly, and the updated thresholds take effect immediately.
4. **Given** invalid input values (such as a non-positive retry count like `0` or `-1`, or an empty ban time or SSH port), **When** the operator runs the `fail2ban` role, **Then** pre-flight validation fails immediately with a clear error message before modifying any system files or service state.

---

### User Story 3 - Configure Trusted Networks and Additional Jails (Priority: P3)

Platform engineers need to exempt trusted management IP addresses or CIDR ranges from being banned (preventing accidental administrative lockouts), optionally disable the default SSH jail when another control handles SSH, and optionally define additional custom jails for other services on the same host.

**Why this priority**: Exempting loopback and trusted administrative networks prevents self-lockout in production, while optional custom jail definitions allow teams to reuse the same role across web, mail, or proxy servers without needing separate roles.

**Independent Test**: Can be independently tested by configuring custom ignored IP ranges and an additional custom jail definition, applying the role, and verifying that ignored IPs and custom jails are reflected in the managed configuration and validated by Fail2ban.

**Acceptance Scenarios**:

1. **Given** operator-specified trusted IPs or CIDRs in the ignore list, **When** the `fail2ban` role is applied, **Then** those addresses are persisted in the Fail2ban configuration alongside loopback exemptions so they are never banned.
2. **Given** an operator sets the SSH jail toggle to disabled, **When** the `fail2ban` role is applied, **Then** the `sshd` jail is marked disabled and is no longer active in Fail2ban.
3. **Given** an operator supplies additional custom jail definitions, **When** the `fail2ban` role is applied, **Then** the custom jails are rendered in the managed local configuration and validated prior to reloading the service.

---

### Edge Cases

- **Unsupported operating system family**: When executed on an OS family outside `Debian` and `RedHat`, execution fails immediately with a clear diagnostic message before installing packages or modifying files.
- **Minimal hosts without legacy `/var/log/auth.log`**: Modern `Debian`-family (`Debian 12/13`, `Ubuntu 24.04/26.04`) and `RedHat`-family (`Rocky Linux 8/9/10`) systems often log SSH events exclusively to the systemd journal without `rsyslog` installed; Fail2ban must be configured with a log backend compatible with the target system so the `sshd` jail starts reliably even when `/var/log/auth.log` does not exist.
- **Permanent bans (`-1`) and duration units**: Fail2ban accepts both integer seconds (e.g., `600`, `3600`), duration suffixes (e.g., `10m`, `1h`, `1d`), and `-1` for permanent bans; validation must allow these valid Fail2ban duration formats while rejecting empty or malformed values.
- **Invalid or broken configuration before reload**: If a custom jail or parameter produces an invalid Fail2ban configuration, configuration validation must catch the error before reloading or restarting the live service so an existing working protection policy is not disrupted.
- **Preserving vendor configuration files**: Managed settings must be written to local override/drop-in configuration files rather than editing vendor-shipped default files (`/etc/fail2ban/jail.conf`), ensuring OS package upgrades remain clean and conflict-free.
- **EPEL availability on RedHat-family hosts**: On `RedHat`-family distributions (`Rocky Linux 8`, `9`, `10`), Fail2ban packages are provided through the EPEL repository; the role must ensure the required repository is available before attempting package installation.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The `fail2ban` role MUST validate at the beginning of execution that the target host belongs to a supported OS family (`Debian` or `RedHat`), failing fast with a descriptive error message otherwise.
- **FR-002**: The `fail2ban` role MUST perform pre-flight validation of operator inputs before modifying system files or service state, rejecting:
  - Non-integer or non-positive (`< 1`) values for maximum allowed attempts (`fail2ban_maxretry` and any per-jail `maxretry`);
  - Empty or invalid ban time (`fail2ban_bantime`) or find time (`fail2ban_findtime`) values;
  - Empty SSH port (`fail2ban_sshd_port`) when the SSH jail is enabled;
  - Invalid service state values.
- **FR-003**: The `fail2ban` role MUST isolate OS-specific package names, repository prerequisites (such as EPEL on `RedHat`-family systems), log backend defaults, and service names in OS-family variable definitions rather than hardcoding them in shared tasks.
- **FR-004**: The `fail2ban` role MUST install Fail2ban and any required OS-specific backend support packages on supported `Debian`-family and `RedHat`-family systems.
- **FR-005**: The `fail2ban` role MUST manage Fail2ban configuration in a single high-priority drop-in file (`/etc/fail2ban/jail.d/99-fail2ban.local`, mode `'0644'`, owned by `root:root`) so operator settings load after vendor `/etc/fail2ban/jail.conf` and distribution drop-in files (such as `defaults-debian.conf` and `00-firewalld.conf`) without modifying vendor-shipped files.
- **FR-006**: The `fail2ban` role MUST enable the `sshd` jail by default, monitoring the configured SSH port (default `ssh`) and using a log backend that functions on systemd-based Linux hosts even when traditional syslog files are absent.
- **FR-007**: The `fail2ban` role MUST provide user-tunable, `fail2ban_`-prefixed variables with clear defaults and documentation covering:
  - **Ban & retry policy**:
    - `fail2ban_bantime` (default `"10m"`): how long an offending IP is banned (supports Fail2ban duration strings such as `"10m"`, `"1h"`, `"1d"`, integer seconds, or `"-1"` for permanent bans);
    - `fail2ban_findtime` (default `"10m"`): time window in which failed attempts are counted;
    - `fail2ban_maxretry` (default `5`): number of failed attempts allowed before banning an IP;
    - `fail2ban_ignoreip` (default `["127.0.0.1/8", "::1"]`): list of IP addresses, CIDR ranges, or hostnames exempt from banning;
    - `fail2ban_backend` (default `"systemd"`): log monitoring backend;
    - `fail2ban_banaction` (default `""`): optional firewall ban action override; when empty, `banaction` is omitted so each OS distribution's native Fail2ban default ban action is preserved.
  - **SSH jail settings**:
    - `fail2ban_sshd_enabled` (default `true`): whether the `sshd` jail is active;
    - `fail2ban_sshd_port` (default `"ssh"`): SSH port(s) monitored by the `sshd` jail;
    - `fail2ban_sshd_bantime` (optional per-jail override; inherits `fail2ban_bantime` when omitted);
    - `fail2ban_sshd_findtime` (optional per-jail override; inherits `fail2ban_findtime` when omitted);
    - `fail2ban_sshd_maxretry` (optional per-jail override; inherits `fail2ban_maxretry` when omitted).
  - **Extensibility & service management**:
    - `fail2ban_jails` (default `{}`): optional dictionary of additional custom jail configurations;
    - `fail2ban_service_enabled` (default `true`): whether the Fail2ban service starts automatically at boot;
    - `fail2ban_service_state` (default `"started"`): desired runtime state of the Fail2ban service.
- **FR-008**: The `fail2ban` role MUST validate the rendered Fail2ban configuration before reloading or restarting the Fail2ban service whenever configuration changes occur.
- **FR-009**: The `fail2ban` role MUST manage the Fail2ban system service according to `fail2ban_service_enabled` and `fail2ban_service_state`, ensuring the service is running and enabled by default.
- **FR-010**: All role operations MUST be strictly idempotent across repeated runs, maintain complete role documentation (`README.md`, Galaxy metadata, and repository role catalog), be registered in the repository's continuous-integration matrix, and pass verification across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`).

### Key Entities

- **Global Fail2ban Policy (`[DEFAULT]` section)**: Shared defaults governing ban duration (`bantime`), observation window (`findtime`), maximum failed attempts (`maxretry`), exempt addresses (`ignoreip`), log backend, and optional ban action.
- **SSH Jail (`[sshd]` section)**: The default intrusion-prevention jail monitoring SSH authentication attempts on the configured SSH port(s), inheriting global policy values unless overridden per jail.
- **Custom Jails**: Optional operator-defined jail entries for protecting additional services beyond SSH.
- **Fail2ban Service**: The system daemon enforcing active jail rules and maintaining ban state across reboots.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Operators can deploy Fail2ban with active SSH brute-force protection across all 8 supported Linux distributions (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`, `Rocky Linux 10`, `Rocky Linux 9`, `Rocky Linux 8`) in a single automated run with zero manual intervention.
- **SC-002**: Immediately after deployment with default settings, the Fail2ban service is active and enabled, and the `sshd` jail is active and monitoring the SSH port with the configured ban time and retry limit.
- **SC-003**: 100% of operator-specified overrides for ban duration, maximum allowed attempts, observation window, SSH port, and ignored IP addresses are reflected accurately in the active Fail2ban configuration without altering vendor default files.
- **SC-004**: Running the role a second consecutive time with unchanged inputs produces 0 changed tasks and 0 service reloads across all 8 supported Linux distributions.
- **SC-005**: 100% of invalid policy inputs (such as non-positive retry counts or empty ban durations) are rejected during pre-flight validation before any system file or service state is modified.
- **SC-006**: Repository linting checks pass with zero errors and automated multi-distribution verification passes across all 8 target Linux distributions.

## Assumptions

- Target hosts run a supported `Debian`-family (`Ubuntu 22.04`, `Ubuntu 24.04`, `Ubuntu 26.04`, `Debian 12`, `Debian 13`) or `RedHat`-family (`Rocky Linux 8`, `Rocky Linux 9`, `Rocky Linux 10`) Linux distribution with systemd and superuser (`root`) privileges.
- The role name is `fail2ban` (`hifra01.utils.fail2ban`), following the collection's existing naming convention for single-service roles (`consul`, `docker`, `nginx`, `redis`, `php`).
- Default policy values follow Fail2ban's upstream defaults: `fail2ban_bantime: "10m"`, `fail2ban_findtime: "10m"`, `fail2ban_maxretry: 5`, `fail2ban_ignoreip: ["127.0.0.1/8", "::1"]`, `fail2ban_sshd_enabled: true`, and `fail2ban_sshd_port: "ssh"`.
- Using the `systemd` log backend by default (with required OS systemd-python bindings where applicable) ensures the `sshd` jail functions reliably on modern minimal Linux hosts and containers where `/var/log/auth.log` or `/var/log/secure` is absent; operators can still override `fail2ban_backend` if they prefer file-based polling.
- Configuring or installing an underlying firewall (such as `ufw`, `firewalld`, or `nftables` rulesets beyond what Fail2ban's package dependencies and default ban action require), configuring email/webhook alert notifications, or managing custom filter regex files under `filter.d/` are out of scope for v1 unless added later.
