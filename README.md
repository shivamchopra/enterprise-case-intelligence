# Enterprise Case Intelligence

[![CI](https://github.com/shivamchopra/enterprise-case-intelligence/actions/workflows/ci.yml/badge.svg)](https://github.com/shivamchopra/enterprise-case-intelligence/actions/workflows/ci.yml)

**Authenticated case workspace with priority triage**

A .NET 10 reference application for managing synthetic cases from creation to closure. The ASP.NET Core browser workspace and API let staff find cases, triage priority, move cases through review and inspect their history. EF Core Code First and SQLite preserve case records and support safe creation retries. LocalDemo runs on loopback. Configured OIDC sign-in supports Reader and Caseworker access, with role and session-revocation checks verified privately against Microsoft Entra. Hosted review is pending.

**Try the project locally.** Follow one synthetic case from creation and priority triage through its cited closure brief and records intake receipt. [Reviewer walkthrough](docs/usage/reviewer-walkthrough.md)

[Implemented scope](#current-implemented-scope) · [Architecture](docs/architecture/overview.md) · [Setup](#getting-started) · [Project roadmap](docs/roadmap.md)

![Authenticated Caseworker workspace showing a synthetic case, High priority and recorded status history](docs/images/authenticated-case-workspace.png)

Shown with a disposable test identity over HTTPS. No real tenant or hosted deployment is demonstrated.

## Problem / Context

Enterprise case processes span legacy systems, fragmented information and manual handoffs. Modernization requires secure integration and operational reliability before future AI-assisted workflows. This project explores those concerns using synthetic concepts, without modeling any employer or client system.

## Project Goals

- Demonstrate .NET engineering through runnable code, tests and documented tradeoffs.
- Add architecture when requirements justify it.
- Use EF Core Code First models, LINQ and migrations for persistence.
- Evolve toward secure cloud deployment, asynchronous integration and trustworthy AI in later phases.

## Current Implemented Scope

| Implemented now | Evidence |
| --- | --- |
| `GET /`: service/foundation metadata. `GET /health`: framework health checks | [Program.cs](src/EnterpriseCaseIntelligence.Api/Program.cs) |
| `/workspace`: same-host browser journey with bounded pages, status/priority filtering, lookup by known case ID, details/history/current priority, explicit priority editing, safe creation retries and status progression | [Workspace assets and routes](src/EnterpriseCaseIntelligence.Api/Workspace) · [Real-browser tests](tests/EnterpriseCaseIntelligence.Api.Tests/Workspace/WorkspaceBrowserTests.cs) · [ID lookup tests](tests/EnterpriseCaseIntelligence.Api.Tests/Workspace/CaseLookupBrowserTests.cs) |
| Explicit loopback LocalDemo or HTTPS OIDC mode; Reader/Caseworker policies, 30-minute encrypted sessions, CSRF and session-loss handling | [Security implementation](src/EnterpriseCaseIntelligence.Api/Security) · [API/browser security tests](tests/EnterpriseCaseIntelligence.Api.Tests/Security) · [Configuration/runbook](docs/usage/authenticated-case-workspace.md) |
| File or private-configuration protection certificate, encrypted retained session keys and refusal of incompatible replacement before key generation | [Certificate loader](src/EnterpriseCaseIntelligence.Api/Security/ProtectionCertificate.cs) · [Security tests](tests/EnterpriseCaseIntelligence.Api.Tests/Security/ProtectionCertificateTests.cs) · [Source-switch runbook](docs/usage/authenticated-case-workspace.md#protection-certificate-sources) |
| Optional single-hop HTTPS proxy ingress to an explicit HTTP loopback backend, with physical-peer/protocol/host checks | [Ingress implementation](src/EnterpriseCaseIntelligence.Api/Security/CaseIngress.cs) · [API/process tests](tests/EnterpriseCaseIntelligence.Api.Tests/Security/CaseIngressTests.cs) · [Proxy contract](docs/usage/proxy-case-workspace.md) |
| Case creation, text validation and `New → InReview → Closed` lifecycle; Domain has no HTTP/storage dependencies | [Case model](src/EnterpriseCaseIntelligence.Domain/Cases/Case.cs) · [Statuses](src/EnterpriseCaseIntelligence.Domain/Cases/CaseStatus.cs) |
| Domain unit tests cover normalization, length boundaries, all status transitions and case isolation | [Domain tests](tests/EnterpriseCaseIntelligence.Domain.Tests) |
| `POST /cases`, `GET /cases/{id}`, `PUT /cases/{id}/status`: strict JSON validation and problem responses | [Case endpoints](src/EnterpriseCaseIntelligence.Api/Cases/CaseEndpoints.cs) |
| `GET /cases/summary`: overall New/InReview/Closed/total counts, independent of list filters, from a bounded EF aggregate | [Workload contract](docs/tasks/case-workload-overview.md) · [Provider/API tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseSummaryTests.cs) · [Browser tests](tests/EnterpriseCaseIntelligence.Api.Tests/Workspace/CaseOverviewBrowserTests.cs) |
| `GET /cases`: literal case-sensitive title search, optional status/priority filtering, bounded pages and canonical-ID continuation | [Title search tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseTitleSearchTests.cs) · [List acceptance tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseListPaginationTests.cs) |
| `GET /cases/{id}/history`: bounded status history; creation and actual transitions commit with their entries; same-status retries add nothing | [History API tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseHistoryApiTests.cs) · [Paired-write failure tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseHistoryFailureTests.cs) |
| **View closure brief** in the workspace and `GET /cases/{id}/closure-brief` expose three read-only facts with citations to case status and the closing history entry | [Walkthrough](docs/usage/local-case-workflow.md#view-a-closure-brief) · [Browser tests](tests/EnterpriseCaseIntelligence.Api.Tests/Workspace/CaseClosureBriefBrowserTests.cs) |
| Optional quoted `Idempotency-Key` on creation: atomic binding, original-result replay and safe `422` on changed fields | [Retry API tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseKeyApiTests.cs) · [Atomic failure tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseKeyFailureTests.cs) |
| `GET/PUT /cases/{id}/priority`: Low/Normal/High, Normal on creation, Closed no-op/change rules; API/browser filtering and selected-case editing | [Priority contract](docs/requirements/phase-9-case-prioritization.md) · [API tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CasePriorityApiTests.cs) · [Upgrade tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CasePriorityLifecycleTests.cs) · [Browser tests](tests/EnterpriseCaseIntelligence.Api.Tests/Workspace/CasePriorityBrowserTests.cs) |
| `GET /integrations/case-closures` in LocalDemo serves committed closures by stream position. Status, history and notice commit together | [Closure feed walkthrough](docs/usage/local-case-workflow.md#read-the-local-closure-feed) · [Feed tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseClosureFeedTests.cs) |
| The records intake command verifies the last receipt against the source before resuming and commits new receipts with their checkpoint | [Two-file walkthrough](docs/usage/local-records-intake.md) · [Process tests](tests/EnterpriseCaseIntelligence.Api.Tests/Intake/ReceiptProcessTests.cs) |
| Five independent synthetic Reader and Caseworker sessions contend on replay, priority and status while denied writes remain denied | [Five-client rehearsal](docs/tasks/five-client-review-rehearsal.md) · [Security test](tests/EnterpriseCaseIntelligence.Api.Tests/Security/FiveClientReviewTests.cs) |
| EF Core LINQ/tracked writes, explicit SQLite transactions, commit-before-success and immutable snapshots | [Store](src/EnterpriseCaseIntelligence.Api/Cases/SqliteCaseStore.cs) |
| C# model, Fluent API and scaffolded EF migrations/snapshot own new schema; initialization and startup validate format 6 | [EF context](src/EnterpriseCaseIntelligence.Api/Cases/CaseDbContext.cs) · [Migrations](src/EnterpriseCaseIntelligence.Api/Cases/Migrations) |
| Explicit initialization, schema validation and safe startup refusal | [Database lifecycle](src/EnterpriseCaseIntelligence.Api/Cases/CaseDatabase.cs) |
| Explicit offline upgrades from formats 1–5 to 6, retained histories and inspection after uncertain outcomes | [EF adoption tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseEfAdoptionTests.cs) · [Format-5 adoption tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseClosureLifecycleTests.cs) · [Upgrade interruption tests](tests/EnterpriseCaseIntelligence.Api.Tests/Cases/CaseUpgradeProcessTests.cs) |
| Real SQLite integration tests and child-process tests cover the workflow, failures, host isolation and restart recovery | [API tests](tests/EnterpriseCaseIntelligence.Api.Tests) |
| Optional .NET 10 operator tool checks runtime/F1 catalogs and an undeployed probe resource envelope; deployment readiness remains false | [Checker](tools/ReviewHostPreflight.cs) · [Probe proposal](infra/review-probe/README.md) · [Verification contract](docs/tasks/managed-ingress-verification.md) |
| Independent operator probe with private bearer access, raw transport observations and encrypted-key receipt checks across local restart/replacement | [Probe runbook](docs/usage/operator-review-probe.md) · [Process/client tests](tests/EnterpriseCaseIntelligence.Api.Tests/Hosting/ReviewProbeTests.cs) |
| Explicit authenticated preparation phase, unchanged storage guards and read-only retained-key proof before normal serving | [Preparation sequence](docs/usage/operator-review-probe.md#explicit-preparation-and-initialization) · [Lifecycle tests](tests/EnterpriseCaseIntelligence.Api.Tests/Hosting/ReviewProbePreparationTests.cs) |
| Restore, format verification, Release build and tests in CI; warnings treated as errors | [CI workflow](.github/workflows/ci.yml) · [Build configuration](Directory.Build.props) |
| Architecture overview and accepted decisions; historical memory decision retained | [Architecture overview](docs/architecture/overview.md) · [ADR index](docs/adr/README.md) |

**Local demonstration limits:** one API process uses one local store at a time. Committed data survives API restart with the same intact file. Local recovery rehearsals verify copies of the case and receipt files and recovery of encrypted OIDC session keys. Hosted recovery, multi-instance operation and enforced disk quotas remain outside scope. [Local restore rehearsal](docs/usage/local-restore-rehearsal.md). Explicit LocalDemo mode has no user permission boundary. Oidc requires private configuration and a valid public HTTPS origin, served directly or through the explicit same-host proxy contract. Use synthetic data only.

Creation keys remain bound for the store’s lifetime, without expiry or release. Retry with the same key and equivalent normalized fields; a new or omitted key can create another case. Replay returns the original `New` result; retrieve its `Location` for current state.

Health checks confirm host liveness, without checking storage readiness. Tests use disposable SQLite files and loopback HTTP child processes, plus test-only HTTPS/OIDC fixtures; no external database server, cloud account or real identity secret is required for tests or LocalDemo.

History describes recorded status changes, without actor identity or tamper evidence. Older cases receive a baseline at explicit upgrade; their earlier transitions and creation times remain unknown. Current priority has no actor or change history; the upgrade default Normal is not evidence of historical priority.

## Architecture at a Glance

One ASP.NET Core host serves the case API and browser workspace. A separate records intake command reads the local closure feed and saves receipts in its own SQLite file.

```mermaid
flowchart LR
    Browser[Browser workspace] -->|Direct HTTPS or local-demo HTTP| Api
    Browser -->|Optional HTTPS| Proxy[Same-host TLS proxy]
    Proxy -->|HTTP loopback| Api
    Api <-->|Configured OIDC over HTTPS| Identity[External identity provider]
    ApiTests[Api.Tests: SQLite and process tests] --> Api[Api: case endpoints and SQLite store]
    DomainTests[Domain.Tests: unit tests] --> Domain[Domain: case rules]
    Api --> Domain
    Api --> Database[(Case SQLite file)]
    Intake[Records intake command] -->|LocalDemo closure feed| Api
    Intake --> Receipts[(Receipt SQLite file)]
```

## Repository Structure

```text
src/
  EnterpriseCaseIntelligence.Api/        HTTP hosting, workspace assets, case endpoints and SQLite lifecycle
  EnterpriseCaseIntelligence.Domain/     Case model and lifecycle rules
tests/
  EnterpriseCaseIntelligence.Api.Tests/  Endpoint, SQLite and process recovery tests
  EnterpriseCaseIntelligence.Domain.Tests/ Domain unit tests
  EnterpriseCaseIntelligence.UpgradeFixture/ Test-only upgrade interruption executable
tools/
  EnterpriseCaseIntelligence.RecordsIntake/ Local closure consumer and receipt store
  EnterpriseCaseIntelligence.ReviewProbe/ Independent diagnostic host/client, no case API
  ClosureBriefEvaluation.cs             Offline synthetic closure brief evaluation
  ReviewHostPreflight.cs                 Catalog and offline resource-envelope checks
docs/
  architecture/                         Design and conceptual direction
  adr/                                  Architecture decisions
  requirements/                         Workflow contract and acceptance coverage
  usage/                                Local workflow walkthrough
.github/                                CI and dependency updates
```

## Getting Started

Use **.NET SDK 10.0.404** or a later stable .NET 10 SDK. This baseline includes the .NET 10.0.15 security fixes. The SQLite native engine comes through NuGet. Commands below use a POSIX shell. Choose an absolute path on an ordinary local filesystem outside network shares or synchronization-managed folders. [SDK pin](global.json) · [Microsoft release notes](https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.15/10.0.15.md)

Existing supported case stores remain readable without a schema upgrade for this servicing update. Newly initialized or explicitly upgraded stores record the current EF patch in their migration metadata. Use the current executable when opening them. The earlier executable may reject the newer metadata. [Persistence compatibility guidance](CONTRIBUTING.md#persistence-approach)

```sh
git clone https://github.com/shivamchopra/enterprise-case-intelligence.git
cd enterprise-case-intelligence
dotnet restore EnterpriseCaseIntelligence.slnx
dotnet build EnterpriseCaseIntelligence.slnx --configuration Release --no-restore
mkdir -p "$HOME/.local/share/enterprise-case-intelligence"
CASE_DB_PATH="$HOME/.local/share/enterprise-case-intelligence/cases.db"
# Initialize once for a NEW file. Skip this command when reusing an existing store.
dotnet run --project src/EnterpriseCaseIntelligence.Api --configuration Release --no-build -- init-store --CaseStorage:DatabasePath "$CASE_DB_PATH"
dotnet run --project src/EnterpriseCaseIntelligence.Api --configuration Release --no-build -- --CaseStorage:DatabasePath "$CASE_DB_PATH" --Security:Mode LocalDemo --urls http://localhost:5080
```

Normal startup also requires an explicit security mode. The commands above select the loopback-only demo; see the [authenticated configuration and revocation runbook](docs/usage/authenticated-case-workspace.md) for Oidc. Missing mode fails closed. Normal startup requires the configured existing file; it does not create or repair one. Initialization refuses any existing file. To resume later, rerun only the final command against the same path. `CaseStorage__DatabasePath` is the equivalent environment setting.

Fresh initialization creates format 6 through EF migrations. Stores in formats 1–5 require an explicit offline upgrade before startup. Treat the upgrade as one-way. [Inspection, upgrade and recovery commands](docs/usage/local-case-workflow.md#inspect-and-upgrade-an-older-store)

In another terminal:

```sh
curl http://localhost:5080/
curl http://localhost:5080/health
```

Both return HTTP 200. The root returns `{"service":"Enterprise Case Intelligence","status":"foundation"}`; health returns `Healthy`.

Open [the local workspace](http://localhost:5080/workspace) in a modern browser. Create a fictional case, select it, choose **Start review**, inspect recorded history and choose **Close case**. Then choose **View closure brief** and follow its citations to verify the recorded closure. The workspace uses the same initialized store and API, with no frontend server, Node runtime or external assets. See the [browser walkthrough and recovery limits](docs/usage/local-case-workflow.md#browser-workspace).

To find saved work, enter part of its title under **Find cases** and choose **Search** (or Enter). Matching is literal and case-sensitive; `guide` matches `Sample guide` but not `Sample Guide`. Combine it with Status and Priority, follow Next page, or Clear search. Select a case to read current priority; Caseworkers can choose a different value and use Save priority until the case is Closed. Current priority has no change history. Editing alone does not change the submitted search. See the [API search example](docs/usage/local-case-workflow.md#find-cases-by-title).

Follow the [local case workflow walkthrough](docs/usage/local-case-workflow.md) to create a case, browse saved work, retrieve it, progress its status and inspect its history using curl. The [retry example](docs/usage/local-case-workflow.md#retry-a-creation-with-a-retained-key) shows how to reconcile a lost creation response.

## Build and Test

Run the same quality gates as CI from the repository root:

```sh
dotnet restore EnterpriseCaseIntelligence.slnx
dotnet tool restore
dotnet format EnterpriseCaseIntelligence.slnx --verify-no-changes --no-restore
dotnet build EnterpriseCaseIntelligence.slnx --configuration Release --no-restore
dotnet ef migrations has-pending-model-changes --project src/EnterpriseCaseIntelligence.Api --configuration Release --no-build
# Install once per Playwright update; on Linux use install --with-deps chromium if needed.
dotnet exec --runtimeconfig tests/EnterpriseCaseIntelligence.Api.Tests/bin/Release/net10.0/EnterpriseCaseIntelligence.Api.Tests.runtimeconfig.json tests/EnterpriseCaseIntelligence.Api.Tests/bin/Release/net10.0/Microsoft.Playwright.dll install chromium
dotnet test EnterpriseCaseIntelligence.slnx --configuration Release --no-build
```

The full suite includes Chromium tests. A backend-only run can use `--filter 'Category!=Browser'`; CI also runs a separate browser job: existing LocalDemo journeys use the published executable, and authenticated journeys use a test-hosted HTTPS app with a disposable OIDC provider. The browser download is test tooling, not an application runtime requirement.

## Architecture Decisions

- [Architecture overview](docs/architecture/overview.md): boundaries, constraints and conceptual future direction.
- [ADR index](docs/adr/README.md): decision process and status.
- [ADR 0001](docs/adr/0001-use-dotnet-10.md): use .NET 10 and ASP.NET Core.
- [ADR 0002](docs/adr/0002-start-with-a-modular-application-boundary.md): start with one small application and internal boundaries; justify independent services through requirements.
- [ADR 0003](docs/adr/0003-use-process-memory-for-the-phase-1-local-workflow.md): historical Phase 1 process-memory decision, superseded by ADR 0004.
- [ADR 0004](docs/adr/0004-use-sqlite-for-the-durable-local-workflow.md): accepted and implemented SQLite storage for the durable local Phase 2 workflow.
- [ADR 0005](docs/adr/0005-add-status-history-with-an-explicit-store-upgrade.md): accepted and implemented amendment for atomic status history and an explicit store upgrade.
- [ADR 0006](docs/adr/0006-bind-creation-keys-in-the-local-case-store.md): accepted and implemented creation-key bindings, original-result replay and direct upgrades to version 3.
- [ADR 0007](docs/adr/0007-adopt-ef-core-code-first.md): implemented EF Core Code First models, generated migrations and validated adoption of retained stores.
- [ADR 0008](docs/adr/0008-serve-a-local-browser-case-workspace.md): same-host embedded browser assets, explicit client state and real Chromium verification.

- [ADR 0009](docs/adr/0009-authenticate-the-shared-case-workspace.md): framework OIDC/cookie sessions, named policies, CSRF and explicit local exception.
- [ADR 0010](docs/adr/0010-trust-a-single-loopback-https-proxy.md): explicit single-hop loopback ingress without broad forwarding trust.
- [ADR 0011](docs/adr/0011-use-entra-for-private-review-identity.md): Entra selection and private local role/revocation evidence, with credentials outside Git.
- [ADR 0012](docs/adr/0012-gate-cloud-hosting-on-zero-recurring-cost.md): zero recurring hosting cost; continue locally while free-tier compatibility is assessed.
- [ADR 0013](docs/adr/0013-load-protection-certificates-from-private-configuration.md): opt-in private-configuration certificates and retained-key compatibility validation.
- [ADR 0014](docs/adr/0014-isolate-managed-host-verification-in-an-operator-probe.md): separate locally tested operator probe; cloud acceptance pending.
- [ADR 0015](docs/adr/0015-prepare-probe-storage-before-explicit-initialization.md): explicit preparation and read-only initialization evidence; existing storage and startup guards retained.
- [ADR 0016](docs/adr/0016-expose-case-priority-without-changing-creation-replay.md): implemented priority resources and format-5 EF lifecycle amendment while preserving creation replay, with selected-case browser editing and filtering.

- [ADR 0017](docs/adr/0017-use-a-transactional-closure-feed.md) records the transactional closure producer, format-6 lifecycle and separate receipt store.
- [ADR 0018](docs/adr/0018-evaluate-a-cited-closure-brief-offline.md) defines the offline closure brief evaluation and human review boundary.

## Planned Evolution

**Planned / Conceptual — none is implemented today:** server-managed persistence such as SQL Server / Azure SQL; Azure deployment; broker-backed or hosted integration; operational infrastructure/release automation; restricted structured observability; remaining real-provider/hosted acceptance; a workspace AI assistant; model-backed retrieval; an assistant review interface. Specific technologies and services require future requirements and ADRs.

## Roadmap

The first tagged local reference release is [v0.1.0](https://github.com/shivamchopra/enterprise-case-intelligence/releases/tag/v0.1.0). It is local, synthetic and single-process. The next milestone is invited-review preparation: complete the remaining private Entra checks and exercise the five-client workload against a published build when the private environment is available. The [release checklist](docs/tasks/local-reference-release.md) records the release evidence and operating limits. The project roadmap tracks the invited-review work, the conditions for a $0 hosted review and the product ideas that still need a concrete use case. [Project roadmap](docs/roadmap.md)

## Security and Privacy

Synthetic/example concepts only. Never submit real customer, employer or client information, proprietary material or credentials. LocalDemo deliberately has no sign-in; configured Oidc enforces authenticated permissions and CSRF. Neither mode establishes a production deployment. See [security reporting](SECURITY.md) and [contribution guidance](CONTRIBUTING.md).

## License

[MIT](LICENSE), copyright 2026 Shivam Chopra.
