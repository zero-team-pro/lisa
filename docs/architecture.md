# Lisa architecture

[Overview](../README.md) · [Local development](development.md) · [Compose services](../docker-compose.yml)

## Publishing and commands

The [React admin panel](../admin/src/features/App/App.tsx) and external clients call the
[Express gateway](../bot/src/gateway.ts). The gateway authenticates requests and dispatches work to the appropriate
worker over RabbitMQ. Incoming chat commands go straight to the worker for that platform.

![The admin panel and API clients reach messaging workers through the HTTP gateway and RabbitMQ.](request-flow.svg)

The [system diagram](../README.md#architecture) shows all three worker types. The
[AMQP bridge](../bot/src/controllers/bridge.ts) supports two request patterns.

- **Targeted request.** Publishing an article sends `tg-sendMessage` and the article ID to the Telegram worker. The
  [CMS handler](../bot/src/modules/cms/commands/sendMessage.ts) loads the content from PostgreSQL. A notification uses a
  different operation, `tg-notify`, and carries the text directly.
- **Fan-out request.** The [Discord server API](../bot/src/api/server.ts) publishes `guildList` to a fan-out exchange.
  The bridge waits for the expected shard replies and matches each response by request ID and sender. A missing shard
  can time out the entire lookup.

The bridge uses non-durable queues. Operations that must survive a service restart, such as pending Nexus replies, have
a separate record in PostgreSQL.

Each [module](../bot/src/modules/index.ts) declares which platforms can run its commands. The
[message layer](message-formatting.md) turns Slate content, Markdown and incoming Telegram entities into a shared
document, then renders Telegram entities or Discord Markdown. The optional [OpenAI integration](openai-support.md) runs
in the Telegram worker. The VM worker manages Docker services on its host.

## Storage

| Store                 | Contents                                                                                                        |
| --------------------- | --------------------------------------------------------------------------------------------------------------- |
| PostgreSQL            | Posts, linked accounts, server configuration, AI balances, tasks, attempts, reminders and pending notifications |
| Redis                 | Temporary state, authentication tokens and account linking tokens                                               |
| S3-compatible storage | Uploaded assets such as Telegram avatars and giveaway prizes                                                    |
| Private file volume   | Nexus attachments and generated files shared by the gateway and Telegram worker                                 |

The [migration service](../bot/README.md#migrations) applies numbered SQL migrations before the gateway and workers
start. Back up the [private file volume and its database metadata](nexus-files-operations.md) together.

## Private Nexus tasks

Nexus is an optional external worker. It connects to the [task API](nexus-task-api.md) over HTTP and can run outside the
Compose network. PostgreSQL keeps the task queue across restarts. RabbitMQ carries live service calls and heartbeats.

```mermaid
sequenceDiagram
  participant TG as Telegram worker
  participant DB as PostgreSQL
  participant GW as Gateway
  participant NX as Nexus worker
  TG->>DB: Save task and request audit
  NX->>GW: Claim work via /tasks/v1/claim
  GW->>DB: Lease a pending task
  GW-->>NX: Task and lease
  NX->>GW: Return result
  GW->>DB: Save result and queue notification
  GW->>TG: Deliver via RabbitMQ
```

### Claim and recovery

The [long-poll handler](../bot/src/services/nexusTaskWait.ts) subscribes to `nexus_task_ready` before checking the
queue. A commit during the check therefore wakes the request. A bounded recheck also finds scheduled retries and expired
leases if no new task arrives.

The [task service](../bot/src/services/nexusTasks.ts) locks a due row and skips rows held by other claimers. When an
attempt finishes, the worker submits its result with the matching lease. Repeating an identical result for the same
current attempt returns the accepted task. A conflicting result or a superseded attempt returns `409`.

### Ownership and delivery

A linked `globalAdmin` can submit tasks in their own configured private chat. Lisa rechecks ownership and role for task
operations and delivery. The gateway recovers expired leases and retries pending notifications. Workers can include
model, token and timing data in the result. Inspect attempts with `GET /tasks/v1/:id`.

The [delivery service](../bot/src/services/nexusFileDelivery.ts) tracks individual files. If a send was interrupted,
first check the chat for the original reply. An authorized owner can use `/nexus_resend <task-id>` to retry delivery
without repeating task execution. A file whose previous send was never confirmed may arrive twice.

- [Conversations](nexus-conversations.md) cover reply context and session continuation.
- [File transfers](nexus-files.md) cover authenticated inputs and generated documents.
- [Reminders](nexus-reminders.md) persist in PostgreSQL. Once saved, they can fire while the external worker is offline.
- [TikTok capture](nexus-tiktok-capture.md) routes supported links to a compatible worker without an AI
  call.

## Service status

The public [status page](https://lisa.zero-team.pro/status) refreshes every 30 seconds using
[`GET /status/v1`](../bot/src/api/status.ts). The [status service](../bot/src/services/status.ts) checks the gateway,
PostgreSQL, Redis and RabbitMQ. Discord shards and the Telegram worker send heartbeats every 15 seconds. A worker starts
as `unknown` and becomes `unavailable` when its last heartbeat is more than 60 seconds old. An external provider marked
`unknown` has no active check and does not affect the overall state.
