# opkssh Deployment Tracker

A comprehensive system for managing and tracking OpenPubkey SSH (opkssh) deployments across multiple Linux hosts.

> **Disclaimer**
> This project is not affiliated with the official opkssh or pocket-id projects. It is an independent tool designed to facilitate the deployment and management of opkssh installations.


## Overview

This system consists of:

- **Tracking Server** - A centralized FastAPI server that tracks opkssh deployments via HTTP API
- **Deployment Scripts** - Automated bash scripts for deploying opkssh to remote Linux hosts
- **Client Utilities** - Tools for reporting status and generating SSH configurations

## About the Required Projects

This deployment tracker depends on two awesome open-source projects:

### 🔐 opkssh - OpenPubkey SSH

[**opkssh**](https://github.com/openpubkey/opkssh) is an SSH authentication system based on OpenID Connect (OIDC). It replaces traditional SSH keys. Users authenticate with their existing OIDC provider, such as Google, Microsoft or a self-hosted one. opkssh then generates cryptographic proofs that authorize SSH access.

**Why opkssh?**
- ✅ **No SSH key management** - No more lost keys, key rotation headaches, or distributing public keys
- ✅ **Centralized identity** - Use your existing OIDC provider for authentication
- ✅ **Enhanced security** - Cryptographic proofs based on modern OIDC standards
- ✅ **Audit trail** - Every SSH connection is tied to a verified identity
- ✅ **Easy revocation** - Disable access by removing OIDC permissions, no need to update authorized_keys files

Learn more: [github.com/openpubkey/opkssh](https://github.com/openpubkey/opkssh)

### 🆔 Pocket ID - Self-Hosted OIDC Provider

[**Pocket ID**](https://github.com/pocket-id/pocket-id) is a lightweight, self-hosted OpenID Connect (OIDC) provider that gives you complete control over your authentication infrastructure. Perfect for homelab enthusiasts, small businesses, and anyone who wants to avoid vendor lock-in with cloud identity providers.

**Why Pocket ID?**
- ✅ **Self-hosted** - Full control over your identity provider, no third-party dependencies
- ✅ **Privacy-focused** - Your authentication data stays on your infrastructure
- ✅ **Easy setup** - Docker-based deployment with minimal configuration
- ✅ **Standards-compliant** - Full OIDC implementation compatible with any OIDC-aware application
- ✅ **Passkey Only** - Use Passkeys for authentication instead of Passwords
- ✅ **Perfect for opkssh** - Designed to work seamlessly with modern authentication systems
- ✅ **No vendor lock-in** - Own your identity infrastructure

Learn more: [github.com/pocket-id/pocket-id](https://github.com/pocket-id/pocket-id)

### How They Work Together

This deployment tracker integrates these technologies to provide a complete SSH management solution:

1. **Pocket ID** (or any OIDC provider) handles user authentication
2. **opkssh** uses OIDC tokens to authorize SSH connections without traditional keys
3. **This tracker** helps you deploy and manage opkssh across your infrastructure

The result? Secure, modern SSH authentication without the hassle of key management!

## Table of Contents

- [About the Required Projects](#about-the-required-projects)
- [Server Setup](#server-setup)
- [Web Dashboard](#web-dashboard)
  - [Main Dashboard Overview](#main-dashboard-overview)
  - [Deployment Grouping](#deployment-grouping)
  - [Bootstrap Deployment Feature](#bootstrap-deployment-feature)
  - [Deployment Management](#deployment-management)
  - [SSH Config Generator](#ssh-config-generator)
  - [API Documentation](#api-documentation)
- [Automatic Updates](#automatic-updates)
  - [Provider expiry](#provider-expiry)
  - [Agent self-update](#agent-self-update)
  - [Signing keys](#signing-keys)
- [HTTPS Behind a Reverse Proxy](#https-behind-a-reverse-proxy)
- [Client Scripts Usage](#client-scripts-usage)
- [Configuration](#configuration)
  - [Gotify Notifications](#gotify-notifications)
- [OIDC Authentication Setup](#oidc-authentication-setup)
- [Upgrading from Previous Versions](#upgrading-from-previous-versions)
  - [Upgrading from 0.9 to 0.10](#upgrading-from-09-to-010)
- [API Endpoints](#api-endpoints)
- [Troubleshooting](#troubleshooting)

---

## Changes

Latest changes can be found in the [Changelog](CHANGELOG.md)

## Server Setup

The tracking server runs as a Docker container using a pre-built image.

### Prerequisites

- Docker and Docker Compose installed
- A Linux host or server to run the tracker
- Ports: 8080 (or your chosen port) available
- OIDC Provider for authentication (e.g. Pocket ID, Auth0, Keycloak)
  Required OIDC details:
  - Issuer URL
  - Client ID
  - Expiry duration
- Account on your OIDC provider for authentication


### Quick Start

1. **Checkout this repository:**
   ```bash
   git clone git@github.com:Basti-Fantasti/opkssh-deployment-tracker.git
   cd opkssh-deployment-tracker
   ```

2. **Create configuration file:**
   ```bash
   cp config.toml.example config.toml
   ```

3. **Edit the configuration:**
   ```bash
   nano config.toml  # or use your preferred editor
   ```

   **Important:** Change the default password!
   ```toml
   [auth]
   mode = "basic"  # Authentication mode: "none", "basic", or "oidc"
   username = "admin"
   password = "your-secure-password-here"  # CHANGE THIS!
   ```

4. **Create data directory:**
   ```bash
   mkdir -p data
   ```

5. **Start the server:**
   ```bash
   docker-compose up -d
   ```

6. **Verify the server is running:**
   ```bash
   docker-compose logs -f
   ```

   Or check the health endpoint:
   ```bash
   curl http://localhost:8080/health
   ```

7. **Access the web dashboard:**
   Open your browser and navigate to: `http://your-server-ip:8080`

### Server Management

**View logs:**
```bash
docker-compose logs -f
```

**Stop the server:**
```bash
docker-compose down
```

**Restart the server:**
```bash
docker-compose restart
```

**Update to latest version:**
```bash
docker-compose pull
docker-compose up -d
```

**Backup and restore:** back up the whole `data` directory as one unit.
`agent_tokens.json`, `deployments.json`, `release_pins.json` and
`encryption.key` belong together. Agents accept a restore that misses at most
one of their check-ins. Hosts whose agent is still rejected after a restore
need a revoke in the dashboard and a new bootstrap run, in that order.

Stop the tracker for a consistent copy:

```bash
docker-compose down
tar czf tracker-backup-$(date +%F).tar.gz data config.toml
docker-compose up -d
```

The archive contains `encryption.key` and, in basic mode, the admin password. Store it like a secret.

---

## Web Dashboard

The opkssh Deployment Tracker provides a comprehensive web-based dashboard for managing your deployments. Access it at `http://your-server-ip:8080` after starting the server.

### Main Dashboard Overview

> **New in v0.10.0:** an Agent column, the auto-update policy badge, the SSH config bar
> above the table and dashboard times in the browser's time zone. See
> [Automatic Updates](#automatic-updates).

![Main Dashboard](images/opkssh-1.png)
![Main Dashboard](images/opkssh-1b.png)

The main dashboard provides:
- **Deployment Statistics** - Quick overview showing total deployments, successful deployments, and failed deployments
- **Deployment Table** - Comprehensive view of all tracked hosts with columns for:
  - Hostname (clickable to view deployment history)
  - Alias (friendly name for SSH config)
  - IP Address
  - SSH User
  - Group (colored badge, clickable for inline editing)
  - SSH-Agent forwarding status (toggle on/off per host)
  - Deployment Status (success, incomplete, failed, rolled_back, uninstalled)
  - Agent (auto-update agent state: active, outdated, stale, revoked or `-`)
  - Timestamp of last report, in the browser's time zone
  - opkssh Version installed
  - Operating System information
  - Actions (Edit/Delete buttons)
- **Group Filter Dropdown** - Filter deployments by group
- **Manage Groups Button** - Access group management modal
- **Generate Bootstrap Command** button for one-command deployments
- **SSH Config Generator** with hostname/IP mode selection, above the table
- **Auto-update policy badge** in the header, for example `Auto-update: latest (+3 d) → 0.21.1`
- **Test notification** button in the header when Gotify is enabled
- **API Endpoints** quick access links in the footer

![Dashboard with Deployments](images/opkssh-gui-added.png)

Once you have deployments tracked, the dashboard shows all deployment details in an organized table. The hostname is clickable to view the complete deployment history timeline for that host.

### Deployment Grouping

> **New in v0.7.0**

Organize your deployments into logical groups with visual distinction and filtering capabilities.

#### Group Assignment

- **Single group per deployment** - Each deployment can belong to one group (optional, defaults to "Ungrouped")
- **Implicit group creation**: type a new group name to create it
- **Bootstrap token support** - Pre-assign group when generating bootstrap commands
- **Inline editing** - Click the group badge in the table to quickly change a deployment's group

#### Group Management Modal

Access via the "Manage Groups" button in the dashboard header to:
- View all groups with deployment counts
- Rename groups (updates all associated deployments automatically)
- Delete groups (moves deployments to "Ungrouped")
- Customize group colors using the color picker
- Real-time updates without page reload

#### Dashboard Filtering

- **Group selector dropdown** in the dashboard header
- Filter deployments by specific group or view all
- Statistics cards update to show filtered counts
- Smooth transitions when switching between groups

#### SSH Config with Groups

When downloading SSH config:
- Select a specific group to generate config for only those deployments
- Group comments are included in the generated SSH config file
- API support: `GET /ssh-config?group=production`

### Bootstrap Deployment Feature

The bootstrap installs opkssh on a host with one command. You need no script copies and no `.env` file on the host.

#### Generate Bootstrap Command

![Bootstrap modal, initial state](images/opkssh-2-bootstrap.png)

Click "Generate Bootstrap Command" to open the bootstrap dialog. In the dialog you can:
- check the tracker URL (filled in automatically)
- select a **Group** for the deployment (autocomplete from existing groups)
- enable **Non-interactive mode** to preset all deployment values for an unattended install
- choose the **Auto-update agent** setting and the **Daily check time** (see [Automatic Updates](#automatic-updates))
- generate a time-limited deployment token

![Bootstrap modal with a generated command](images/opkssh-3-bootstrap.png)

After "Generate" the dialog shows:
- a ready-to-use `curl | bash` command
- a token expiry countdown (default: 1 hour)
- a "Copy to Clipboard" button
- a button to regenerate the token

The token is reusable. The same command deploys several hosts until the token expires.

The generated script contains no tracker credentials. It authenticates with its bootstrap token. That token allows only host-level requests: read the host's own record, report its status, register an auto-update agent and query the target version.

#### Bootstrap Script in Action

**On a fresh system without opkssh:**

![Bootstrap menu on a new system](images/opkssh-menu-new-system.png)

The bootstrap script:
- detects that opkssh is not installed
- asks the tracker for the version its update policy selects
- offers to install it or to cancel

**On a system with an existing opkssh installation:**

![Bootstrap menu on an existing installation](images/opkssh-menu-existing-install.png)

The script detects the installed version, the configuration in `/etc/opk` and the state of the auto-update agent. It then offers the options that fit:

```
  1) Update to 0.21.1
  2) Reconfigure
  3) Report status to tracker
  4) Set up auto-update / change schedule
  5) Remove auto-update
  6) Uninstall opkssh completely
  0) Cancel
```

Option 6 removes opkssh and its sshd configuration from the host. It asks you to type the hostname to confirm. Before it changes anything it checks the sshd configuration with `sshd -t` and writes an archive of the opkssh files to `/var/backups/opkssh-<date>.<random>.tar.gz`. If sshd fails after the change, the script restores the previous files. The host then shows as `uninstalled` in the dashboard and is left out of the SSH config.

**Installation and Configuration Process:**

![Installation progress](images/opkssh-install-status.png)

The bootstrap script:
1. downloads the opkssh release binary from GitHub and checks its SHA-256 against the digest the tracker supplies
2. runs `install-linux.sh` from the same release tag with the verified binary
3. configures the OpenID provider settings
4. sets up user authorization
5. configures sshd for opkssh authentication
6. sets up SSH agent forwarding (bash, zsh and fish)
7. sets up the auto-update agent, if chosen
8. reports the deployment status to the tracker

A fresh install that fails before the configuration step is complete is undone. The script restores the files it saved, checks sshd and reports "rolled back, opkssh is not installed".

**Reporting to Tracker:**

![Report to tracker](images/opkssh-report-tracker.png)

After an install, or with the "Report status" option, the script collects hostname, alias, IP, user and configuration details and reports them to the tracker.

### Deployment Management

#### Edit Deployments

![Edit Deployment](images/opkssh-gui-modify.png)

Click the "Edit" button on any deployment to modify:
- Hostname
- Alias (friendly name)
- IP Address
- SSH User
- Changes are saved immediately with visual feedback

Only the fields you change are saved.
An IP or SSH user you change is locked and shows a lock icon.
Check-ins of the host's auto-update agent leave a locked field as you set it.
To unlock a field, clear it and save.
The field keeps its stored value until the host reports a new one.
A bootstrap run on the host overwrites both fields and removes the locks.

#### Delete Deployments

Each deployment row has a "Delete" button that:
- Shows a confirmation dialog before deletion
- Immediately removes the deployment from the tracker
- Updates the dashboard statistics

Deleting a host with an auto-update agent also revokes the agent. The confirmation dialog says so. A host with an active agent cannot be renamed in the dashboard: revoke the agent first or run the bootstrap on the host again.

#### Toggle SSH Agent Forwarding

The "SSH-Agent" column contains checkboxes that allow you to:
- Enable/disable SSH agent forwarding per host
- Changes are saved automatically via API
- Affects the generated SSH config (`ForwardAgent yes/no`)

### SSH Config Generator

The tracker can generate OpenSSH configuration for all successful deployments.

**Using IP Address Mode:**

![SSH config in IP mode](images/opkssh-gui-sshconfig.png)

Select "Use IP Address" to generate SSH config with:
- IP address in the `HostName` field
- Hostname shown as a comment
- Perfect for environments where DNS is unreliable

**Using Hostname Mode:**

![SSH config in hostname mode](images/opkssh-gui-sshconfig-hostname.png)

Select "Use Hostname" to generate SSH config with:
- Hostname in the `HostName` field
- IP address shown as a comment
- Ideal when you have proper DNS resolution

Both modes include:
- User configuration
- Identity file path
- SSH agent forwarding setting (when enabled)
- Timestamp of generation
- Group filtering option (generate config for specific group or all)

Click "Download SSH Config" to download the configuration file, which can be:
- Copied directly into `~/.ssh/config`
- Used with the `update-ssh-config.sh` script for automatic integration

### API Documentation

![API Documentation](images/opkssh-gui-api.png)

The dashboard links the interactive API documentation at `/docs` and the OpenAPI schema at `/openapi.json`.

Admin endpoints (dashboard login, basic auth or OIDC session):

| Endpoint | Purpose |
|----------|---------|
| `POST /report` | Submit a deployment report (manual scripts) |
| `GET /reports` | List all deployment reports |
| `DELETE /reports` | Clear all reports and revoke every active agent |
| `GET /reports/{hostname}` | Get one deployment |
| `PATCH /reports/{hostname}` | Update a deployment, for example the SSH agent setting |
| `DELETE /reports/{hostname}` | Delete a deployment and revoke its agent |
| `GET /ssh-config` | Generate an SSH config |
| `POST /api/bootstrap-token` | Create a bootstrap token |
| `GET /api/deployment-history/{hostname}` | Deployment timeline of a host |
| `GET /api/groups`, `PUT` and `DELETE /api/groups/{name}` | List, edit and delete groups |
| `GET /api/agents` | List auto-update agents |
| `POST /api/agents/{id}/revoke` | Revoke an agent |
| `POST /api/notify/test` | Send a Gotify test message |

Endpoints for hosts and scripts:

| Endpoint | Auth | Purpose |
|----------|------|---------|
| `GET /health` | none | Health check with version and `last_write_error` |
| `GET /bootstrap?token=<id>` | bootstrap token | Download the bootstrap script |
| `GET /api/scripts/{script_name}?token=<id>` | bootstrap token | Download a deployment script |
| `GET /api/latest-opkssh-version` | none (token optional) | Latest opkssh version from the GitHub cache |
| `GET /api/agent/record` | bootstrap token | The host's own record |
| `POST /api/agent/register` | bootstrap token | Issue an agent token |
| `GET /api/agent/target` | bootstrap or agent token | Target version and SHA-256 |
| `POST /api/agent/report` | bootstrap or agent token | Report status; an agent gets a new token back |
| `DELETE /api/agent/self` | agent token | Deregister the agent |

An agent token acts only for its own hostname. Host tokens are refused on admin endpoints, and admin credentials are refused on `/api/agent/*`.

State-changing dashboard endpoints require the header `X-Requested-With: opkssh-dashboard`.
This covers `PATCH /reports/{hostname}`, `DELETE /reports`, `POST /api/bootstrap-token`, `PUT` and `DELETE /api/groups/{name}`, `POST /api/agents/{id}/revoke`, `POST /api/notify/test` and `PUT /api/settings/expiry/...`.
Requests without it get 403.
`POST /report` and `DELETE /reports/{hostname}` work without the header, so the shell scripts need no change for it.
On these two routes, a request without the header is refused if it carries the session cookie or an `Origin` or `Referer` from another host.
Swagger "Try it out" at `/docs` does not send the header, so the dashboard endpoints above answer 403 there.
Add the header when you call the other endpoints from your own scripts:

```bash
curl -u admin:secret -X POST -H "X-Requested-With: opkssh-dashboard" \
  -H "Content-Type: application/json" -d '{"tracker_url": "https://tracker.example.com"}' \
  https://tracker.example.com/api/bootstrap-token
```

Each endpoint shows authentication requirements (lock icon) and supports the OpenAPI/Swagger specification.

---

### Configuration Options

Edit `config.toml` to customize:

```toml
[server]
host = "0.0.0.0"  # Bind to all interfaces
port = 8080       # Default port

[auth]
mode = "basic"              # Auth mode: "none", "basic", or "oidc"
username = "admin"          # Basic auth username
password = "change-me"      # Basic auth password

[ssh_config]
default_use_hostname = true  # Use hostname (true) or IP (false) in SSH config
```

After changing configuration, restart the server:
```bash
docker-compose restart
```

---

## Automatic Updates

> **New in v0.10.0**

The bootstrap can install `opkssh-agent` on a host. The agent runs once a day, asks the tracker which opkssh version the host should run, installs it and reports the result. The tracker decides the version through its update policy. A failed update is rolled back on the host.

The agent can also set the expiry of the tracker's provider in `/etc/opk/providers` ([Provider expiry](#provider-expiry)). It replaces itself with a newer agent signed by the release key ([Agent self-update](#agent-self-update)).

### Enable the agent

In the bootstrap dialog, the **Auto-update agent** setting has three values:

| Value | Effect |
|-------|--------|
| Ask on the host | The script asks `Set up automatic updates? [Y/n]` and the time. Interactive mode only. |
| Set up auto-update | The script installs the agent without asking. |
| No auto-update | The script installs no agent and leaves an existing one alone. |

**Daily check time** sets the schedule (24 h format, host local time). The default comes from `agent.default_schedule`. In non-interactive mode the default value is taken from `agent.enable_by_default`.

On a host that already runs opkssh, menu option 4 of the bootstrap sets up the agent or changes its schedule. Option 5 removes it.

Existing hosts get the agent only when you run the bootstrap on them again. Until then the Agent column shows `-`.

### What the agent does

The bootstrap installs these files:

| Path | Content |
|------|---------|
| `/usr/local/sbin/opkssh-agent` | the agent script |
| `/etc/opkssh-agent/agent.conf` | tracker URL, hostname, schedule, provider issuer and client ID (no secrets) |
| `/etc/opkssh-agent/token` | the agent token (mode 0600) |
| `/etc/opkssh-agent/allowed_signers` | public keys the agent accepts for its own updates (mode 0644) |
| `/var/lib/opkssh-agent/` | `failed_versions`, `failed_agent_versions`, backups, `last_run.json` |
| `/etc/systemd/system/opkssh-agent.service` and `.timer` | hosts with systemd |
| `/etc/cron.d/opkssh-agent`, `/etc/logrotate.d/opkssh-agent` | hosts without systemd; log in `/var/log/opkssh-agent.log` |

The timer starts the agent at the scheduled time plus a random delay of up to one hour. A run missed while the host was off follows after the next boot. On cron hosts the agent waits the same random delay itself.

Each run:
1. asks the tracker for the target version and its SHA-256, the provider expiry and the agent offer
2. sets the provider expiry when the tracker manages it and the host has another value
3. checks in without changes when the host is up to date, the policy is `paused` or the target is blocked on this host
4. backs up the opkssh binary, `/etc/opk`, the sshd configuration and `/etc/sudoers.d/opkssh*`
5. downloads the release binary from GitHub, checks the SHA-256 and runs `install-linux.sh` from the same release tag
6. checks `opkssh --version`, `sshd -t`, the `AuthorizedKeysCommand` and the files in `/etc/opk`
7. on failure, restores the backup, reloads sshd, blocks the version and reports `rolled_back`
8. reports `success` with the old and new version
9. installs a newer signed agent when the tracker offers one; the next run uses it

A blocked version is not retried on that host. The host updates again once the tracker offers a different version. To retry a blocked version, delete its line from `/var/lib/opkssh-agent/failed_versions`. The dashboard tooltip of the Agent column lists the blocked versions.

The agent handles sshd under socket activation. With `ssh.socket` and `Accept=no` it restarts sshd instead of reloading it. With `Accept=yes` it only checks the configuration with `sshd -t`, because each new connection starts its own sshd.

### Update policy

The policy lives in `config.toml` and applies to all hosts. The tracker reads it at startup, so restart the tracker after a change.

```toml
[auto_update]
policy = "latest"          # latest | pinned | paused
pinned_version = ""        # for policy = "pinned", e.g. "0.21.0"
min_release_age_days = 3   # wait this long after a GitHub release

[agent]
default_schedule = "03:00"
enable_by_default = true
stale_after_days = 3
max_requests_per_hour = 30
```

| Policy | Target version |
|--------|----------------|
| `latest` | The newest GitHub release that is at least `min_release_age_days` old. A host that runs a newer version keeps it. |
| `pinned` | Exactly `pinned_version`. Hosts with a newer version are downgraded to it. |
| `paused` | No updates. Agents only check in. |

An invalid `policy` value is logged as an error and treated as `paused`.

The tracker records the SHA-256 of each release binary and installer the first time it sees them (`release_pins.json`). If GitHub later reports a different digest for the same release, the tracker stops offering that release and logs an error. After you have checked the release, edit `release_pins.json` by hand to clear the alarm.

### Provider expiry

The third field of a row in `/etc/opk/providers` is the expiry policy of that provider. It sets how long a login through opkssh stays valid. The tracker can manage this value for the row of its own provider (`deployment.provider.issuer` and `client_id`). Agents 1.1.0 and later apply it in their nightly run.

Allowed values: `12h`, `24h`, `48h`, `1week`, `oidc`, `oidc_refreshed`. See the opkssh documentation for their meaning.

> **Warning:** write `oidc_refreshed` with an underscore. The opkssh README spells it `oidc-refreshed`, but opkssh rejects that spelling. One unknown value in `/etc/opk/providers` makes opkssh refuse every login on the host. The tracker accepts only the six values above.

opkssh also knows `never`. The tracker does not offer it: a login without expiry keeps working after the account is disabled at the identity provider.

#### Where to set it

| Level | In the dashboard | Clear it with |
|-------|------------------|---------------|
| Global | the chip `Expiry: ...` in the header | `unmanaged` |
| Group | the select next to each group in **Manage Groups** | `inherit global` |
| Host | a click on the host's **Expiry** cell | `inherit group` |

The most specific value wins: host, then group, then global. Hosts without a group use the global value. With no value on any level the expiry is unmanaged. The agent then leaves the file alone and only reports the current value.

Each change writes an `expiry-setting` event into the history of every host whose target changes. A global change on 50 hosts writes 50 events.

`deployment.provider.expiry` in `config.toml` is a separate setting. The bootstrap writes it into the provider row when it sets up a host. A managed value replaces it in the host's first nightly run. The bootstrap's own agent check runs with `--check-only` and changes nothing.

#### The Expiry column

| Cell | Meaning |
|------|---------|
| `24h` | The value the agent reported. It matches the target, or the expiry is unmanaged. |
| `24h → 1week (pending)` | The agent sets `1week` in its next run. The tooltip names the level the target comes from. |
| `no agent` | The host has no active agent. The tracker changes nothing there. |

To apply a change at once, run `opkssh-agent run` on the host or start `opkssh-agent.service`.

#### What the agent changes

The agent reads `PROVIDER_ISSUER` and `PROVIDER_CLIENT_ID` from `agent.conf`. It changes only the third field of the one row with that issuer and client ID. Other rows and comments stay as they are.

- It copies the file, writes the new content to a temp file with the same owner and mode, and renames it into place. opkssh requires mode 0640.
- It then compares the file with the expected content. On a mismatch it restores the copy and reports `rolled_back`.
- With no matching row or more than one, it changes nothing and reports `failed`.
- sshd needs no reload. opkssh reads the file on every login.

Each change writes an `expiry` event into the host's history. A failed or rolled-back change sends a Gotify `failed` or `rolled_back` message. A successful change sends nothing.

`agent.conf` files written before 0.10.0 lack the provider keys. `opkssh-agent status` then shows `Provider exp. : unknown`. Run the bootstrap on the host again to add them. The bootstrap warns when `/etc/opk/providers` has no single row for the tracker's provider. The expiry then stays unmanaged on that host.

### Agent self-update

The tracker image contains the agent, signed with the release key. An agent with an older version downloads it and replaces itself in its nightly run. No SSH access and no bootstrap run is needed.

```toml
[agent.self_update]
mode = "on"          # on | canary | paused
canary_hosts = []    # tracker hostnames or aliases, for mode = "canary"
```

| Mode | Hosts that get the newer agent |
|------|--------------------------------|
| `on` | every host with an older agent |
| `canary` | only the hosts in `canary_hosts`, matched exactly against hostname or alias |
| `paused` | none |

An unknown mode is logged and counts as `paused`. The tracker reads the setting at startup, so restart it after a change.

The tracker sends its decision in the agent's target response (`agent_reason`):

| Reason | Meaning |
|--------|---------|
| `update_available` | The host gets the newer agent. |
| `up_to_date` | The host runs the tracker's agent version. |
| `newer_installed` | The host runs a newer agent. A host never gets an older one. |
| `paused` | `mode` is `paused` or unknown. |
| `not_canary` | `mode` is `canary` and the host is not in `canary_hosts`. |
| `unsigned` | The image has no valid signed agent. The tracker logs the reason once at startup. |
| `unknown_version` | The tracker does not know the host's agent version. |
| `bootstrap` | The request came with a bootstrap token. Only agents update themselves. |

#### Checks on the host

The agent runs these steps in order. It stops at the first failure.

1. Download the agent and its signature with the agent token. A download error is retried in the next run and blocks nothing.
2. The SHA-256 must equal the value from the tracker.
3. `ssh-keygen -Y verify` must accept the signature against `/etc/opkssh-agent/allowed_signers` (principal `opkssh-agent-release`, namespace `opkssh-agent`).
4. `bash -n` must accept the file.
5. Its `AGENT_VERSION=` line must name the offered version. This refuses an older signed agent served under a newer version.
6. `bash <file> --self-test /etc/opkssh-agent` must load `agent.conf`, find the tools it needs and print the offered version.
7. The current agent is kept as `/var/lib/opkssh-agent/opkssh-agent.prev`. The new file replaces `/usr/local/sbin/opkssh-agent` by rename.
8. The installed agent must print its version. Otherwise the agent restores the previous file and reports `rolled_back`.

A failure in steps 2 to 8 reports `failed` or `rolled_back` and blocks that version on the host. The version goes into `/var/lib/opkssh-agent/failed_agent_versions`. To retry it, delete its line from that file. A successful update to a newer version empties the file. Each attempt writes an `agent-update` event into the host's history.

If the agent cannot restore its previous file, it reports `failed` and exits with code 3. Check `/usr/local/sbin/opkssh-agent` on the host by hand.

#### Host requirements

- **OpenSSH 8.1 or newer** with `ssh-keygen -Y`. The agent tests this with a signature it carries. Older hosts keep working, but never update themselves. The dashboard shows `self-update unsupported`. Run the bootstrap again on such a host to update its agent.
- **The agent's directory belongs to root.** `/usr/local/sbin` must be a real directory owned by root and not writable by group or others. Otherwise the agent defers the update and reports why. The bootstrap warns and names the fix, for example `chown root:root /usr/local/sbin && chmod go-w /usr/local/sbin`.
- **The unit lets the agent write there.** The systemd unit of the current bootstrap lists `/usr/local/sbin` in `ReadWritePaths`. Units of earlier bootstraps make it read-only. The agent then defers the update too.

A deferred update is no failure. It blocks nothing and sends no Gotify message. The history gets one `agent-update` event per version and reason, not one per night. The dashboard shows `update deferred` until the cause is fixed.

#### Agent sub-labels in the dashboard

When the tracker has a newer agent for a host, the Agent column shows one of these labels next to the version:

| Label | Meaning |
|-------|---------|
| `update pending` | The agent updates itself in its next run. |
| `held back` | `mode` is `paused`, or the host is not a canary. |
| `update blocked` | The newer agent failed on this host. Delete its line from `failed_agent_versions` to retry. |
| `update deferred` | The agent cannot write next to its own file. Run the bootstrap on the host again. |
| `self-update unsupported` | The host's `ssh-keygen` cannot check signatures. |
| `needs bootstrap` | The agent is older than 1.1.0 and cannot update itself. Run the bootstrap on the host again. |

### Signing keys

`/etc/opkssh-agent/allowed_signers` holds the public keys the agent accepts for its own updates. The bootstrap writes it as root with mode 0644. Its content comes from the tracker image (the release's signer list). The private key never leaves the maintainer's machine. Neither the tracker nor the image holds it.

#### What the signature protects

- An attacker who controls the tracker cannot push their own agent through self-update. Hosts install only files signed with a key in `allowed_signers`.
- The bootstrap is a different matter. It runs the tracker's script as root. Anyone who controls the tracker and gets a bootstrap run onto a host controls that host. The signature does not change that.

#### A bootstrap run with other keys

A bootstrap run does not replace an `allowed_signers` file with different content. It stops with an error that explains the steps. This prevents a silent key swap through a bootstrap token.

- A non-interactive run with auto-update stops before it changes anything.
- In the interactive menu, options 1 and 2 (when they may set up the agent) and option 4 stop before any prompt. Report (3), remove auto-update (5) and uninstall (6) still work.
- If the file differs only inside the agent setup, opkssh may have changed already. The run then goes on without the agent and still reports.

If the change is intended, for example a move to another tracker, remove `/etc/opkssh-agent/allowed_signers` by hand. Then run the bootstrap again.

#### Signer rotation

Each agent carries its own signer list. On its first run after a self-update, the new agent writes that list to `allowed_signers`. It writes only a list that is not empty and in which every line is a valid signer line. No other run touches the file.

A release that changes the signing key is signed with the old key and carries the new list. Hosts take over the new list with that update. A host that did not install that release cannot verify later releases. Its dashboard label shows `update blocked`. Remove its `allowed_signers` by hand and run the bootstrap again.

A key removed from `allowed_signers` by hand stays removed until the next self-update writes the agent's list again.

### Agent states in the dashboard

| Badge | Meaning |
|-------|---------|
| `active` | The agent checked in within `agent.stale_after_days` |
| `outdated` | The agent script is older than the one this tracker ships. Agents 1.1.0 and later update themselves. The sub-label shows the state. Older agents need a bootstrap run. |
| `stale` | No check-in for `agent.stale_after_days` days |
| `revoked` | The agent was revoked |
| `-` | The host has no agent |

The **Revoke** button in a row revokes the agent of that host. The agent then gets HTTP 401, logs it and stops reporting. Deleting a host also revokes its agent.

### Commands on the host

```bash
opkssh-agent status       # schedule, last run, blocked versions, expiry, signers, token state
opkssh-agent run          # run an update check now
opkssh-agent uninstall    # deregister at the tracker and remove the agent
```

`opkssh-agent status` reports `Token: REJECTED` when the tracker no longer accepts the token. On systemd hosts it also lists the timer. Agents 1.1.0 and later add these lines:

| Line | Content |
|------|---------|
| `Provider exp.` | the expiry of the tracker's provider row, or `unknown` with the reason |
| `Signers` | the number of keys in `allowed_signers` and whether they match the agent's own list |
| `Self-update` | `supported`, or `unsupported` when `ssh-keygen -Y` is missing |
| `Blocked agent` | agent versions in `failed_agent_versions` |

`opkssh-agent uninstall` removes the timer or cron entry, the agent files, the token and the agent log. opkssh itself stays installed. Exit codes:

| Code | Meaning |
|------|---------|
| 0 | Removed and deregistered |
| 1 | Deregistered, but some local files are left |
| 4 | Not deregistered (tracker unreachable or error). Revoke the agent in the dashboard. |
| 75 | An agent run holds the lock. Try again later. |

Bootstrap menu option 5 runs the same uninstall.

### Recover a rejected agent

Each check-in gives the agent a new token. The agent keeps the previous one in `/etc/opkssh-agent/token.prev` and retries with it once. A tracker restored from a backup that misses at most one check-in of a host keeps working. If both tokens are rejected:

1. Revoke the agent in the dashboard.
2. Run the bootstrap command on the host again.

Without the revoke the tracker refuses the new registration with HTTP 409.

### Security notes

- The bootstrap URL carries the token as `?token=<id>`. The tracker masks it in its own access log. A reverse proxy in front of the tracker logs the full URL. Mask query strings in the proxy log or keep the token lifetime short.
- A bootstrap token is not bound to a host. Within its lifetime it can register any hostname. Each use is logged on the token.
- The agent does not put its token on a command line. curl reads the header from stdin.
- The agent installs only agent files signed with a key in `/etc/opkssh-agent/allowed_signers`. A compromised tracker cannot push its own agent this way. It can still run code as root on any host where a bootstrap runs. See [Signing keys](#signing-keys).
- The bootstrap does not replace an `allowed_signers` file with other keys. A different file stops the run, so a bootstrap token cannot swap the signing key silently.

---

## HTTPS Behind a Reverse Proxy

Run the tracker behind a reverse proxy that terminates TLS, for example Nginx Proxy Manager, Caddy or Traefik. Set `bootstrap.enable_https_only = true` so bootstrap tokens can only be created for an `https://` tracker URL. The agent stores this URL and uses it for every check-in.

By default the tracker ignores `X-Forwarded-For` and `X-Forwarded-Proto`. It then logs the proxy's address as the client and builds `http` URLs for itself. In OIDC mode the SSO provider then sends users back to an `http` URL after logout.

Set the environment variable `FORWARDED_ALLOW_IPS` to the proxy's address, exactly as the tracker logs it:

```yaml
services:
  opkssh-tracker:
    image: ghcr.io/basti-fantasti/opkssh-tracker:latest
    environment:
      - FORWARDED_ALLOW_IPS=172.30.0.10
```

Rules:
- Give the proxy a fixed IP on a Docker network it shares with the tracker. Publish no tracker port.
- Do not trust a Docker gateway address such as `172.20.0.1`. Connections to a published port arrive from the gateway, so every client would be trusted.
- Separate several addresses with commas. CIDR ranges work too, but a range that covers a Docker network includes its gateway.
- Unset or empty, the setting is off. This is also the default for a proxy on `127.0.0.1`. Installs without Docker behind a local nginx need `FORWARDED_ALLOW_IPS=127.0.0.1`.

Example with Nginx Proxy Manager on a shared network:

```yaml
services:
  opkssh-tracker:
    image: ghcr.io/basti-fantasti/opkssh-tracker:latest
    container_name: opkssh-tracker
    # No "ports:": only the proxy reaches the tracker.
    environment:
      - DATA_DIR=/data
      - FORWARDED_ALLOW_IPS=172.30.0.10
    networks:
      - proxy

  npm:
    image: jc21/nginx-proxy-manager:latest
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    networks:
      proxy:
        ipv4_address: 172.30.0.10

networks:
  proxy:
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

In Nginx Proxy Manager, point the proxy host at `opkssh-tracker`, port `8080`, scheme `http`. The tracker still needs internet access for GitHub and, in OIDC mode, for the SSO provider. See [Docker Network Requirements](#docker-network-requirements).

---

## Client Scripts Usage

The client scripts are used on your local machine to deploy opkssh to remote hosts and manage SSH configurations.

All scripts can be found in the `deployment-scripts/` directory.

### Prerequisites

- Bash shell
- `curl` and `wget` installed
- `sudo` access (for deployment script)
- SSH or physical/direct access to target hosts

### 1. Deploy opkssh to a Remote Host

The `deploy-opkssh.sh` script installs and configures opkssh on a Debian-based Linux host.

#### Setup (First Time)

1. **Create your .env file:**
   ```bash
   cp .env.example .env
   ```

2. **Configure your environment:**
   ```bash
   nano .env  # or use your preferred editor
   ```

   Edit the following variables:
   ```bash
   # Tracker server URL
   TRACKER_URL="http://your-tracker-server:8080"

   # Tracker authentication
   TRACKER_USER="admin"
   TRACKER_PASS="your-password"

   # Default SSH principal
   DEFAULT_PRINCIPAL="root"

   # OpenID Provider Configuration
   PROVIDER_ISSUER="https://auth.yourdomain.com"
   PROVIDER_CLIENT_ID="your-client-id"
   PROVIDER_EXPIRY="24h"
   USER_EMAIL="your-email@yourdomain.com"
   ```

#### Usage

**Interactive deployment (prompts for username):**
```bash
ssh user@target-host
sudo ./deploy-opkssh.sh
```

**Non-interactive deployment (automated):**
```bash
ssh root@target-host
sudo ./deploy-opkssh.sh --user root --alias webserver-01
```

**With custom alias:**
```bash
sudo ./deploy-opkssh.sh --alias db-server-prod
```

**Options:**
- `--user USERNAME` - Local username/principal for SSH access (default: root)
- `--alias ALIAS` - Friendly alias for SSH config (default: hostname)
- `--tracker-url URL` - Override tracker URL from .env
- `--tracker-user USER` - Override tracker username from .env
- `--tracker-pass PASS` - Override tracker password from .env
- `--help` - Show help message

### 2. Report Existing Installation

The `report-opkssh.sh` script analyzes an existing opkssh installation and reports it to the tracker.

**Usage:**

```bash
./report-opkssh.sh
```

**With options:**
```bash
./report-opkssh.sh --alias production-db --status success
```

**Dry run (show what would be reported):**
```bash
./report-opkssh.sh --dry-run
```

**Options:**
- `--alias ALIAS` - Set a friendly alias
- `--status STATUS` - Override detected status (success/incomplete/failed)
- `--tracker-url URL` - Override tracker URL from .env
- `--tracker-user USER` - Override tracker username
- `--tracker-pass PASS` - Override tracker password
- `--dry-run` - Show report without sending
- `--help` - Show help message

### 3. Update Local SSH Config

The `update-ssh-config.sh` script fetches deployment data from the tracker and updates your `~/.ssh/config` file.

**Usage:**

**Basic usage:**
```bash
./update-ssh-config.sh
```

**With custom prefix:**
```bash
./update-ssh-config.sh --prefix "opk-"
```
This creates SSH hosts like: `opk-webserver-01`

**With custom identity file:**
```bash
./update-ssh-config.sh --identity-file ~/.ssh/my_opk_key
```

**Dry run (preview changes):**
```bash
./update-ssh-config.sh --dry-run
```

**Options:**
- `--prefix PREFIX` - Add prefix to host aliases (e.g., "opk-")
- `--identity-file FILE` - Path to SSH identity file (default: ~/.ssh/id_ecdsa)
- `--config FILE` - SSH config file to update (default: ~/.ssh/config)
- `--tracker-url URL` - Override tracker URL from .env
- `--tracker-user USER` - Override tracker username
- `--tracker-pass PASS` - Override tracker password
- `--no-backup` - Don't create backup of existing config
- `--dry-run` - Preview changes without applying
- `--help` - Show help message

**After updating, SSH to your hosts:**
```bash
ssh root@webserver-01
# or with prefix:
ssh root@opk-webserver-01
```

---

## Configuration

### Environment Variables (.env)

Copy `.env.example` to `.env` and configure:

```bash
# Tracker Server
TRACKER_URL="http://your-tracker-server:8080"
TRACKER_USER="admin"
TRACKER_PASS="your-password"

# Default Settings
DEFAULT_PRINCIPAL="root"

# OpenID Provider (required for deploy-opkssh.sh)
PROVIDER_ISSUER="https://auth.yourdomain.com"
PROVIDER_CLIENT_ID="your-client-id-here"
PROVIDER_EXPIRY="24h"
USER_EMAIL="your-email@yourdomain.com"
```

### Server Configuration (config.toml)

```toml
[server]
host = "0.0.0.0"
port = 8080

[auth]
mode = "basic"  # Auth mode: "none", "basic", or "oidc"
username = "admin"
password = "secure-password"

[ssh_config]
default_use_hostname = true
```

### Tracker Environment Variables

Set these in `docker-compose.yml` under `environment:`. They keep secrets out of `config.toml`.

| Variable | Purpose |
|----------|---------|
| `DATA_DIR` | Data directory, `/data` in the image |
| `BOOTSTRAP_ENCRYPTION_KEY` | Encryption key; wins over the config and `/data/encryption.key` |
| `GITHUB_API_TOKEN` | GitHub token for higher API rate limits |
| `OPKSSH_GOTIFY_TOKEN` | Gotify application token; wins over `notify.gotify.app_token` |
| `FORWARDED_ALLOW_IPS` | Proxy addresses whose `X-Forwarded-*` headers are trusted, see [HTTPS Behind a Reverse Proxy](#https-behind-a-reverse-proxy) |

### Gotify Notifications

The tracker can push events to a [Gotify](https://gotify.net) server. Notifications are off by default.

1. In Gotify, create an application (Apps, Create Application) and copy its token.
2. Add the section to `config.toml`:

   ```toml
   [notify.gotify]
   enabled = true
   url = "https://gotify.example.com"
   events = ["failed", "rolled_back", "stale", "new_release", "agent_reregistered",
             "agent_registered", "update_summary"]
   cooldown_minutes = 360
   summary_quiet_minutes = 60
   summary_max_delay_hours = 6
   ```

3. Pass the token in the environment variable `OPKSSH_GOTIFY_TOKEN`. It takes precedence over `app_token` in `config.toml`, so the token stays out of the file. Copy `.env.gotify.example` to `.env.gotify`, enter the token, and enable the `env_file` lines in `docker-compose.yml`:

   ```bash
   cp .env.gotify.example .env.gotify
   chmod 600 .env.gotify
   ```

4. Restart the tracker and click **Test notification** in the dashboard header. A toast shows whether Gotify accepted the message.

| Event | Sent when |
|-------|-----------|
| `failed` | A host reports status `failed`, from the bootstrap, the agent or `/report`. Also a failed provider expiry change or agent self-update. |
| `rolled_back` | An agent update failed and the agent restored the previous version. Also a provider expiry change or agent self-update that was undone. |
| `stale` | An agent has not checked in for `agent.stale_after_days`; sent once until it checks in again |
| `new_release` | GitHub has an opkssh release newer than the last one announced |
| `agent_reregistered` | The bootstrap replaced a host's agent or changed its schedule or version |
| `agent_registered` | A host that already had a deployment record got its first agent |
| `update_summary` | Hosts reported a new opkssh version or a new agent; one message per batch (see below) |

The same event for the same host is sent once per `cooldown_minutes` (default 360). A host that fails every night therefore sends one message per night, not one per retry. The cooldown is kept in memory and resets on restart. Set it to 0 to send every event.

Each event sends at most 20 messages per hour over all hosts. The tracker drops further messages of that event for the rest of the hour and logs one warning. A dropped message does not start the cooldown of its host.

`update_summary` lists the opkssh version changes hosts reported: updates, downgrades and first installs from the bootstrap. Hosts are grouped by version change, for example `0.20.0 → 0.21.0: 42 hosts`, with up to 30 host names per group. Failed and rolled-back reports appear only as a count, because they have their own messages. The message goes out when no change has come in for `summary_quiet_minutes` (default 60, range 1 to 1440). A nightly batch of agent updates therefore arrives as one message. If changes keep coming in, the message goes out once the oldest change is `summary_max_delay_hours` old (default 6, range 1 to 168). Pending changes are kept in `notify_state.json` and survive a restart. While the event is off, the tracker collects nothing.

Agent self-updates get their own section after the opkssh versions, for example `Agent 1.1.0 → 1.2.0: 40 hosts`. They count for the quiet period and the maximum delay like opkssh changes. Failed and rolled-back self-updates have their own `failed` and `rolled_back` messages. A deferred self-update sends nothing.

Expiry changes and self-updates have their own cooldown per host and their own hourly cap. An opkssh failure and an expiry failure on the same host therefore send two messages.

A config that lists `events` explicitly does not get `update_summary` automatically. Add `"update_summary"` to `events` to receive it.

`url` must start with `https://`. Message priorities per event go into `[notify.gotify.priority]` as integers from 0 to 10. See `config.toml.example` for all keys.

---

## OIDC Authentication Setup

The tracker supports three authentication modes:

### Mode: none
No authentication required. Use only for development.

### Mode: basic
HTTP Basic Auth with username/password (default). Session-based authentication makes logout work. Users authenticate once and receive a session cookie.

**How Basic Auth Logout Works:**
- On login, credentials are verified and a session is created
- Session cookie (`opkssh_session`) is used for subsequent requests
- Logout invalidates the session and redirects to a "Logged Out" page
- Browser credential cache is cleared via realm change technique

### Mode: oidc
OpenID Connect with your SSO provider using PKCE (Proof Key for Code Exchange).

> **Note:** The tracker reuses the same OIDC provider you configured for opkssh deployments in the `[deployment.provider]` section. This means you only need to configure one SSO provider, and it will be used for both SSH authentication (via opkssh) and tracker dashboard access.

**How OIDC Works:**
1. User clicks "Login" and is redirected to SSO provider
2. Tracker uses OIDC Discovery to fetch endpoints from `{issuer}/.well-known/openid-configuration`
3. User authenticates with SSO provider (using PKCE for security)
4. SSO redirects back with authorization code
5. Tracker exchanges code for tokens using PKCE code verifier
6. User email is verified against `allowed_emails` list
7. Session is created with secure cookie

**OIDC Discovery:** Only the issuer URL from `[deployment.provider]` is needed. All other endpoints (authorization, token, logout) are automatically discovered from the provider's well-known configuration.

#### OIDC Configuration

1. **Configure config.toml:**

```toml
[auth]
mode = "oidc"

[auth.oidc]
# Redirect URI must match exactly what's registered with SSO provider
redirect_uri = "https://your-tracker-domain/auth/callback"

# Only these emails can access the dashboard
allowed_emails = [
    "admin@example.com",
    "user@example.com"
]

# Session persistence (required for Docker)
session_file = "/data/sessions.json"

# Cookie security - set to false only for local development without HTTPS
secure_cookies = true
```

2. **Configure your OIDC Provider:**

Add the tracker's URLs to your existing opkssh OIDC client application. Since the tracker reuses the same client configured in `[deployment.provider]`, you just need to add additional redirect URIs.

**Client ID:** Use the same client ID from `[deployment.provider].client_id`

**Add these Redirect URIs to your OIDC client:**

| URL Type | Production | Local Development |
|----------|------------|-------------------|
| **Callback URL** | `https://your-tracker-domain/auth/callback` | `http://localhost:8080/auth/callback` |
| **Post-Logout URL** | `https://your-tracker-domain/auth/logged-out` | `http://localhost:8080/auth/logged-out` |

> **Important:** The `redirect_uri` in your `config.toml` must exactly match what's registered in your OIDC provider (including protocol, domain, and path).

**Example OIDC Provider Configuration (Pocket ID / Keycloak / etc.):**

```
Client ID: your-opkssh-client-id
Client Type: Public (no secret)
PKCE: Enabled (S256)
Grant Type: Authorization Code

Redirect URIs:
  - https://your-tracker-domain/auth/callback
  - http://localhost:8080/auth/callback  (for development)

Post-Logout Redirect URIs:
  - https://your-tracker-domain/auth/logged-out
  - http://localhost:8080/auth/logged-out  (for development)

Scopes: openid, email, profile
```

3. **SSO Logout (RP-Initiated Logout)**

The tracker supports proper SSO logout using RP-Initiated Logout:
- When user clicks "Logout", they are redirected to SSO provider's `end_session_endpoint`
- SSO provider terminates the session
- User is redirected back to tracker's `/auth/logged-out` page
- This prevents auto-login after logout

**Required SSO Provider Settings:**
- Enable RP-Initiated Logout (most providers support this)
- Register post-logout redirect URI: `https://your-tracker-domain/auth/logged-out`

4. **Docker Network Requirements**

For OIDC authentication to work in Docker, the container must be able to reach your SSO provider:

```yaml
# If using a custom network without internet access (e.g., for reverse proxy)
# Add a second network with IP masquerade enabled:
services:
  opkssh-tracker:
    networks:
      - your-internal-network     # For reverse proxy
      - internet-access           # For OIDC provider access

networks:
  your-internal-network:
    external: true
  internet-access:
    driver: bridge
    driver_opts:
      com.docker.network.bridge.enable_ip_masquerade: "true"
```

**Verify connectivity:**
```bash
docker exec -it opkssh-tracker python -c "import httpx; print(httpx.get('https://your-sso-provider/.well-known/openid-configuration').status_code)"
```

---

## Upgrading from Previous Versions

### Upgrading from 0.9 to 0.10

Version 0.10 reads the data files of 0.9 without conversion. Deployments, groups, history and `encryption.key` keep their content. Timestamps that 0.9 wrote without a time zone are read as UTC. The tracker adds `agent_tokens.json`, `notify_state.json`, `release_pins.json` and `opk_settings.json` to the data directory.

Most installations need no change to `config.toml`. The new validation and some settings that 0.9 ignored can still change the behaviour of an existing installation. Work through the steps below in order. Steps 1 to 3 happen before the switch, while 0.9 keeps running.

#### 1. Back up the installation

Stop the tracker and copy the whole installation as root. `encryption.key` is readable by root only, so a copy as a normal user misses it. Include `.env` if your compose file reads variables from it.

```bash
docker compose down
sudo tar czf tracker-backup-pre-0.10-$(date +%F).tar.gz data config.toml docker-compose.yml  # add .env if present
docker compose up -d          # 0.9 runs on while you check
```

The archive contains `encryption.key` and, in basic mode, the admin password. Store it like a secret. This archive is your way back to 0.9 (see [Rollback to 0.9](#rollback-to-09)).

#### 2. Run the check tool on a copy

The image contains a check tool. It copies the data directory and `config.toml` into its own temporary directory and runs every check on that copy. Run it with the image you are about to deploy:

```bash
sudo mkdir -p /tmp/tracker-copy
sudo cp -a data config.toml /tmp/tracker-copy/
sudo docker run --rm -v /tmp/tracker-copy:/check ghcr.io/basti-fantasti/opkssh-tracker:0.10.0 \
  python tools/check_migration.py --data /check/data --config /check/config.toml
sudo rm -rf /tmp/tracker-copy  # the copy holds encryption.key and host data
```

If your compose file sets `BOOTSTRAP_ENCRYPTION_KEY`, pass the same value to the check. Add `--env-file .env` to `docker run` if the value comes from `.env`. Otherwise export it and use `sudo --preserve-env=BOOTSTRAP_ENCRYPTION_KEY docker run -e BOOTSTRAP_ENCRYPTION_KEY ...`. A plain `sudo` drops exported variables. Without the key the tool reports `WARN encryption-key`, and `FAIL token-decrypt` if stored tokens carry credentials. The line `env` names the variables the check saw.

Each check prints one line with `OK`, `WARN` or `FAIL`. The exit code is 1 when at least one check fails. The tool prints no secrets. Add `--quiet-hosts` to hide hostnames and IPs.

Fix every `FAIL` before you switch to 0.10:

| Check | Meaning | Fix |
|-------|---------|-----|
| (tool exits with `--config ... is not a file`) | `config.toml` on the host is a directory. Docker creates one when the file to mount is missing, and 0.9 then ran on built-in defaults. 0.10 refuses to start. | Remove the directory, create the file from `config.toml.example` and review every setting. |
| `config` | `config.toml` is not valid TOML. 0.9 ran on built-in defaults in this case, which includes basic auth with `admin` / `changeme`. 0.10 refuses to start. | Fix the syntax. Then review every setting, because 0.9 ignored the file until now. |
| `config-constraints` | `bootstrap.token_expiry_hours` is not an integer from 1 to 24, or `bootstrap.enable_https_only` is not `true` or `false`. 0.10 would use `1` and `false`. | Set a valid value. |
| `config-validation`, `config-values` | A value the new validation rejects, or `auth.password` is still `changeme` in basic mode. The line names the key. | Set a valid value or a new password. |
| `provider-identity` | `deployment.provider.issuer` or `client_id` contains whitespace, quotes, a backslash, `#` or control characters, or the issuer is not an `https://` URL. 0.10 answers HTTP 503 to new bootstrap tokens and scripts. | Correct the value. The OIDC login keeps working either way. |
| `ssh-config` | A host record whose hostname, alias, IP or user fails validation or has surrounding whitespace. `/ssh-config` would skip it. | Correct the record in the 0.9 dashboard. |
| Any other check | A data file does not load, a value or record is not kept, or 0.10 does not start on the copy. | Restore the file from a backup, or open an issue with the tool output. |

Read every `WARN` line as well. `provider-expiry` shows a value that 0.10 replaces with `24h`. `agent-default` says whether bootstrap scripts install the agent.

#### 3. Review the configuration

Go through this table with your `config.toml` and your compose file. Each row is a change in behaviour that the check tool does not report as `FAIL`.

| What | 0.9 | 0.10 | Action |
|------|-----|------|--------|
| `config.toml` missing on the host | Docker mounts an empty directory, 0.9 runs on defaults | The tracker exits with an error and restarts in a loop | Make sure the file exists before `docker compose up`. |
| `deployment.provider.expiry` | Any value was written to new hosts | Only `12h`, `24h`, `48h`, `1week`, `oidc`, `oidc_refreshed`. Anything else, `never` and `oidc-refreshed` included, is logged and replaced with `24h`. | Set one of the six values. opkssh rejects `oidc-refreshed` and then refuses every login on the host. |
| `auto_update.policy` | Not present | Default `latest`. An invalid value counts as `paused`. | Read [Installs depend on the update policy](#installs-depend-on-the-update-policy). With `paused`, the bootstrap installs no new host. |
| `agent.enable_by_default` | Not present | `false` when the key is missing: bootstrap scripts install no agent unless the dialog asks for one | Keep it unset for the 0.9 behaviour. `config.toml.example` sets it to `true`: do not copy its `[agent]` section unchanged. |
| `agent.self_update.mode` | Not present | Default `on` | No action. 0.9 hosts have no agent. Set `paused` to hold agent updates back later. |
| `bootstrap.enable_https_only = true` | Ignored | Enforced: token creation returns HTTP 400 unless the tracker URL starts with `https://` | Open the dashboard over `https://`, or set the key to `false`. |
| `bootstrap.max_tokens_per_hour` | Ignored | Enforced per admin user (default 10). In basic mode all admins share one user name and one budget. More requests get HTTP 429. | Raise it if scripts create tokens. |
| `rate_limit.bootstrap_requests_per_hour` | Not present | 300 requests per hour to `/api/agent/*` per bootstrap token. One bootstrap run makes about 3 to 5 requests. | Raise it before you run one token on more than about 60 hosts within an hour. |
| `[notify.gotify] events` | Not present | A section that lists `events` does not get the new `update_summary` event | Add `"update_summary"` to `events` to receive it. |
| `FORWARDED_ALLOW_IPS` (environment) | Unset meant: trust forwarded headers from `127.0.0.1` | Unset means: trust no proxy | Set it if the tracker runs without Docker behind a proxy on the same host, or uses `network_mode: host`. See [HTTPS Behind a Reverse Proxy](#https-behind-a-reverse-proxy). Docker installs with a bridge network see no change. |
| Unknown keys | Ignored silently | Logged as a warning in `[auto_update]`, `[agent]`, `[bootstrap]`, `[rate_limit]`, `[github]` and `[notify.gotify]` | Fix the typo the log names. |

##### Installs depend on the update policy

0.9 let each host download the newest opkssh release from GitHub. In 0.10 the tracker picks the version and supplies the SHA-256 of the binary and of the installer script. The bootstrap installs only what the tracker verified.

- `latest`: new hosts get the newest release that is at least `min_release_age_days` old (default 3). A release from yesterday is not installed yet.
- `pinned`: new hosts get `pinned_version`.
- `paused`, or an invalid policy: the bootstrap installs no new host. It stops with "Tracker update policy is paused".

The tracker container needs outbound HTTPS to `api.github.com` and `raw.githubusercontent.com`. Without the second host the bootstrap stops with "The tracker could not fetch and pin install-linux.sh" (reason `installer_unavailable`).

##### API clients and scripts

Check every script or tool that calls the tracker API:

- State-changing dashboard endpoints require the header `X-Requested-With: opkssh-dashboard`. Requests without it get HTTP 403. See [API Documentation](#api-documentation) for the list of endpoints.
- In OIDC mode the admin API accepts only a browser session. The JWT that 0.9 bootstrap scripts carried is refused.
- `POST /report` and `PATCH /reports/{hostname}` reject invalid values with HTTP 422. Examples: a user like `user@domain`, an alias with characters outside letters, digits, `.`, `_` and `-`, or an invalid IP.
- `GET /ssh-config` returns HTTP 400 for an `identity_file` with spaces or quotes and for a `prefix` outside letters, digits, `.`, `_` and `-`.
- `DELETE /reports/{hostname}` also deletes the host's history and revokes its agent. `DELETE /reports` clears all history and revokes every agent.
- A reverse proxy that allows only some paths for host networks must also allow `/api/agent/*`. The 0.10 bootstrap reports there instead of `/report`.

`deploy-opkssh.sh`, `report-opkssh.sh` and `update-ssh-config.sh` keep working in basic and none mode. Use the copies from this release: `update-ssh-config.sh` from 0.9 writes an HTTP error body into `~/.ssh/config`. The image serves them at `/api/scripts/{name}`, and the companion repository has them in `deployment-scripts/`. Hosts that run `report-opkssh.sh` from cron with values 0.10 rejects get HTTP 422 on every run. Correct the values on those hosts.

##### Data files

0.10 writes every data file with mode 0600 through a temporary file and a rename. Consequences:

- Backup or monitoring jobs that read `data/` as a user other than root fail after the first write. Run them as root.
- The tracker needs write access to the `data` directory itself. Mount the directory, not single files.

#### 4. Switch to 0.10

Change the image tag in `docker-compose.yml` to `ghcr.io/basti-fantasti/opkssh-tracker:0.10.0`, then:

```bash
docker compose pull
docker compose up -d
docker compose logs --tail 100 opkssh-tracker
```

The log must show `Loaded configuration from` and no line with `ERROR`. Each `Invalid ...` line names a key and the value 0.10 uses instead. For `issuer` and `client_id` the value is kept and bootstrap tokens are refused. Fix the key and restart. In `curl -s https://tracker.example.com/health` the field `version` must be `0.10.0`.

The 0.9 compose file sets `start_period: 5s` in the healthcheck. Raise it to `30s`, which the 0.10 image also uses.

#### 5. Change the admin password (basic mode)

In basic auth mode, bootstrap scripts generated by 0.9 contained the admin password in plain text. Each host that ran such a script may still hold a copy, for example in a shell history, a log or a saved script. Change `auth.password` in `config.toml` after the upgrade and restart the tracker. Scripts generated by 0.10 contain no credentials.

#### 6. Create new bootstrap commands

Do not reuse bootstrap commands created with 0.9. Create new ones in the dashboard:

- In OIDC mode, 0.9 scripts carried a JWT. 0.10 rejects it, so those scripts cannot report.
- Non-interactive tokens from 0.9 without an SSH user set `deployment.default_principal` (usually `root`) as the user of every host they run on.
- Tokens from 0.9 carry no auto-update setting.

#### 7. Install the agent on existing hosts

The upgrade changes nothing on the hosts. The tracker does not contact them, and hosts set up by 0.9 have no agent. The Agent column shows `-` for them.

A host gets the auto-update agent when you run a new bootstrap command on it. Choose "Set up auto-update" in the bootstrap dialog, or menu option 4 on the host. Before the first run, decide on the update policy (step 3): the agent installs the target version in its first nightly run.

A bootstrap run over an installed agent keeps the agent's schedule unless the token sets one. The dashboard sends the time only if you change the **Daily check time** field. API callers send `schedule` to change it.

The bootstrap warns when `/usr/local/sbin` is not owned by root alone and when `/etc/opk/providers` has no single row for the tracker's provider. It changes nothing in either case. See [Host requirements](#host-requirements) and [What the agent changes](#what-the-agent-changes).

#### 8. Image tags

`ghcr.io/basti-fantasti/opkssh-tracker:latest` points at the newest release. To stay on one version, use its tag, for example `:0.10.0`.

#### Rollback to 0.9

Restore the backup from step 1. Then pin the 0.9 image, because `latest` now points at 0.10:

```bash
docker compose down
sudo rm -rf data config.toml docker-compose.yml
sudo tar xzf tracker-backup-pre-0.10-<date>.tar.gz
# in docker-compose.yml: image: ghcr.io/basti-fantasti/opkssh-tracker:0.9.0
docker compose up -d
```

Everything 0.10 recorded after the switch is lost: reports, history, groups changed in the dashboard and agent registrations. Hosts that got an agent under 0.10 keep it. Their check-ins fail against 0.9 and they change nothing. Remove the agent there with `opkssh-agent uninstall`.

Starting 0.9 on the data that 0.10 wrote also works in most cases, but 0.9 cannot use bootstrap tokens created by 0.10.

### Migration from v0.7.x to v0.8.x (Authentication Changes)

Version 0.8.0 introduces a new authentication configuration format. If you're upgrading from an older version, follow this guide.

#### Old Configuration Format (v0.6.x - v0.7.x)

```toml
[auth]
enabled = true        # REMOVED - no longer used
username = "admin"
password = "secret"
```

#### New Configuration Format (v0.8.x+)

```toml
[auth]
mode = "basic"        # NEW - replaces "enabled" (options: "none", "basic", "oidc")
username = "admin"
password = "secret"

# NEW - Required only for mode = "oidc"
[auth.oidc]
redirect_uri = "https://your-tracker-domain/auth/callback"
allowed_emails = ["admin@example.com"]
session_file = "/data/sessions.json"
secure_cookies = true
```

#### Migration Steps

1. **Open your `config.toml`**

2. **Replace the `[auth]` section:**

   | Old Setting | New Setting | Notes |
   |-------------|-------------|-------|
   | `enabled = true` | `mode = "basic"` | For HTTP Basic Auth |
   | `enabled = false` | `mode = "none"` | No authentication |
   | *(new)* | `mode = "oidc"` | For SSO login |

3. **For Basic Auth users** (most common):
   ```toml
   # Before (v0.7.x)
   [auth]
   enabled = true
   username = "admin"
   password = "your-password"

   # After (v0.8.x)
   [auth]
   mode = "basic"
   username = "admin"
   password = "your-password"
   ```

4. **For OIDC users** (new feature):
   ```toml
   [auth]
   mode = "oidc"

   [auth.oidc]
   redirect_uri = "https://your-tracker-domain/auth/callback"
   allowed_emails = ["your-email@example.com"]
   session_file = "/data/sessions.json"
   secure_cookies = true
   ```

5. **Restart the container:**
   ```bash
   docker-compose restart
   ```

#### Quick Reference: What Changed

| Change | Action Required |
|--------|-----------------|
| `enabled = true/false` removed | Replace with `mode = "basic"` or `mode = "none"` |
| New `mode` setting | Add `mode = "basic"`, `"oidc"`, or `"none"` |
| New `[auth.oidc]` section | Add only if using OIDC authentication |
| Logout now works properly | No action needed - automatic improvement |

#### Verify Migration

After updating, verify the server starts correctly:
```bash
docker-compose logs -f | head -50
```

Look for:
- `Auth mode: basic` or `Auth mode: oidc` - confirms new config is loaded
- No errors about missing configuration keys

---

## API Endpoints

The tracker server provides the following REST API endpoints:

### `POST /report`
Submit a deployment report.

**Requires authentication if enabled.**

**Request body:**
```json
{
  "hostname": "webserver-01",
  "alias": "web-prod",
  "ip": "192.168.1.100",
  "user": "root",
  "group": "production",
  "status": "success",
  "opkssh_version": "0.3.0",
  "os_info": "Debian 12",
  "error": ""
}
```

### `GET /reports`
Get all deployment reports.

**Requires authentication if enabled.**

**Query parameters:**
- `group` - Filter by group name (optional)

**Response:**
```json
[
  {
    "hostname": "webserver-01",
    "alias": "web-prod",
    "ip": "192.168.1.100",
    "user": "root",
    "group": "production",
    "status": "success",
    "opkssh_version": "0.3.0",
    "os_info": "Debian 12",
    "timestamp": "2025-01-15T10:30:00Z",
    "error": ""
  }
]
```

### `GET /reports/{hostname}`
Get a specific deployment report by hostname.

**Requires authentication if enabled.**

### `PATCH /reports/{hostname}`
Update fields of a deployment report: `hostname`, `alias`, `ip`, `user`, `group`, `ssh_agent`, `ip_locked`, `user_locked`.
Fields not in the body stay as they are.

**Requires authentication if enabled** and the header `X-Requested-With: opkssh-dashboard`.

Lock flags for `ip` and `user`:
- A new value that differs from the stored one sets `<field>_locked` to `true`. Agent check-ins then keep the stored value.
- An empty string (`"ip": ""`) empties the stored value and sets `<field>_locked` to `false`. The next agent check-in fills the field again.
- `"ip_locked": false` without `ip` unlocks the field and keeps its value.
- An explicit `<field>_locked` in the body overrides the automatic flag. An empty value is the exception: `{"ip": "", "ip_locked": true}` stores `ip_locked: false`, because a lock on an empty field pins nothing.

The dashboard behaves differently when you clear a field.
It sends only `<field>_locked: false`, so the stored value stays until the host reports.

### `DELETE /reports/{hostname}`
Delete a deployment report and its history, and revoke the host's auto-update agent.

**Requires authentication if enabled.**

### `GET /ssh-config`
Generate SSH config for all successful deployments.

**Requires authentication if enabled.**

**Query parameters:**
- `identity_file` - SSH identity file path (default: ~/.ssh/id_ecdsa)
- `prefix` - Prefix for host aliases (optional)
- `use_hostname` - Use hostname instead of IP (default: true)
- `group` - Filter by group name (optional)

**Response:** OpenSSH config format text

A host that reported no IP (empty or `unknown`) gets no `Host` block in IP mode. The config shows `# skipped <host>: no IP` in its place. In hostname mode the host stays in the config with the comment `# IP: none`.

### `GET /api/groups`
List all groups with deployment counts and colors.

**Requires authentication if enabled.**

**Response:**
```json
[
  {
    "name": "production",
    "color": "#4CAF50",
    "description": "",
    "count": 5
  }
]
```

### `PUT /api/groups/{name}`
Rename a group or update its color/description.

**Requires authentication if enabled** and the header `X-Requested-With: opkssh-dashboard`.

**Request body:**
```json
{
  "new_name": "prod-servers",
  "color": "#2196F3",
  "description": "Production servers"
}
```

### `DELETE /api/groups/{name}`
Delete a group. Associated deployments become "Ungrouped".

**Requires authentication if enabled** and the header `X-Requested-With: opkssh-dashboard`.

### `GET /health`
Health check endpoint (no authentication required).

`last_write_error` is `null` until a data file write fails. After a failure it holds the time and a short reason, for example `{"at": "2026-12-24T10:00:00+00:00", "reason": "OSError: No space left on device"}`. It shows no paths and no data. The value stays until the tracker restarts, so a monitor sees a failure even after later writes succeeded. The endpoint still answers 200: alert on the field, not on the status code.

### `GET /`
Web dashboard showing all deployments with statistics.

### Authentication Endpoints

#### `GET /auth/login`
Initiates authentication flow.
- **Basic mode**: Shows login form or processes credentials
- **OIDC mode**: Redirects to SSO provider's authorization endpoint

#### `GET /auth/callback`
OIDC callback endpoint (OIDC mode only).
- Receives authorization code from SSO provider
- Exchanges code for tokens using PKCE
- Creates session and redirects to dashboard

#### `GET /auth/logout`
Terminates user session.
- **Basic mode**: Invalidates session, shows logged-out page
- **OIDC mode**: Redirects to SSO provider's `end_session_endpoint` for full logout

#### `GET /auth/logged-out`
Post-logout landing page. Displayed after successful logout from SSO provider.

---

## Troubleshooting

### Server Issues

**Container won't start:**
```bash
# Check logs
docker-compose logs

# Check if port is already in use
netstat -tulpn | grep 8080

# Check config file syntax
cat config.toml
```

**Can't access web dashboard:**
- Verify the server is running: `docker-compose ps`
- Check firewall rules: `sudo ufw status`
- Verify port binding: `netstat -tulpn | grep 8080`

**Authentication failures:**
- Verify credentials in `config.toml`
- Verify credentials in `.env` match server config

### Client Script Issues

**"Missing required configuration variables":**
- Ensure `.env` file exists
- Verify all required variables are set in `.env`
- Check variable names match exactly (case-sensitive)

**"opkssh is not installed":**
- The deployment script installs opkssh automatically
- For report script, opkssh must already be installed
- Verify with: `which opkssh`

**SSH config not updating:**
- Check tracker URL is accessible: `curl http://tracker:8080/health`
- Verify authentication credentials
- Try with `--dry-run` first to preview changes
- Check `~/.ssh/config` permissions: `ls -la ~/.ssh/config`

**"Authentication failed":**
- Verify `TRACKER_USER` and `TRACKER_PASS` in `.env`
- Verify they match `config.toml`
- Check auth mode in config: `[auth] mode = "basic"` or `"oidc"`

### OIDC Issues

**"Connect timeout" or "Connection refused" during login:**
- Container cannot reach SSO provider
- Check Docker network configuration (see [Docker Network Requirements](#docker-network-requirements))
- Verify DNS resolution: `docker exec opkssh-tracker nslookup your-sso-provider`
- Test connectivity: `docker exec opkssh-tracker curl -I https://your-sso-provider`

**"Access denied for email@example.com":**
- Email not in `allowed_emails` list in config.toml
- Add the email to the list and restart the container

**"Invalid state parameter" or "Invalid code verifier":**
- PKCE verification failed - usually means cookies expired
- Clear browser cookies and try again
- Check that `redirect_uri` matches exactly (including trailing slashes)

**Logout redirects back to logged-in state:**
- SSO provider session still active
- Ensure RP-Initiated Logout is configured (see [SSO Logout](#sso-logout-rp-initiated-logout))
- Register post-logout redirect URI with your SSO provider

**"No matching key found in JWKS":**
- Token signing key not found in provider's JWKS
- Clear the OIDC cache by restarting the container
- Check if your SSO provider rotated keys recently

### Network Issues

**Can't reach tracker from clients:**
```bash
# Test connectivity
curl http://your-tracker-server:8080/health

# With authentication
curl -u admin:password http://your-tracker-server:8080/health

# Check DNS resolution
nslookup your-tracker-server

# Check network route
traceroute your-tracker-server
```

---

## Security Considerations

1. **Change the default password** in `config.toml` before the first start.
2. **Use HTTPS**: run the tracker behind a reverse proxy with TLS and set `bootstrap.enable_https_only = true`. Agents send their token on every check-in. See [HTTPS Behind a Reverse Proxy](#https-behind-a-reverse-proxy).
3. **Firewall rules**: restrict access to port 8080 to the proxy and known clients.
4. **Keep secrets out of version control**: `.env`, `config.toml` and the `data` directory.
. **Proxy logs**: the bootstrap URL carries the token in its query string. Mask query strings in the proxy log.
7. **Change the admin password after upgrading from 0.9** in basic mode. See [Upgrading from 0.9 to 0.10](#upgrading-from-09-to-010).

---

## Support

For issues, questions, or contributions, open an issue in this repo.

---

## License

See LICENSE file for details.
