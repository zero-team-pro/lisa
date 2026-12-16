# ![Lisa](docs/lisa.webp)

**Lisa is a self-hosted CMS and automation platform for Telegram and Discord.** Editors publish from a web panel,
community members use chat commands, and external services send notifications or process tasks through a versioned HTTP
API.

[Admin](https://lisa.zero-team.pro) · [Status](https://lisa.zero-team.pro/status) · [Architecture](#architecture) ·
[API](#http-api) · [Setup](#development)

## What Lisa does

- **Publish to Telegram.** Draft and edit formatted posts in the browser, link chats and channels, and publish to a
  selected destination. Lisa splits long posts while preserving links and text formatting.
- **Manage Discord communities.** Browse servers, sync channels, assign administrators and configure modules and command
  prefixes per server.
- **Track group activity.** Show Telegram members their activity stats, display leaderboards and run giveaways with
  automatic prize delivery.
- **Connect other services.** Send build results, monitoring alerts or scheduled reports to a specific Telegram chat
  with a single HTTP request.
- **Process private tasks.** Attach documents to a task, receive generated files, continue a session by reply or
  schedule a reminder through the optional [Nexus integration](#private-tasks).
- **Add AI commands.** Enable the optional [OpenAI module](docs/openai-support.md) for Telegram chat, image inputs and
  image generation. Lisa tracks usage and balances separately from Nexus.

## Architecture

Lisa runs a TypeScript gateway and separate worker processes. The React admin panel and external services call the
gateway over HTTP. Telegram and Discord workers maintain their own connections to the messaging platforms, so incoming
commands go directly to the relevant worker.

```mermaid
flowchart TB
    panel("Admin panel<br/>React + Vite") <--> api
    apps("Service clients<br/>/notify/v1") <--> api
    nexus("Nexus worker<br/>/tasks/v1") <--> api

    api("HTTP gateway<br/>Express") <--> files[("Private files")]
    api <--> data[("PostgreSQL + Redis")]
    api <--> mq("RabbitMQ<br/>RPC + heartbeats")

    files <--> tg("Telegram worker")
    data <--> tg
    data <--> dc("Discord shards")
    mq <--> tg
    mq <--> dc
    mq <--> vm("VM worker<br/>Optional")

    tg <--> telegram("Telegram API")
    tg <--> assets[("S3 assets")]
    tg --> ai("OpenAI API")
    dc <--> discord("Discord API")
    vm --> docker("Docker Engine")

    classDef entry fill:#eae6ff,stroke:#9280dc,color:#282053
    classDef core fill:#493592,stroke:#8974e2,color:#fff,stroke-width:2px
    classDef worker fill:#dfecff,stroke:#729ddd,color:#173961
    classDef storage fill:#d8f5ee,stroke:#59b09d,color:#144e44
    classDef external fill:#edf0f7,stroke:#9caac2,color:#2c3c54
    class panel,apps,nexus entry
    class api,mq core
    class tg,dc,vm worker
    class data,files,assets storage
    class telegram,discord,ai,docker external
```

**RabbitMQ** carries live requests, replies and worker heartbeats. **PostgreSQL** stores articles, linked identities,
server settings, task attempts and pending deliveries. **Redis** holds short-lived state such as one-time account
linking tokens.

The gateway and Telegram worker share a private volume for task files. Lisa uses S3-compatible storage for assets such
as avatars and giveaway prizes. The optional VM worker manages Docker services on its host.

[Service architecture](docs/architecture.md) · [Compose topology](docker-compose.yml) ·
[Database migrations](bot/README.md#migrations)

## How Lisa handles requests

### Publishing a Telegram article

1. An editor writes a post in the [Slate editor](admin/src/features/TelegramPostForm) and selects a linked channel. Lisa
   saves the title, structured content and destination in PostgreSQL.
2. On publish, the [gateway](bot/src/api/telegram.ts) checks that the editor owns the article and passes its ID through
   RabbitMQ.
3. The [Telegram worker](bot/src/modules/cms/commands/sendMessage.ts) loads the article and converts the editor's
   content into plain text and native Telegram formatting entities.
4. The gateway saves the first Telegram message ID on the article and returns it to the editor.

The shared [message layer](docs/message-formatting.md) turns Slate, Markdown and Telegram entities into a common
document. It renders native entities for Telegram and escaped Markdown for Discord, splitting long replies at each
platform's limit. For example, if Telegram rejects formatting in the third part of a post, Lisa can retry that part as
plain text without resending the first two.

### Loading a Discord server list

A Discord shard handles a subset of servers. When an administrator opens the panel, the
[server API](bot/src/api/server.ts) first looks up their server assignments in PostgreSQL. The
[RabbitMQ bridge](bot/src/controllers/bridge.ts) broadcasts a request to the shards. The gateway merges live names,
icons and member counts with saved server settings and returns one list.

The default [Compose configuration](docker-compose.yml) starts one shard. The [Discord entry point](bot/src/cluster.ts)
reads `SHARD_ID` and `SHARD_COUNT` so each shard can run in its own process.

### Private tasks

Nexus is an external worker that pulls jobs from Lisa. A linked `globalAdmin` can submit a task with `/nexus` in their
configured private Telegram chat. For example, they can attach a document, request a summary and reply to the result to
continue working in the same session.

```mermaid
flowchart LR
    queued("Queued") -->|Claim| leased("Leased")
    leased -->|Result| completed("Completed")
    leased -->|Retry or expiry| queued
    leased -->|Failure or limit| failed("Failed")

    classDef waiting fill:#eae6ff,stroke:#9280dc,color:#282053
    classDef active fill:#493592,stroke:#8974e2,color:#fff
    classDef success fill:#d8f5ee,stroke:#59b09d,color:#144e44
    classDef failure fill:#ffe8e5,stroke:#d78b84,color:#712f30
    class queued waiting
    class leased active
    class completed success
    class failed failure
```

- **Intake.** Lisa saves the task and its attachment references in one transaction. After commit, PostgreSQL wakes any
  gateway request waiting for that owner's tasks. The task stays queued if the worker is offline.
- **Execution.** A worker claims a task for 45 minutes. If the lease expires or the worker requests a retry, Lisa can
  requeue the task. Lisa allows three attempts in total and rejects stale results.
- **Delivery.** For an ordinary task, Lisa saves the result and its pending Telegram reply together. If Telegram
  delivery fails, Lisa can retry delivery without rerunning the task. An interrupted send can still produce a duplicate
  message.

[Task API](docs/nexus-task-api.md) · [Conversations](docs/nexus-conversations.md) ·
[File transfers](docs/nexus-files.md) · [Reminders](docs/nexus-reminders.md)

## HTTP API

Lisa [versions each domain independently](docs/api-versioning.md). A new version of the notification API can ship while
existing task clients continue to use `/tasks/v1`.

- **Public status.** `GET /status/v1` returns a snapshot of the gateway, workers and dependencies.
- **Service integrations.** `POST /notify/v1` sends plain text to the Telegram chat associated with the caller's bearer
  token.
- **Admin panel.** `GET /server/v1` lists the signed-in administrator's Discord servers.
  `POST /telegram/v1/article/post` publishes a saved article after checking ownership.
- **External workers.** `POST /tasks/v1/claim` reserves work for a linked private `globalAdmin` account. The worker
  reports the outcome to `POST /tasks/v1/:id/result` with the attempt number and lease token.

### Send a notification

Enable the Telegram worker and map a bearer token to a chat in [`NOTIFY_TOKENS`](docs/development.md#notifications). Set
`LISA_URL` to the gateway base URL and `LISA_TOKEN` to that token.

```bash
curl -fsS "$LISA_URL/notify/v1" \
  --oauth2-bearer "$LISA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"Build 184 passed."}'
```

A successful response includes `isOk: true`, `messageId` and `chatId`.

## Modules and commands

The [module registry](bot/src/modules/index.ts) brings together chat commands, internal service operations and scheduled
jobs. Each handler declares where it runs. For example, a giveaway uses a Telegram command for registration and a
scheduled job for [prize delivery](bot/src/modules/giveaway/commands/giveawaySendCron.ts).

| Platform                    | Examples                                                                            |
| --------------------------- | ----------------------------------------------------------------------------------- |
| Telegram and Discord        | `/ls` or `-ls` lists commands. `/ping` or `-ping` checks that Lisa responds.        |
| Telegram and Discord        | `/rate KZT EUR` or `-rate KZT EUR` looks up the Mastercard conversion rate.         |
| Telegram groups             | `/top` shows the chat leaderboard. `/stats` shows your activity.                    |
| Discord servers             | `-help` lists help topics. `-config` shows server configuration options.            |
| Telegram with OpenAI        | `/ai` accepts a question or a document. `/img` generates an image.                  |
| Private Telegram with Nexus | `/mode nexus` routes ordinary messages to the worker. `/mode exit` leaves the mode. |

Discord examples use `-` as the server prefix. See the [command guide](docs/development.md#commands) for configuration
and optional integrations.

## Development

Use the [pinned Node.js release](.nvmrc), Corepack and Make. From a fresh checkout, run the unit and message tests
without Docker or bot credentials. The example uses nvm.

```bash
nvm install
corepack enable
make setup
make test
```

`make setup` installs the bot and admin projects with immutable Yarn lockfiles and enables the pre-commit formatting
hook. For a running instance, follow the [Docker Compose setup](docs/development.md#run-the-stack) to configure
credentials, data directories, networking and optional services.

### Repository guide

| Path                                                                    | Responsibility                                                |
| ----------------------------------------------------------------------- | ------------------------------------------------------------- |
| [`admin/src`](admin/src)                                                | React pages, the publishing editor and server management      |
| [`bot/src/api`](bot/src/api)                                            | Express routes, request validation and API versions           |
| [`bot/src/controllers`](bot/src/controllers)                            | Platform clients, RabbitMQ messaging and worker dispatch      |
| [`bot/src/modules`](bot/src/modules)                                    | Bot commands, scheduled jobs and internal operations          |
| [`bot/src/messages`](bot/src/messages)                                  | Shared message model, input adapters and platform renderers   |
| [`bot/src/services`](bot/src/services)                                  | Task coordination, file delivery, reminders and health checks |
| [`bot/src/models`](bot/src/models) · [`migrations`](bot/src/migrations) | Sequelize models and versioned SQL schema changes             |

### Operations and releases

- **Startup.** Compose waits for PostgreSQL to become healthy, then runs the migration service. The gateway and bot
  workers start after migrations succeed.
- **Monitoring.** The public [status page](https://lisa.zero-team.pro/status) reports service health and worker
  heartbeats. The gateway, Telegram and VM processes expose Prometheus metrics at `/metrics`.
- **Recovery.** Back up the [private file volume and PostgreSQL metadata](docs/nexus-files-operations.md) together so
  restored tasks can retrieve their attachments.
- **Delivery pipeline.** [Pull request CI](.github/workflows/ci.yml) checks formatting, types, tests and the gateway
  image build. The [release workflow](.github/workflows/release.yml) runs the full bot checks inside the built image and
  deploys the selected revision after verification.

[Backend guide](bot/README.md) · [Admin guide](admin/README.md) · [Local configuration](docs/development.md) ·
[Project context](PROJECT_CONTEXT.md)
