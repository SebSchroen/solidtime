# Solidtime Self-Hosting

This repository contains everything needed to self-host the open-source time-tracking application **[Solidtime](https://www.solidtime.io/)** — both for running it locally with Docker Compose and for deploying it to [Pergola](https://pergola.cloud/), a containerized application deployment platform.

The stack consists of the Solidtime application (web/API, scheduler, and queue worker), a PostgreSQL 15 database, and a Gotenberg service for PDF generation. For baseline parameters and general self-hosting guidance, refer to the official [Solidtime Self-Hosting Docker Guide](https://docs.solidtime.io/self-hosting/guides/docker).

---

## Local Hosting with Docker Compose

The quickest way to run Solidtime is locally via the included [`docker-compose.yml`](docker-compose.yml). This spins up the full stack — `app`, `scheduler`, `queue`, and `database` — and is also how you generate the cryptographic credentials (application key, Passport keys) that you will reuse in any deployment environment.

### 1. Prepare environment files

```bash
# Copy the environment templates
cp .env.example .env
cp laravel.env.example laravel.env
```

Edit `laravel.env` and adjust at least the following values for your local setup:

| Variable | Example | Purpose |
| :--- | :--- | :--- |
| `APP_URL` | `http://localhost:8000` | Public URL of the application |
| `APP_FORCE_HTTPS` | `false` | Disable HTTPS forcing for local hosting |
| `DB_PASSWORD` | a strong password | Must match the `DB_PASSWORD` in `.env` used by the database container |
| `MAIL_*` | your SMTP settings | Outgoing mail (invitations, notifications) |

### 2. Start the stack

```bash
docker compose up -d
```

The web application is then available at `http://localhost:8000` (configurable via `FORWARD_APP_PORT` in `.env`).

### 3. Generate cryptographic credentials

```bash
# Generate the Laravel application key if not set
docker compose exec app php artisan key:generate

# Generate the Passport cryptographic keys
docker compose exec app php artisan passport:keys --force
```

Once generated, the `APP_KEY`, `PASSPORT_PRIVATE_KEY`, and `PASSPORT_PUBLIC_KEY` values in your local `laravel.env` are ready to use. These same values are bound to the Pergola stage configuration during deployment setup (see below).

### 4. Finalize the database

```bash
# Run database migrations to provision schemas
docker compose exec app php artisan migrate --force

# Register your initial Administrator User (interactive prompt)
docker compose exec app php artisan admin:user:create "Your Name" "your-admin-email@domain.com" --verify-email
```

---

## Architecture Overview

The Solidtime application stack is divided into five main components, defined in [`docker-compose.yml`](docker-compose.yml) for local hosting and mirrored in [`pergola.yaml`](pergola.yaml) for Pergola deployments:

| Service / Component | Role | Runtime / Image | Storage / Volume | Exposure / Network |
| :--- | :--- | :--- | :--- | :--- |
| **`app`** | Web service & API engine | `solidtime/solidtime:latest` | `app-storage` at `/var/www/html/storage/app` | Publicly exposed |
| **`scheduler`** | Scheduled task manager (Cron) | `solidtime/solidtime:latest` | `app-storage` at `/var/www/html/storage/app` | Internal only |
| **`queue`** | Background queue job consumer | `solidtime/solidtime:latest` | `app-storage` at `/var/www/html/storage/app` | Internal only |
| **`database`** | Relational Database backend | `postgres:15` | `database-storage` at `/var/lib/postgresql/data` | Internal only |
| **`gotenberg`** | PDF generation service | `gotenberg/gotenberg:8` | None (Stateless) | Internal only |

On Pergola, sensitive variables are loaded dynamically on release via stage config variables (`config-ref`), and services discover each other internally via automated DNS (e.g. `DB_HOST` links to `database` through a `component-ref`).

---

## Deploying to Pergola

If you want to run Solidtime on Pergola instead of (or in addition to) your local setup, follow the steps below.

### 1. Project and Stage Initialization

Create the project in Pergola and link it to your version-controlled repository (Option A), or set up a placeholder project referencing a public repository (Option B).

```bash
# 1. Initialize project container in Pergola
pergola create project pergola-solidtime \
  --git-url git@github.com:your-github-username/pergola-solidtime.git \
  --display-name "Solidtime Time Tracker"
# 2. View/Retrieve the SSH Deploy Key to authorize access in GitHub/GitLab
pergola list ssh -p pergola-solidtime
# 3. Create the deployment Stage Environment
pergola create stage dev -p pergola-solidtime --type dev --display-name "Development"
```

### 2. Stage Configuration & Environment Variables

Configure dynamic and secret variables on the `default` configuration of the `dev` stage. You can reuse the locally generated credentials from the [Local Hosting](#local-hosting-with-docker-compose) section. Ensure you replace the placeholders below with your own secure values:

```bash
# Register non-sensitive and sensitive keys (excluding multiline certificates)
pergola add config-data default -p pergola-solidtime -s dev \
  --env APP_KEY="YOUR_BASE64_APP_KEY" \
  --env APP_DOMAIN="https://your-solidtime-domain.pergola.cloud" \
  --env APP_URL="https://your-solidtime-domain.pergola.cloud" \
  --env APP_FORCE_HTTPS="true" \
  --env DB_DATABASE="solidtime" \
  --env DB_USERNAME="solidtime_user" \
  --env DB_PASSWORD="YOUR_STRONG_DATABASE_PASSWORD" \
  --env MAIL_HOST="smtp.mailtrap.io" \
  --env MAIL_PORT="2525" \
  --env MAIL_ENCRYPTION="tls" \
  --env MAIL_FROM_ADDRESS="no-reply@yourdomain.com" \
  --env MAIL_FROM_NAME="Solidtime" \
  --env MAIL_USERNAME="YOUR_SMTP_USERNAME" \
  --env MAIL_PASSWORD="YOUR_SMTP_PASSWORD"
```

#### Binding Passport RSA Cryptographic Keys

Since Laravel Passport requires secure public and private keys to handle OAuth tokens, pass these multiline values carefully using escaped newlines (`\n`):

```bash
# Add multiline Passport Private Key
pergola add config-data default -p pergola-solidtime -s dev \
  --env PASSPORT_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_PRIVATE_KEY_BODY_LINE_1\nYOUR_PRIVATE_KEY_BODY_LINE_2\n...-----END PRIVATE KEY-----"
# Add multiline Passport Public Key
pergola add config-data default -p pergola-solidtime -s dev \
  --env PASSPORT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----\nYOUR_PUBLIC_KEY_BODY_LINE_1\nYOUR_PUBLIC_KEY_BODY_LINE_2\n...-----END PUBLIC KEY-----"
```

### 3. Build & Release Execution

You can compile a build directly from your repository, or perform a configuration-only release if deploying using direct prebuilt images.

#### Option A: Building from Source Repository

```bash
# 1. Trigger the platform compilation build
pergola push build -p pergola-solidtime --force
# 2. Track the progress of your builds
pergola list build -p pergola-solidtime
# 3. Create a release incorporating the succeeded build and configuration data
pergola push release -p pergola-solidtime -s dev -b master_b1 -c default
```

#### Option B: Configuration-Only Release (Prebuilt Workflow)

Because all services point to pre-built official images in [`pergola.yaml`](pergola.yaml) (`solidtime/solidtime:latest`, `postgres:15`, `gotenberg/gotenberg:8`), you can release using only the stage configuration parameters:

```bash
pergola push release -p pergola-solidtime -s dev -c default
```

Verify that all components start successfully and transition to a `running` state:

```bash
pergola list component -p pergola-solidtime -s dev
```

### 4. Database Setup & Administration Command Executions

Once the containers are successfully running, finalize the application initialization inside the `app` container by invoking Artisan commands using `pergola exec`:

```bash
# 1. Run database migrations to provision schemas
pergola exec app -p pergola-solidtime -s dev -- php artisan migrate --force
# 2. Setup internal passport client keys
pergola exec app -p pergola-solidtime -s dev -- php artisan passport:keys --force
# 3. Register your initial Administrator User (interactive prompt)
pergola exec app -p pergola-solidtime -s dev -- php artisan admin:user:create "Your Name" "your-admin-email@domain.com" --verify-email
```

---

## Agentic Setup (Pergola MCP + Skills)

Everything above can be driven by an AI agent (Claude, Cursor, VS Code, …) instead of typing `pergola` commands by hand. According to the [Pergola Agentic DevOps tutorial](https://docs.pergola.cloud/docs/tutorials/agentic-devops/), this works with two pieces:

| Piece | Provided by | Purpose |
| :--- | :--- | :--- |
| **Pergola MCP server** | `pergola mcp serve` (JSON-RPC over stdio) | Exposes Pergola operations — list projects, push builds, release, read logs, exec, manage config-data — as Model Context Protocol tools |
| **Pergola Skills** | Downloadable skill bundle | Teaches the agent *how* and *when* to use those tools, including the recommended workflows and guard-rails |

> **Experimental:** the MCP server is still experimental; the set of tools and their behaviour may change.

### Prerequisites

* Pergola CLI installed and logged in (`pergola login`). The MCP server reuses the active CLI configuration and authenticates non-interactively, so log in first.
* An MCP-capable agent (Claude Desktop / Claude Code, Cursor, or the VS Code MCP integration).
* For machines where interactive login is impossible (CI runner, container, remote agent sandbox), use an Access Key instead — see below.

### 1. Register the MCP server with your agent

Add a block like the following to your client's MCP configuration (e.g. `mcp.json` / settings file; exact location depends on the client):

```json
{
  "mcpServers": {
    "pergola": {
      "command": "pergola",
      "args": ["mcp", "serve"]
    }
  }
}
```

You do **not** run `pergola mcp serve` yourself — the client starts and stops the server as needed. Once registered, the agent can call the `pergola_*` tools.

#### Access Key instead of `pergola login`

```json
{
  "mcpServers": {
    "pergola": {
      "command": "pergola",
      "args": ["mcp", "serve"],
      "env": {
        "PERGOLA_ACCESS_KEY": "my-key-id:some-super-secret123"
      }
    }
  }
}
```

If the CLI has never logged in on that machine, configure the endpoint first (see *Access Keys without user interaction* in the Pergola docs). An Access Key carries **all permissions of your user account on all your projects** and stays valid until it is disabled or deleted, so keep its exposure small:

* Keep config files containing the key out of version control — relevant for this repository, since the MCP block often lands in a committed settings file. Prefer referencing an environment variable over inlining the literal value.
* Prefer `env` over passing `--access-key` in `args`.
* Give the agent a **dedicated** Access Key so you can revoke it without breaking other automation.

The key is only sent to the endpoint of the active CLI configuration and only over `https`; there is no fallback to a `pergola login` session. A bad, disabled, or deleted key makes the tools fail with `access key rejected` — fix the key in the MCP client config and reconnect the server. While an Access Key is in use, `pergola_whoami` reports `"auth": "access-key"`.

### 2. Install the Pergola Skills

Download the skill bundle from <https://get.pergo.la/ai/agent-skills> and copy the skill directories into your agent's skills directory (the location depends on the agent):

* `pergola-mcp` — operate Pergola through the MCP tools (read, inspect, deploy, mutate). Preferred whenever the MCP tools are available.
* `pergola-cli` — for tasks that need the shell binary, e.g. `pergola login`, Access Keys, and CLI profiles.
* `pergola-manifest` — author, validate, and debug `pergola.yaml` project manifests (the file backing [pergola.yaml](pergola.yaml) in this repo).

### 3. Let the agent work

With the server registered and the skills installed, ask in plain language. For this repository:

```text
Use the pergola-mcp skill to list my projects and show the status of the components on the dev stage of pergola-solidtime
```

```text
Use the pergola-mcp skill to push a build of pergola-solidtime, release it to the dev stage with the default config, and wait until the release is healthy
```

```text
Use the pergola-mcp skill to run php artisan migrate --force in the app component of pergola-solidtime/dev
```

```text
Use the pergola-manifest skill to validate pergola.yaml for this repository
```

Usually it is enough to mention Pergola once; after that the agent keeps the context when you ask about projects, stages, builds, or releases.

**Useful for this stack:** the agent can read component logs (`app`, `scheduler`, `queue`, `database`), inspect the deployed release, and set the `laravel.env`-derived config-data keys described in [Stage Configuration](#2-stage-configuration--environment-variables) without hand-writing CLI invocations.

### See also

* [Pergola Agentic DevOps tutorial](https://docs.pergola.cloud/docs/tutorials/agentic-devops/)
* [`pergola mcp serve` command reference](https://docs.pergola.cloud/docs/cli/#pergola-mcp-serve)
* [Access Keys](https://docs.pergola.cloud/docs/operations/accesskeys)
* [Project Manifest reference](https://docs.pergola.cloud/docs/reference/project-manifest)

## Troubleshooting / Gotchas

#### FrankenPHP crashes with `exec: /usr/local/bin/frankenphp: Operation not permitted` (exit status 126)

Since `solidtime:0.23`, upstream's Docker image ships `/usr/local/bin/frankenphp` with the
Linux file capability `cap_net_bind_service=ep` (added via `XCADDY_SETCAP=1` in their build;
removed again by `setcap -r` in `0.20`). Pergola runs containers under `NoNewPrivs: 1` with an
empty capability bounding set, so the kernel refuses to `execve()` any binary carrying file
capabilities. Supervisor then crash-loops `octane_0` (`exited: octane_0 (exit status 126; not
expected)` → `gave up: octane_0 entered FATAL state`), while `scheduler` and `queue` keep
running because they never exec the frankenphp binary. Note the component can still show as
`running` on Pergola because supervisord (PID 1) stays alive after octane dies — check
`supervisorctl status` inside the container, not just the component status.

The fix (see the `app` component in [`pergola.yaml`](pergola.yaml)): wrap the container startup
in `sh -c`, copy the binary to a writable location as uid 1000 (a plain `cp` strips the
`security.capability` xattr), prepend that directory to `PATH`, then `exec start-container`.
Laravel Octane finds the binary via Symfony's `ExecutableFinder`, which searches `PATH` first:

```yaml
command: ["sh", "-c"]
args:
  - |
    mkdir -p /tmp/bin &&
    cp /usr/local/bin/frankenphp /tmp/bin/frankenphp &&
    chmod +x /tmp/bin/frankenphp &&
    export PATH="/tmp/bin:$PATH" &&
    exec start-container
```

An equivalent alternative is a thin `FROM solidtime/solidtime:<tag>` + `USER root` +
`RUN setcap -r /usr/local/bin/frankenphp` + `USER laravel` Dockerfile. The same failure mode
applies to **any** image whose entry binary carries file capabilities (e.g. via
`setcap CAP_NET_BIND_SERVICE=+eip`), not just solidtime/frankenphp.

#### Upgrades: run migrations after releasing a new solidtime version

`migrate:status` inside the `app` component before/after an upgrade to check for pending
migrations (11 were pending between `0.20` and `0.25`). Either run
`pergola exec app ... -- php artisan migrate --force` after the release, or set
`AUTO_DB_MIGRATE: "true"` on the `app` component (supported by the image's `start-container`
since ~0.23) so migrations run on startup.

#### `MAIL_ENCRYPTION` removed in solidtime v0.25

Laravel no longer reads `MAIL_ENCRYPTION`; TLS is now controlled via `MAIL_REQUIRE_TLS` /
`MAIL_VERIFY_PEER`. The stale env binding is harmless but can be removed.

