# Local development

[Overview](../README.md) · [Architecture](architecture.md) · [Bot and migrations](../bot/README.md) · [Admin panel](../admin/README.md)

## Install and test

Use Make, Corepack and the Node.js release pinned in [`.nvmrc`](../.nvmrc). If you use nvm, run `nvm install` from
the repository root to install that release. Both projects pin Yarn through `packageManager`.

```bash
corepack enable
make setup
make test
```

`make setup` installs both projects with immutable lockfiles and configures the repository's Git hooks.
The pre-commit hook formats staged files. Run tests and type checks separately.

| Command             | Purpose                                            |
| ------------------- | -------------------------------------------------- |
| `make test`         | Run the bot unit and message suites                |
| `make check`        | Check formatting, type-check the bot and run tests |
| `make ci`           | Run the full bot checks with coverage              |
| `make docker-build` | Build the gateway image with Docker Compose        |
| `make format`       | Rewrite supported files with Prettier              |

For API changes, read the [versioning standard](api-versioning.md). For renderer changes, use the
[message formatting checklist](message-formatting-dev-check.md). You can also [run the admin UI separately](../admin/README.md)
against a development gateway.

## Run the stack

Install Docker with Compose v2 and OpenSSL. The [base Compose file](../docker-compose.yml) starts PostgreSQL,
migrations, Redis, the gateway and a Discord shard. The [local override](../docker-compose.local.yml) adds RabbitMQ.
The Discord shard starts even when no optional profiles are enabled.

1. From the repository root, run `cp -n .env.example .env` to create a local configuration if needed.
2. Fill in the [development settings](#development-settings) and choose [profiles](#service-profiles).
   Use separate bot identities, credentials and storage for development.
3. Make sure the external Docker network `caddy` exists, then start the stack.

```bash
docker network inspect caddy >/dev/null 2>&1 || docker network create caddy
make dev-up
make dev-logs
```

Check that migrations finish successfully and the gateway connects to PostgreSQL, Redis and RabbitMQ.
Use `Ctrl+C` to leave the log stream and `make dev-down` to stop the stack.

Compose connects the gateway and admin panel to `caddy` without publishing their HTTP ports to the host.
Provide your own reverse proxy and TLS for the configured host names. The public status page is at `/status`
on the admin host. The gateway serves `GET /status/v1`.

### Development settings

Start with [`.env.example`](../.env.example). Use the service names and internal ports below for clients inside Compose.

| Setting                                                       | Development value or purpose                                                                                                                                                  |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `STAGING`                                                     | Set to `dev`. Telegram uses polling in development.                                                                                                                           |
| `DATA_MOUNT_PATH`                                             | Absolute host directory for development data and certificates. For private attachments, provision [the shared file store](nexus-files.md#storage-lifecycle) for UID/GID 1000. |
| `POSTGRES_*`                                                  | Set host `db`, port `5432`, database, user and password. Choose `POSTGRES_UGID` with write access to the PostgreSQL data directory.                                           |
| `REDIS_*`                                                     | Set host `redis`, port `6379`, user and password. Compose enables TLS.                                                                                                        |
| `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` | Use a development application from the [Discord Developer Portal](https://discord.com/developers/applications).                                                               |
| `MAIN_CHANNEL_ID`                                             | Discord system channel where the bot can send messages.                                                                                                                       |
| `S3_*`                                                        | For uploads, set access key ID, secret access key, region, bucket and a public URL (`S3_PUBLIC`) or provider endpoint (`S3_ENDPOINT`).                                        |
| `ADMIN_HOST`, `API_HOST`                                      | Admin and gateway hosts. Use the corresponding `_LE` settings for HTTPS.                                                                                                      |

On first start, `make dev-up` generates local RabbitMQ credentials and mutual TLS certificates under
`.local/rabbitmq/`. The [management console](http://127.0.0.1:15672) uses the credentials in
`.local/rabbitmq/compose.env`. The local override supplies the broker URI to each service. Production uses the
base Compose file and a separate `RABBITMQ_URI`.

### Service profiles

Set `COMPOSE_PROFILES` to a comma-separated list, for example `admin,telegram`.

| Profile    | Service               | Configuration                                                                                 |
| ---------- | --------------------- | --------------------------------------------------------------------------------------------- |
| `admin`    | React web panel       | Configure the gateway host before building.                                                   |
| `telegram` | Telegram worker       | Set `TELEGRAM_TOKEN`. Production webhooks also use `TELEGRAM_WH_HOST` and `TELEGRAM_WH_PORT`. |
| `monitor`  | PostgreSQL exporter   | Uses the database credentials.                                                                |
| `vm`       | Docker service worker | Mounts the host Docker socket. Enable only on a host the worker may manage.                   |

## Notifications

Enable `telegram` and configure `NOTIFY_TOKENS` as comma-separated `token:chatId` pairs. Give each caller a separate
token. For the [notification example](../README.md#send-a-notification), set the caller's `LISA_TOKEN` to the token
portion alone and `LISA_URL` to the gateway URL without a trailing slash.

[`POST /notify/v1`](../bot/src/api/notify.ts) sends plain text to the mapped chat. The gateway truncates `text` to
4,096 UTF-16 code units. The optional `source` identifies the caller in logs. An absent or invalid token returns
`401`, blank text returns `400` and a failed Telegram delivery returns `502`.

## Commands

List commands with `/ls` in Telegram or `-ls` in Discord. For Discord help, use `-help`. Replace `-` with your
server prefix. The following examples use Telegram syntax.

| Command                                   | Behavior                                                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `/ai <request>`                           | Ask a question. Attach an image for vision or a text file up to 100,000 bytes for a Markdown file response. |
| `/img <prompt>`                           | Generate one PNG image.                                                                                     |
| `/aiBalance`                              | Show the internal Lisa AI balance.                                                                          |
| `/nexus <task>`                           | Queue a private task for an external worker.                                                                |
| `/mode lisa`, `/mode nexus`, `/mode exit` | Route ordinary messages to a mode or leave it.                                                              |

**OpenAI.** Leave `OPENAI_API_KEY` empty to disable paid generation. Generation requires both a configured key
and a positive [Lisa balance](openai-support.md#configuration-and-billing). For chat, `Lisa` and `Лиза` also work
as prefixes. Reply to an AI answer to include that answer as context.

**Nexus.** Configure the same `NOTIFY_TOKENS` mapping on the gateway and Telegram worker. Access requires a
linked `globalAdmin` in their own authorized private chat and a compatible [external worker](nexus-task-api.md).
Reply to a [Nexus result](nexus-conversations.md) to continue its session. A supported TikTok
URL on the first line selects [private capture](nexus-tiktok-capture.md). Successful saves and duplicates are silent.
Nexus does not use Lisa's OpenAI key or balance.

**Legacy Discord rater.** The bundled service is deprecated and disabled in Compose. To use a separate service,
set `RATER_HOST` and configure `OCR_SPACE_API_KEY` if needed. Attach a screenshot or provide a URL with
`-rater <image/url> [preset] [lvl=<level>] [<stat>=<weight> ...]`. Use `-help rater` for weights and examples.
