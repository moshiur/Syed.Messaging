# NOTES — project handoff

A short, current handoff for anyone picking up this repo: a contributor, or an AI tool (ChatGPT, Claude, Cursor, Grok Bot). Keep it accurate. When something here changes, update this file in the same PR.

Last updated: December 2026, latest release **v1.3.0**.

## What this is

**Syed.Messaging** is a transport-agnostic messaging framework for .NET 10, MIT licensed. One API (`services.AddMessaging(b => ...)`) runs over RabbitMQ, Kafka and Azure Service Bus, with retry, dead-letter queues, outbox/inbox, sagas, OpenTelemetry and chaos testing built in.

For the design, read [CLAUDE.md](CLAUDE.md) (architecture and conventions) and [docs/architecture_analysis.md](docs/architecture_analysis.md). For usage, read [README.md](README.md).

## Packages (16, all on NuGet.org at 1.3.0)

| Area | Packages |
|------|----------|
| Contracts and runtime | `Syed.Messaging.Abstractions` (no dependencies), `Syed.Messaging.Core` |
| Transports | `Syed.Messaging.RabbitMq` (RabbitMQ.Client 6.8.1), `Syed.Messaging.Kafka` (Confluent.Kafka), `Syed.Messaging.AzureServiceBus` |
| Reliability | `Syed.Messaging.Outbox.EfCore`, `Syed.Messaging.Inbox.EfCore` |
| Sagas | `Syed.Messaging.Sagas`, `Syed.Messaging.Sagas.EfCore`, `Syed.Messaging.Sagas.Redis` |
| Operations | `Syed.Messaging.OpenTelemetry`, `Syed.Messaging.HealthChecks`, `Syed.Messaging.Chaos`, `Syed.Messaging.Aspire` |
| Other | `Syed.Messaging.SignalR`, `Syed.BuildingBlocks` |

Every project under `src/` sets `<IsPackable>true</IsPackable>`. Shared metadata lives in [Directory.Build.props](Directory.Build.props).

## Repo layout

- `src/`: the 16 library projects
- `tests/`: 8 xUnit test projects, all in `Syed.Messaging.sln`
- `samples/`: `ChaosDemo` (no broker needed), `KafkaWorker`, `OrderSagaDemo` (SQLite), `OrderWorker` (RabbitMQ), `ServiceBusWorker` (needs a real Azure Service Bus namespace)
- `docs/`: architecture, observability (Prometheus, KEDA/HPA), Kubernetes manifests, MassTransit migration guide, plans
- [docker-compose.yml](docker-compose.yml): local RabbitMQ, Kafka and Zookeeper, bound to `127.0.0.1`

## Build and test

Requires the .NET 10 SDK. Run from the repo root:

```bash
dotnet build Syed.Messaging.sln -c Release
dotnet test  Syed.Messaging.sln -c Release
dotnet run --project samples/ChaosDemo        # quick smoke test, no broker
docker compose up -d                           # brokers for the other samples
```

Unit tests don't need a broker. They mock `IMessageTransport` with Moq and use in-memory EF Core. There is no in-memory transport yet. Kafka tests read `KAFKA_BOOTSTRAP_SERVERS`, and CI starts Kafka and Zookeeper as service containers. Coverage output (`--results-directory ./coverage`) is gitignored. Don't commit it.

## CI and releases

One workflow: [.github/workflows/publish.yml](.github/workflows/publish.yml).

- On every push and pull request to `main`, it builds and tests.
- On a published GitHub Release, it packs every `src/**/*.csproj` with the version taken from the tag (`v1.3.0` becomes `1.3.0`) and pushes to GitHub Packages and NuGet.org. NuGet.org only gets the push when the `NUGET_API_KEY` secret is set.
- Releases are cut by the maintainer only. Agents must not tag, release or merge.
- Known gaps in the pipeline are tracked in [#21](https://github.com/moshiur/Syed.Messaging/issues/21): `|| true` on pack and `--skip-duplicate` on push.
- The changelog lives in [README.md](README.md#-changelog). Update it and the README version badge with each release.

## Conventions

- `Abstractions` must stay dependency-free. `Core` is the shared runtime.
- Resolve message types through `IMessageTypeRegistry` and `[MessageType("key")]`, never `Type.GetType()` or assembly-qualified names.
- A feature that touches `IMessageTransport` or the abstraction layer should land on RabbitMQ, Kafka and Azure Service Bus together.
- Tests use xUnit, FluentAssertions and Moq. Prefer broker-free unit tests.
- Keep PRs to one concern each, as described in [CONTRIBUTING.md](CONTRIBUTING.md).
- Where [ROADMAP.md](ROADMAP.md) and [docs/task.md](docs/task.md) disagree, `docs/task.md` is more current.

### Working alongside other tools

Several AI tools push to this repo.

- Fetch the latest `main` and rebase before you start and while you work.
- Work on your own branch. Never force-push over someone else's branch, and never push straight to `main`.
- Before you start an issue, check for the `claimed` label and its comment. Don't pick up an issue someone else has claimed.
- Stay inside your issue's scope. If you find something unexpected, raise it in your PR description instead of deleting it.

## Current state (v1.3.0)

- v1.3.0 (June 2026) added `Syed.Messaging.Chaos`. Before it, v1.2.2 was a docs and security release that redacts RabbitMQ credentials in logs, and v1.2.0 added per-destination RabbitMQ queues.
- The 2026-06-10 commits added unrelated content under `samples/`. It was removed in the cleanup for [#19](https://github.com/moshiur/Syed.Messaging/issues/19), along with a committed `coverage/` report.
- Test projects are on mixed tooling: some use xunit 2.4.2 with Test.Sdk 17.6.0, others xunit 2.9.3 with 17.14.1. Aligning them is part of [#22](https://github.com/moshiur/Syed.Messaging/issues/22).
- Dependencies haven't been bumped since May 2026, and there's no Dependabot yet ([#21](https://github.com/moshiur/Syed.Messaging/issues/21)).

## Open work

| Item | What |
|------|------|
| [#19](https://github.com/moshiur/Syed.Messaging/issues/19) | Clean up stray content on `main`. Optional follow-up: branch protection on `main` (maintainer setting). |
| [#20](https://github.com/moshiur/Syed.Messaging/issues/20) | README at 1.3.0, and this file |
| [#21](https://github.com/moshiur/Syed.Messaging/issues/21) | Harden the release pipeline and add Dependabot |
| [#22](https://github.com/moshiur/Syed.Messaging/issues/22) | v1.3.1 maintenance release: `RedactConnectionString` tests (P2 in [TODOS.md](TODOS.md)), aligned test tooling, safe dependency bumps. Depends on #21. |
| [Draft PR #11](https://github.com/moshiur/Syed.Messaging/pull/11) | Planning only: the Phase 5 execution plan (Aspire, Kubernetes recipes, Azure Service Bus hardening) |

More backlog lives in [TODOS.md](TODOS.md), [ROADMAP.md](ROADMAP.md) and [docs/office-hours-quarter-plan.md](docs/office-hours-quarter-plan.md).

## Downstream and breaking changes

- **help-or-yelp-repo** consumes these packages. Tell its maintainers about every release, and check with them before any breaking change.
- **RabbitMQ.Client 7 is a planned breaking change.** v7 has an async-only API, so moving to it changes `Syed.Messaging.RabbitMq` in ways that break consumers. Stay on 6.x for 1.3.x maintenance releases. Plan the upgrade as its own major or minor release, together with help-or-yelp-repo.
