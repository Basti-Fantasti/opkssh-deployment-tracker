# Changelog

## [0.10.0] - 2026-12-27

### Upgrade notes
Follow [Upgrading from 0.9 to 0.10](README.md#upgrading-from-09-to-010)
step by step. It has the backup, the check, a table of every changed
setting and the rollback. In short:
- Back up `data`, `config.toml` and the compose file as root.
  `encryption.key` is readable by root only.
- Run `tools/check_migration.py` from the 0.10.0 image on a copy of the
  installation. Fix every `FAIL` line first. Pass `BOOTSTRAP_ENCRYPTION_KEY`
  to the check if your compose file sets it.
- A `config.toml` that does not parse stops the tracker. So does a missing
  one under Docker, which mounts an empty directory in its place. 0.9 ran on
  built-in defaults in both cases, including basic auth with
  `admin` / `changeme`.
- `deployment.provider.expiry` accepts only `12h`, `24h`, `48h`, `1week`,
  `oidc` and `oidc_refreshed`. Other values, `never` and `oidc-refreshed`
  included, are logged and replaced with `24h`. opkssh rejects
  `oidc-refreshed` and then refuses every login on the host.
- Invalid `deployment.provider.issuer` or `client_id` values make new
  bootstrap tokens and scripts return HTTP 503. The OIDC login keeps the
  value.
- `bootstrap.token_expiry_hours` outside 1 to 24 becomes 1.
  `bootstrap.enable_https_only = true` and `bootstrap.max_tokens_per_hour`
  are now enforced. 0.9 ignored both.
- `auto_update.policy` defaults to `latest`. The bootstrap installs only
  releases the tracker verified. With `paused`, or an invalid policy, it
  installs no new host. The tracker needs outbound HTTPS to
  `api.github.com` and `raw.githubusercontent.com`.
- Without `agent.enable_by_default` the default is `false`: bootstrap
  scripts install no agent unless asked. `config.toml.example` sets it to
  `true`.
- A `[notify.gotify]` section that lists `events` does not get the new
  `update_summary` event. Add it to `events` to receive it.
- `FORWARDED_ALLOW_IPS` unset now trusts no proxy. 0.9 trusted
  `127.0.0.1`. Set it if the tracker runs without Docker behind a proxy on
  the same host, or uses `network_mode: host`.
- API clients: state-changing dashboard endpoints need the header
  `X-Requested-With: opkssh-dashboard`. Invalid report values get HTTP 422,
  invalid `/ssh-config` parameters HTTP 400. `DELETE /reports/{hostname}`
  also deletes the host's history and revokes its agent.
- Use `update-ssh-config.sh` from this release. The 0.9 copy writes an HTTP
  error body into `~/.ssh/config`.
- Data files are written with mode 0600. Backup jobs that read `data` must
  run as root.
- In basic auth mode, bootstrap scripts from 0.9 contained the admin
  password in plain text. Change `auth.password` after the upgrade.
- Create new bootstrap commands. 0.10 rejects the JWT that 0.9 scripts
  carried in OIDC mode, so those scripts cannot report. Non-interactive
  tokens from 0.9 without an SSH user set `default_principal` as the user
  of every host.
- Existing hosts keep working, and the upgrade changes nothing on them. They
  get the auto-update agent only when the bootstrap runs on them again.
  Until then the dashboard shows `-` in the Agent column.
- Agents older than 1.1.0 (pre-release builds of 0.10) cannot update
  themselves. The dashboard marks them `needs bootstrap`. Run the bootstrap
  on those hosts once more.
- A bootstrap re-run keeps the schedule of an installed agent unless the
  token sets one.
- The bootstrap warns when `/usr/local/sbin` is not owned by root alone, or
  when `/etc/opk/providers` has no single row for the tracker's provider.
  Self-update or the managed expiry stay off on that host until it is
  fixed. The bootstrap changes nothing in either case.

### Added
- Auto-update agent `opkssh-agent`, installed by the bootstrap. It runs
  daily from a systemd timer, or from cron on hosts without systemd. It asks
  the tracker for the target version and installs it. It checks the result
  and rolls back on failure. A rolled-back version is blocked on that host.
  Commands: `opkssh-agent run`, `status`, `uninstall`.
- Update policy in `[auto_update]`: `latest` (newest release at least
  `min_release_age_days` old, never a downgrade), `pinned` (one version,
  downgrades included) or `paused`. An invalid value counts as `paused`.
- Per-host agent tokens (`opka_<id>.<secret>`). Every check-in returns a new
  token. The tracker stores only SHA-256 hashes. The agent keeps the
  previous token in `token.prev` and retries with it once, so a tracker
  restored from a slightly older backup keeps working.
- Bootstrap dialog: "Auto-update agent" (ask on the host, set up, none) and
  "Daily check time".
- Bootstrap menu: "Set up auto-update / change schedule", "Remove
  auto-update" and "Uninstall opkssh completely". The full uninstall
  archives the opkssh files to `/var/backups`, checks sshd before and after
  the change and restores the files if sshd fails.
- Dashboard: Agent column (`active`, `outdated`, `stale`, `revoked`, `-`)
  with last seen and blocked versions in the tooltip, a Revoke button per
  row and the policy badge in the header. New status badges `rolled_back`
  and `uninstalled`.
- Gotify notifications for `failed`, `rolled_back`, `stale`,
  `new_release`, `agent_registered` and `agent_reregistered`, with a
  cooldown per host and event and a cap of 20 messages per event and hour.
  The token can come from `OPKSSH_GOTIFY_TOKEN`. A "Test notification"
  button sits in the dashboard header.
- Admin API `GET /api/agents` and `POST /api/agents/{id}/revoke`. Host API
  under `/api/agent/*` for the bootstrap and the agent.
- Rate limits for bootstrap token creation (`bootstrap.max_tokens_per_hour`,
  now enforced) and for host requests per token.
- `server/tools/check_migration.py` checks a copy of an existing
  installation against this version.
- `/health` reports the version and `last_write_error`.
- `FORWARDED_ALLOW_IPS` sets the proxy addresses whose forwarded headers
  are trusted.
- An alias may hold up to 8 SSH `Host` patterns separated by spaces, for
  example `app-logs logs`. `/ssh-config` writes them on one `Host` line.
  Each pattern allows letters, digits, `.`, `_` and `-`, up to 64 characters.
  Runs of spaces become one space, and a repeated pattern is written once.
- The dashboard edit of IP or SSH user locks that field against agent
  check-ins. Clearing the field and saving unlocks it.
- Gotify event `update_summary`: one message that lists the opkssh version
  changes hosts reported, grouped by version change. It is sent once no
  change has come in for `notify.gotify.summary_quiet_minutes` (default 60),
  at the latest `summary_max_delay_hours` (default 6) after the first
  change. A nightly batch of updates becomes one message.
- Managed provider expiry. Admins set the expiry of the tracker's provider
  row in `/etc/opk/providers` globally, per group or per host in the
  dashboard. The most specific level wins. Agents apply it in their nightly
  run and keep owner and mode of the file. A failed check restores the
  previous file. Settings live in `data/opk_settings.json`. Changes write
  `expiry-setting` and `expiry` history events.
- Dashboard: an `Expiry` header chip, an expiry select per group in Manage
  Groups and an Expiry column. A click on a cell sets the host's value. The
  cell shows `24h → 1week (pending)` until the agent applied the change.
- Agent self-update with signature check. The image carries the agent
  signed with the release key. Hosts verify the SHA-256, the signature
  (`ssh-keygen -Y verify`), `bash -n`, the version line and a self-test
  before they install it. A failed check after the install restores the
  previous agent. Failed versions are blocked in
  `/var/lib/opkssh-agent/failed_agent_versions`.
- `[agent.self_update]` with `mode` (`on`, `canary`, `paused`) and
  `canary_hosts`.
- `opkssh-agent --self-test CONF_DIR`. `opkssh-agent status` shows the
  provider expiry, the signer list, self-update support and blocked agent
  versions.
- Agent sub-labels in the dashboard: `update pending`, `held back`,
  `update blocked`, `update deferred`, `self-update unsupported` and
  `needs bootstrap`.
- Gotify `failed` and `rolled_back` messages for failed provider expiry
  changes and agent self-updates. A deferred self-update sends nothing.
- `update_summary` lists successful agent self-updates in their own
  section, for example `Agent 1.1.0 → 1.2.0: 40 hosts`.

### Changed
- `server/main.py` is split into modules (`settings`, `stores/`, `routes/`,
  `ui/`, `bootstrap/`). The bootstrap script is a shell template with a
  shared library `lib-opkssh.sh`.
- The SSH config bar sits above the deployment list. Its download uses the
  active group filter.
- The "Failed" counter counts only `failed` and `rolled_back`.
- The dashboard shows times in the browser's time zone. The tooltip adds
  the UTC time.
- Timestamps without a UTC offset, as 0.9 wrote them, are read as UTC.
  If 0.9 ran with a non-UTC `TZ`, the times 0.9 set itself shift by that
  offset: token usage, history events and report times without a client
  timestamp. A host's report time is correct again after its next report.
- The `# Generated:` header of `/ssh-config` and of the bootstrap script
  shows UTC, for example `2026-01-01 12:05:09 UTC`. `/health` returns its
  `timestamp` in UTC with an offset.
- `/ssh-config` in hostname mode now lists hosts that reported no IP, with
  the comment `# IP: none`. In IP mode these hosts get no `Host` block. The
  config shows `# skipped <host>: no IP` in its place.
- When two hosts share a `Host` pattern, `/ssh-config` keeps both blocks and
  puts `# warning: duplicate Host pattern <name>` above the later one. ssh uses
  the first matching block.
- Deleting a host revokes its agent. A host with an active agent cannot be
  renamed in the dashboard.
- Startup and shutdown run in a FastAPI lifespan handler instead of the
  deprecated `@app.on_event`. Background tasks are cancelled on shutdown.

### Fixed
- `update-ssh-config.sh` checks the HTTP status of `/ssh-config`. Before, an
  error response such as HTTP 400 ended up in the managed section of
  `~/.ssh/config`.
- The deployment table fits on screens from 1470 px wide. The Agent and
  Expiry cells use two lines, and long hostnames wrap at their dots. Before,
  the Expiry and OS columns could sit hidden under the Actions column and
  the agent label was cut off. A shade at the right edge marks hidden
  columns on narrower screens.
- The stylesheet URL carries a hash of its content. Browsers load the new
  stylesheet after an upgrade instead of a cached old one.
- Reports now write deployment history events. Before, the history stayed
  empty.
- The bootstrap's ERR trap was disabled before `main` ran, so failures were
  never reported. An abort now reports `failed` with line and command.
- The bootstrap installs the version it shows. Before, `install-linux.sh`
  from `main` always installed the latest release.
- The SSH config download ignored the group filter.
- The "Failed" counter counted every status other than `success`.
- The tracker writes its data files, sessions and `encryption.key` with mode
  0600, also when it rewrites an existing file. Before, any local user could
  read them on a host that bind-mounts the data directory.
- Bootstrap tokens from 0.9 with timestamps without an offset no longer stop
  the hourly token cleanup and token validation with a `TypeError`. A token
  whose expiry does not parse counts as expired and is removed.
- Hosts whose 0.9 alias contains several space-separated names are no longer
  left out of `/ssh-config` after the upgrade.
- A non-interactive bootstrap token without an SSH user no longer sets every
  host's user to `root`. A host the tracker knows keeps its recorded user, in
  the report and in the agent's `agent.conf`. A new host gets
  `default_principal`. A recorded user that is not a valid login name is
  replaced by `default_principal`, with a warning.
- The interactive "SSH user" prompt defaults to the user recorded on the
  tracker instead of `default_principal`.
- opkssh-agent and the bootstrap no longer kill sshd on hosts with an active
  `ssh.socket` or `sshd.socket` and `Accept=no`. OpenSSH 9.2 on
  Debian 12 exits on a reload there. It cannot bind port 22, which systemd
  holds. sshd is now restarted instead of reloaded. The socket and
  open sessions stay.
- After every sshd reload the agent and the bootstrap check that sshd still
  runs. If it exited, they start it again and report an error only if it
  stays down.
- opkssh-agent and the bootstrap no longer break SSH logins on hosts where
  `ssh.socket` (or `sshd.socket`) has `Accept=yes`, as on Debian 11 with the
  socket enabled. There, systemd starts one sshd per connection. Restarting
  `ssh.service` stopped the socket, and systemd then removed `/run/sshd`.
  Every new login failed with "Missing privilege separation directory".
  On these hosts the agent and the bootstrap now only run `sshd -t`, because
  each new connection reads the new configuration. When sshd is down they
  start the socket, never `ssh.service`.
- A failed fresh install by the bootstrap is undone, also on SIGHUP, SIGINT
  and SIGTERM. The report says "rolled back, opkssh is not installed" or
  "rollback incomplete".

### Security
- Bootstrap scripts contain no admin credentials. They authenticate with a
  scoped bootstrap token that allows only host requests. 0.9 bootstrap JWTs
  are no longer accepted.
- Agent tokens act only for their own hostname. Host tokens are refused on
  admin routes, and admin credentials are refused on host routes. Tokens
  never appear on a command line.
- Downloads are hardened. The bootstrap and the agent check the SHA-256 of
  the release binary against the GitHub digest. They run `install-linux.sh`
  from the release tag instead of `main`. Digests and installer hashes are
  pinned on first sight in `release_pins.json`. A release whose digest
  changes later is not offered.
- Host-reported values are validated before they reach the dashboard or an
  SSH config. Dashboard output is HTML-escaped.
- State-changing dashboard requests need the header
  `X-Requested-With: opkssh-dashboard`. Cross-site requests are refused.
- Bootstrap tokens in query strings are masked in the access log.
- Agent files are signed with an SSH key that stays on the maintainer's
  machine. Every host checks the signature against its own
  `allowed_signers` before it installs an agent. A compromised tracker
  cannot push its own agent this way. A bootstrap run still executes the
  tracker's script as root.
- The bootstrap does not replace an `allowed_signers` file that holds other
  keys. It stops and explains the manual steps.

## [0.9.0] - 2026-06-01

### Added
- **Clickable column sorting on the dashboard** — sort the deployment table by hostname
  or by group by clicking the column header. The selected column and direction persist
  across page reloads, and "Ungrouped" always sorts last.

### Changed

#### Dashboard and Auth Page Redesign
Full visual refresh of the web UI, working with the existing vanilla-CSS stack — no
framework added, no functionality changed.

- **Shared stylesheet**:
  - All five pages (dashboard, login, access-denied, logout, logged-out) now link a
    single stylesheet served from `GET /static/app.css` instead of each embedding its
    own `<style>` block — removes the duplicated CSS that had drifted between pages
  - Design tokens (CSS custom properties) for colours, surfaces, shadows, and radii
  - One indigo accent colour; green and red are reserved for success/failure only
  - `Outfit` display font with a system fallback; tabular figures for the data table,
    stat counters, and timestamps
  - Branded SVG favicon served from `GET /static/favicon.svg`

- **Responsive and accessibility fixes**:
  - Added `charset` and `viewport` meta tags to every page — the dashboard is now
    usable on mobile (previously rendered at desktop width with no viewport tag)
  - Deployment table wrapped for horizontal scrolling on small screens
  - Visible keyboard focus rings and pressed-state feedback on interactive elements
  - Centred auth pages use `100dvh` to avoid the mobile-browser viewport jump

- **Interaction polish**:
  - Replaced all native `alert()`/`confirm()`/`prompt()` calls with non-blocking
    toasts and styled in-page dialogs
  - Deployment status shown as a coloured pill badge instead of plain red/green text
  - Timestamps rendered in a readable format with the raw value in the tooltip
  - Composed empty state with a call to action when no deployments exist
  - Single-row group reassignment updates the badge in place instead of reloading

### Fixed

#### Bootstrap and report persistence
- Re-reporting a host no longer clears its alias or group. An empty alias or group in an
  incoming report now keeps the previously stored value — clearing is done from the
  dashboard, not by sending an empty report.
- Bootstrap tokens now carry the preset group and non-interactive overrides through to the
  generated script; previously these were silently dropped.
- The bootstrap script fetches the host's existing alias and group from the tracker before
  reporting, and preserves the group when re-run on an already-tracked host.
- The interactive "Hostname alias" prompt now defaults to the alias already recorded on the
  tracker (falling back to the hostname), so re-running bootstrap no longer resets a
  customized alias.

#### UI
- Login page CSS no longer renders broken: the page previously emitted literal `{{`/`}}`
  braces because the template was returned without being formatted; moving styles to the
  external stylesheet resolves it.

## [0.8.0] - 2026-01-13

### Added

#### OIDC Authentication with SSO Login
Full OpenID Connect authentication support using PKCE (Proof Key for Code Exchange).

- **OIDC Authentication Flow**:
  - Reuses the same SSO provider configured for opkssh deployments (`[deployment.provider]`)
  - Automatic OIDC Discovery via `{issuer}/.well-known/openid-configuration`
  - PKCE-based authorization code flow (S256 challenge method)
  - Email-based access control via `allowed_emails` configuration
  - Secure session management with encrypted cookies
  - Support for any OIDC-compliant provider (Pocket ID, Keycloak, Auth0, etc.)

- **SSO Logout (RP-Initiated Logout)**:
  - Proper logout flow that terminates both local and SSO sessions
  - Redirects to SSO provider's `end_session_endpoint` with `id_token_hint`
  - Post-logout redirect back to tracker's `/auth/logged-out` page
  - Prevents auto-login after logout

- **Session-Based Basic Auth**:
  - Basic Auth mode now uses session cookies for proper logout support
  - Login creates a session instead of relying on browser credential cache
  - Logout invalidates session and shows "Logged Out" page
  - Browser credential cache cleared via realm change technique

- **New Authentication Modules**:
  - `auth.py`: OIDC authentication handler with PKCE, token validation, session management
  - `session_store.py`: Thread-safe session store with file-based persistence and automatic expiry cleanup

- **New API Endpoints**:
  - `GET /auth/login` - Initiates authentication (Basic form or OIDC redirect)
  - `GET /auth/callback` - OIDC callback for authorization code exchange
  - `GET /auth/logout` - Terminates session (local or SSO logout)
  - `GET /auth/logged-out` - Post-logout landing page
  - `GET /auth/clear-credentials` - Clears browser credential cache (Basic mode)

- **Configuration Options** (`[auth.oidc]` section):
  - `redirect_uri` - OIDC callback URL (must match SSO provider registration)
  - `allowed_emails` - Email allowlist for access control
  - `session_file` - Path to session persistence file (default: `/data/sessions.json`)
  - `secure_cookies` - Enable secure cookie flag (set `false` for local dev without HTTPS)

- **Docker Updates**:
  - Dockerfile now includes `auth.py` and `session_store.py` modules
  - Dependencies updated: `httpx`, `authlib`, `PyJWT`, `itsdangerous`
  - Multi-network example for containers needing internet access for OIDC

- **OIDC Provider Configuration Requirements**:
  - Add Callback URL to your OIDC client: `https://your-tracker-domain/auth/callback`
  - Add Post-Logout URL to your OIDC client: `https://your-tracker-domain/auth/logged-out`
  - Same client ID as configured in `[deployment.provider]` section

- **Documentation**:
  - Comprehensive OIDC setup guide in README.md
  - Migration guide for upgrading from v0.7.x (`enabled = true/false` → `mode = "basic/oidc/none"`)
  - Docker network configuration for OIDC connectivity
  - OIDC troubleshooting section
  - Authentication endpoints documentation

### Breaking Changes
- **Configuration format changed**: `[auth] enabled = true/false` replaced with `[auth] mode = "basic/oidc/none"`
  - `enabled = true` → `mode = "basic"`
  - `enabled = false` → `mode = "none"`
  - See [Migration Guide](README.md#upgrading-from-previous-versions) in README.md

### Changed
- Version bumped to 0.8.0
- Dashboard logout button now works for both Basic and OIDC modes
- Authentication verification refactored to support session cookies
- OIDC initialization happens on server startup with session cleanup

### Fixed
- Logout now properly terminates SSO sessions (previously only cleared local session)
- Basic Auth logout no longer allows auto-login via cached browser credentials
- Private browsing windows no longer auto-authenticate

### Technical Details
- `OIDCAuth` class handles complete OIDC flow with PKCE
- `SessionStore` provides thread-safe session management with file persistence
- JWKS caching prevents repeated key fetches during token validation
- Automatic cleanup of expired sessions on load and via periodic task
- State and code verifier stored in signed cookies for CSRF/replay protection

## [0.7.0] - 2025-12-25

### Added

#### Deployment Grouping Feature
Organize deployments into logical groups with visual distinction and filtering capabilities.

- **Group Assignment**:
  - Single group per deployment (optional, defaults to "Ungrouped")
  - Implicit group creation: typing a new group name auto-creates it
  - Group field added to deployment reports and bootstrap tokens
  - Existing deployments gracefully handled as "Ungrouped"

- **Group Management Modal**:
  - Access via "Manage Groups" button in dashboard header
  - View all groups with deployment counts
  - Rename groups (updates all associated deployments)
  - Delete groups (moves deployments to "Ungrouped")
  - Color picker for visual customization
  - Real-time updates without page reload

- **Group Color System**:
  - 8-color default palette for auto-created groups
  - Custom color picker in group management
  - Colors displayed as badges in dashboard table
  - Consistent coloring across all UI components

- **Dashboard Filtering**:
  - Group selector dropdown in dashboard header
  - Filter deployments by group or view all
  - Statistics cards update to show filtered counts
  - Smooth transitions when switching groups

- **Inline Group Editing**:
  - Click group badge in table to edit
  - Dropdown with existing groups + "Create new group" option
  - Type custom name to create new group on-the-fly
  - Cancel/save controls with keyboard support (Escape/Enter)

- **SSH Config Integration**:
  - Group filter in SSH config download modal
  - Generate config for specific group or all deployments
  - Group comments in generated SSH config files
  - API support: `GET /ssh-config?group=production`

- **Bootstrap Token Groups**:
  - Group field in bootstrap modal with autocomplete
  - Pre-populate dropdown from existing groups
  - Allow creating new group by typing name
  - Selected group embedded in generated token
  - Deployed hosts auto-assigned to specified group

- **New API Endpoints**:
  - `GET /api/groups` - List all groups with deployment counts and colors
  - `PUT /api/groups/{name}` - Rename group or update color/description
  - `DELETE /api/groups/{name}` - Delete group (deployments become Ungrouped)
  - `GET /reports?group={name}` - Filter deployments by group

- **Data Storage**:
  - New `groups.json` file for group metadata (color, description)
  - `GroupStore` class for group management operations
  - Automatic color assignment from palette for new groups
  - Migration-safe: works with existing deployments

### Changed
- Version bumped to 0.7.0
- Dashboard table includes new "Group" column with colored badges
- Statistics cards now group-aware (show filtered vs total counts)
- Bootstrap token payload extended with optional `group` field

### Technical Details
- `GroupStore` class manages group persistence and operations
- Hybrid approach: groups created implicitly, managed explicitly
- Color palette cycles through 8 distinct colors for auto-creation
- All group operations maintain referential integrity with deployments

## [0.6.4] - 2025-12-05

### Added
- **Automatic SSH Agent Configuration**: Deployment scripts now automatically configure SSH agent for target users
  - **Multi-Shell Support**: Detects user's default shell and configures appropriately
    - Bash: Updates `~/.bashrc` with POSIX-compatible syntax
    - Zsh: Updates `~/.zshrc` with POSIX-compatible syntax
    - Fish: Updates `~/.config/fish/config.fish` with Fish-specific syntax
    - Unknown shells: Falls back to bash configuration in `~/.bashrc`
  - **Smart Configuration**:
    - Only starts ssh-agent if `SSH_AUTH_SOCK` is not already set (prevents nested agents)
    - Uses marker comments for duplicate detection: `# opkssh: SSH agent configuration (auto-generated)`
    - Automatically runs `ssh-add` to load default SSH keys
    - Suppresses errors with `2>/dev/null` if no keys exist
  - **Shell-Specific Syntax**:
    - Bash/Zsh: `if [ -z "$SSH_AUTH_SOCK" ]; then eval "$(ssh-agent -s)"; ssh-add 2>/dev/null; fi`
    - Fish: `if not set -q SSH_AUTH_SOCK; eval (ssh-agent -c); ssh-add 2>/dev/null; end`
  - **Implementation**:
    - New `configure_ssh_agent()` function added to both `server/main.py` (bootstrap script generator) and `deploy-opkssh.sh`
    - Automatically called after `configure_opkssh()` completes
    - Detects shell via `getent passwd` and configures appropriate RC file
    - Creates directories if needed (e.g., `~/.config/fish/`)
    - Properly handles file ownership with `chown`
  - **Benefits**:
    - Users no longer need to manually configure ssh-agent
    - Prevents SSH agent forwarding issues on Debian-based systems
    - Idempotent: running multiple times won't create duplicates
    - Works seamlessly across different shell environments

### Fixed
- **Bootstrap Deployment**: Fixed incorrect SSHD configuration generated by bootstrap script
  - Previously created `/etc/ssh/sshd_config.d/60-opk-ssh.conf` with wrong content:
    - Missing required arguments: `verify %u %k %t`
    - Wrong user: `nobody` instead of `opksshuser`
  - Now relies on the opkssh installer to create the correct SSHD configuration
  - Bootstrap script no longer overwrites the installer's correct configuration
  - This fix ensures SSH authentication via opkssh works correctly on bootstrap-deployed hosts

## [0.6.3] - 2025-12-05

- Fixing bugs in Bootstrap deployment

## [0.6.2] - 2025-12-04

- Fixing bugs in Bootstrap deployment

## [0.6.1] - 2025-12-04

- Fixing bugs in Bootstrap deployment

## [0.6.0] - 2025-12-03

### Added

#### Bootstrap Deployment Feature
- **One-Command Deployment**: Generate a single `curl | bash` command from the web dashboard to deploy opkssh to any server
  - No manual script distribution required
  - No `.env` file configuration needed on target hosts
  - Token-based authentication with 1-hour expiry (configurable)
  - Tokens can be reused on multiple servers within expiry window

- **Smart Installation Script**:
  - 524-line self-contained bash script generated on-demand
  - Auto-detects existing opkssh installations and versions
  - Checks for available updates from GitHub
  - Interactive menu with context-aware options:
    - Install opkssh (if not installed)
    - Update to latest version (if update available)
    - Reconfigure existing installation
    - Report current status to tracker
  - Beautiful box-drawing UI with color-coded output
  - Comprehensive error handling with automatic failure reporting

- **Non-Interactive Mode**:
  - Pre-configure deployment values in the web UI
  - Fully automated deployment with no prompts
  - Perfect for CI/CD pipelines and mass deployments
  - Values embedded securely in bootstrap token

- **Web Dashboard Enhancements**:
  - New "🚀 Generate Bootstrap Command" button in header
  - Bootstrap modal with:
    - Token generation form
    - Non-interactive mode toggle with pre-configuration fields
    - Real-time token expiry countdown (MM:SS format)
    - One-click copy-to-clipboard functionality
    - Token regeneration option
  - Deployment History modal:
    - Click any hostname to view deployment timeline
    - Event cards showing: timestamp, action, version, status, duration, errors
    - Visual status indicators (✅/❌)
    - Sorted by newest first

- **Backend Infrastructure**:
  - **Encryption Key Management**: Auto-generates Fernet key on first run, saves to `/data/encryption.key`
  - **BootstrapTokenStore**: Manages tokens with expiry, usage logging, and automatic cleanup
  - **DeploymentHistoryStore**: Tracks all deployment events per hostname
  - **GitHubVersionCache**: Server-side caching of latest opkssh version (hourly refresh)
    - Prevents GitHub API rate limiting (60 req/hour without token)
    - Optional GitHub API token support for higher limits (5000 req/hour)
  - **Background Tasks**:
    - Periodic GitHub version refresh (hourly)
    - Automatic cleanup of expired tokens (hourly)

- **New API Endpoints**:
  - `POST /api/bootstrap-token` - Generate deployment token
  - `GET /bootstrap?token=<ID>` - Serve bootstrap installation script
  - `GET /api/scripts/{script_name}?token=<ID>` - Download deployment scripts
  - `GET /api/latest-opkssh-version` - Get cached opkssh version from GitHub
  - `GET /api/deployment-history/{hostname}` - Get deployment timeline

- **Configuration Extensions**:
  - New `[deployment]` section: default principal, user email, provider settings
  - New `[bootstrap]` section: token expiry, rate limits, encryption key
  - New `[github]` section: repository, cache duration, API token
  - All settings documented in `config.toml.example`

- **Docker Integration**:
  - Deployment scripts copied to `/scripts/` directory in container
  - Git commit hash extraction for version tracking
  - Build script (`server/build.sh`) for automated builds with version tracking
  - Updated dependencies: cryptography, httpx
  - Environment variable support: `BOOTSTRAP_ENCRYPTION_KEY`, `GITHUB_API_TOKEN`

- **Security Features**:
  - Fernet encryption for tracker credentials in tokens
  - Token expiry with configurable duration (default: 1 hour)
  - Usage logging and audit trail
  - Script name whitelist for security
  - Optional HTTPS enforcement

- **Web UI/UX Improvements**:
  - 450+ lines of CSS for professional styling
  - Modal system with smooth animations (fade-in, slide-down)
  - Modern form components with focus states
  - Responsive flexbox layouts
  - Timeline/event styling for deployment history
  - Clickable hostnames (blue underlined) to view history
  - Error handling with user-friendly messages

- **Documentation**:
  - Comprehensive README.md update with bootstrap deployment section
  - Detailed CLAUDE.md update with implementation details
  - API endpoint documentation with examples
  - Configuration examples and security notes

#### Server Deletion Feature
- **Web Dashboard**:
  - New "Delete" button in each deployment row
  - Confirmation dialog before deletion
  - Immediate removal from table on success
  - Error handling with user feedback

### Changed
- Version bumped to 0.6.0
- Docker image now includes deployment scripts in `/scripts/`
- Server startup initializes GitHub version cache immediately
- Backend uses modern async/await patterns for API calls
- Frontend uses modern JavaScript (fetch API, clipboard API)

### Technical Details
- Main application file (`main.py`) expanded to 2600+ lines
- Bootstrap script generator creates fully self-contained bash scripts
- Automatic data migration for new storage files
- Backward compatible with traditional deployment scripts
- `.env` files still supported for manual deployments

## [0.4.0] - 2025-12-02

### Added

#### SSH Agent Forwarding Support
- **Server Configuration**: New `default_ssh_agent` parameter in `config.toml` under `[ssh_config]` section
  - Controls default SSH agent forwarding setting for new deployments
  - Defaults to `true` (enabled)
  - Existing deployments are automatically migrated based on this setting on first load

- **Web Dashboard**:
  - New "SSH-Agent" column with interactive checkboxes
  - Toggle SSH agent forwarding per-host directly from the dashboard
  - Changes saved immediately via PATCH API endpoint

- **Deployment Scripts**:
  - `deploy-opkssh.sh`: Added `--ssh-agent` and `--no-ssh-agent` flags
  - `report-opkssh.sh`: Added `--ssh-agent` and `--no-ssh-agent` flags
  - Environment variable `SSH_AGENT` can be set in `.env` file (default: `true`)

- **SSH Config Generation**:
  - Automatically adds `ForwardAgent yes` directive when `ssh_agent` is enabled
  - Configurable per-deployment via dashboard or command-line flags

- **API Changes**:
  - `/report` endpoint: Accepts optional `ssh_agent` boolean field
  - `/reports/{hostname}` PATCH endpoint: Supports updating `ssh_agent` field
  - Deployment data model extended with `ssh_agent` field

#### Hostname/IP Mode Control
- **update-ssh-config.sh**: New command-line flags for controlling HostName field format
  - `--use-hostname`: Use hostname in HostName field (IP shown as comment)
  - `--use-ip`: Use IP address in HostName field (hostname shown as comment)
  - Overrides server's default setting from `config.toml`

### Changed
- Data schema: All deployment records now include `ssh_agent` field
- Migration logic ensures backward compatibility with existing deployments

### Technical Details
- Automatic migration runs on data load for existing deployments
- PATCH endpoint at `/reports/{hostname}` supports partial updates
- Server config default applied to new deployments if `ssh_agent` not specified
