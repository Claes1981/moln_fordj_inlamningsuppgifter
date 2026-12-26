# CloudSoft Recruitment Portal

A containerized recruitment portal built with ASP.NET Core MVC and a REST API,
backed by Azure Cosmos DB and Azure Blob Storage, and deployed to Azure
Container Apps with infrastructure-as-code (Bicep) and GitHub Actions CI/CD.

Built as assignments 1 and 2 for the course *Molnapplikationer fördjupning*
(Advanced Cloud Development, Cloud Developer programme, Yrkeshögskolan Campus Mölndal). Both assignments are complete and merged to `main`.

## What it does

- **Browse jobs** — the landing page lists published job postings
  (`HomeController` → `JobPostingService.GetPublishedAsync()`).
- **Manage postings** — administrators can create, edit, publish and close
  job postings. The admin area is protected by
  `[Authorize(Roles = "Administrator")]`.
- **REST API** — job postings are also exposed as JSON at `/api/JobPostings`,
  protected by an `X-API-Key` header, with Swagger UI at `/swagger`.
- **Resume upload** — logged-in candidates and administrators can upload a
  resume PDF (validated by `%PDF` magic bytes, max 5 MB) to Azure Blob Storage.
- **Observability** — structured JSON logging with `ILogger<T>`, plus a
  correlation ID (`X-Correlation-ID`) propagated through the request pipeline
  and into every log entry.
- **Health probes** — `/health/live` (process alive), `/health/ready`
  (Cosmos DB + Blob Storage reachable) and `/health` (JSON diagnostics).

## Tech stack

| Layer | Technology |
|---|---|
| Runtime / language | .NET 10.0, C# 12 |
| Web | ASP.NET Core MVC + REST API controllers |
| Auth | ASP.NET Core Identity (roles: `Administrator`, `Candidate`) |
| Database | Azure Cosmos DB for NoSQL (partition key `/PartitionKey`) |
| File storage | Azure Blob Storage (Managed Identity in production) |
| Identity store | In-memory by default, SQLite optional (`IdentityStore:Provider`) |
| Container | Multi-stage Dockerfile, `aspnet:10.0` runtime image |
| IaC | Bicep (`infra/main.bicep`) — Cosmos DB, Container Apps, Blob Storage |
| CI/CD | GitHub Actions with OIDC login to Azure, Docker Hub |
| Local dev | Podman / Docker Compose with the Cosmos DB emulator |

## Solution structure

```
CloudSoft.slnx            VS2022 v2 solution (no .sln file — target .csproj files)
src/
├── CloudSoft.Domain/     Entities (JobPosting, JobApplication), enums,
│                         interfaces (IRepository<T>, IBlobService), Constants
├── CloudSoft.Data/       CosmosRepository<T>, AzureBlobService / NoOpBlobService,
│                         Identity DbContext + seeder
├── CloudSoft.Services/   IJobPostingService / JobPostingService
└── CloudSoft.Web/        MVC + API entrypoint: controllers, middleware
                          (correlation ID, API key), health checks, DTOs, views
infra/
├── main.bicep            Azure infrastructure
└── provision.sh          One-time OIDC provisioning (service principal,
                          federated credential, GitHub secrets)
.github/workflows/ci-cd.yml
doc/                      Reports, assignment brief, user stories (see below)
```

Dependency direction: **Web → Services → Data → Domain**.

## Quick start (local)

Prerequisites: .NET 10 SDK and Podman or Docker.

### Option A — full stack with Cosmos DB emulator (recommended)

```bash
podman compose up --build
# or: docker compose up --build
```

The web app is then available at http://localhost:8080. The compose file
wires the web app to the Cosmos DB emulator with its well-known default
account key (see the comment in `docker-compose.yml`).

### Option B — run the web app directly

Start the Cosmos DB emulator first — `dotnet run` runs only the web app,
not the database. Use the host override file (`docker-compose.host.yml`)
so the emulator advertises `127.0.0.1` instead of its container IP, which
a host-side app cannot reach; the file is only loaded when passed
explicitly, so Option A is unaffected:

```bash
docker compose -f docker-compose.yml -f docker-compose.host.yml up -d cosmosdb
curl -k -s -o /dev/null -w "%{http_code}\n" https://localhost:8081/_explorer/index.html
# expect: 200
```

The emulator takes ~60–90 seconds to start fully, so the first `curl`
may return `000` (no response yet) even though the container shows
`Started`. Wait until `docker compose ps` shows `(healthy)` and retry
the `curl` until it returns `200` before starting the app.

Then build and run the app:

```bash
dotnet build src/CloudSoft.Web/CloudSoft.Web.csproj
dotnet run --project src/CloudSoft.Web/CloudSoft.Web.csproj
```

The app listens on port 5222 by default (or whichever port is set in
`src/CloudSoft.Web/Properties/launchSettings.json`, the `http` launch
profile).
Confirm the actual address in the startup log — search for
`Now listening on:` (a `Microsoft.Hosting.Lifetime` message) rather than
scanning the whole log; the `https` profile uses `https://localhost:7271`
(and `http://localhost:5222`).

A Cosmos DB connection string is required in Development
(`ConnectionStrings:CosmosDb`); the app throws on startup without one.
Configure it with user secrets (the emulator string is in
`docker-compose.yml`):

```bash
dotnet user-secrets --project src/CloudSoft.Web set \
  ConnectionStrings:CosmosDb "<emulator connection string>"
```

Blob Storage is optional locally: without `ConnectionStrings:BlobStorage`
or `BlobStorage__AccountUrl`, a no-op blob service is used and resume
uploads are accepted but not persisted.

On first start the app creates the Cosmos DB database/container if needed
and seeds the `Administrator` and `Candidate` roles plus a default admin
user (`admin` / `Admin123!`, overridable via `AdminSeed:*` configuration).
Change the default credentials before any non-local use.

## API

Swagger UI: `/swagger`. All `/api/*` routes require the `X-API-Key` header
(set via `ApiKey:Value` configuration; environment variable form `ApiKey__Value`); Swagger is exempt.

| Method | Route | Description |
|---|---|---|
| GET | `/api/JobPostings` | List all postings |
| GET | `/api/JobPostings/{id}` | Get one posting |
| POST | `/api/JobPostings` | Create a posting |
| PUT | `/api/JobPostings/{id}` | Replace a posting |
| DELETE | `/api/JobPostings/{id}` | Delete a posting |

Input and output use dedicated DTOs (`JobPostingDto`,
`JobPostingOutputDto`) — domain entities are never exposed directly.

Health endpoints:

| Endpoint | Purpose |
|---|---|
| `GET /health/live` | Liveness — process is alive (no dependency checks) |
| `GET /health/ready` | Readiness — Cosmos DB and Blob Storage reachable |
| `GET /health` | Diagnostic — JSON breakdown per dependency |

## Configuration

Configuration comes from `appsettings.json`, user secrets, or environment
variables (nested keys use `__`, e.g. `ConnectionStrings__CosmosDb`).

| Setting | Default | Used by |
|---|---|---|
| `ConnectionStrings:CosmosDb` | *(required in Development)* | Cosmos DB emulator |
| `CosmosDb:Endpoint` | *(required in Production)* | Cosmos DB via Managed Identity |
| `CosmosDb:DatabaseName` / `CosmosDb:ContainerName` | `CloudSoft` / `JobPostings` | Cosmos DB |
| `BlobStorage__AccountUrl` | *(none)* | Blob Storage via Managed Identity |
| `ConnectionStrings:BlobStorage` | *(none)* | Blob Storage via connection string |
| `ApiKey:Value` | *(none)* | API key middleware |
| `IdentityStore:Provider` | `inmemory` (`sqlite` optional) | Identity store |
| `AdminSeed:Username` / `AdminSeed:Password` / `AdminSeed:Email` | `admin` / `Admin123!` / `admin@cloudsoft.com` | Seeded admin user |

## Deployment

Pushes to `main` trigger `.github/workflows/ci-cd.yml`:

1. Build and push the Docker image to Docker Hub (tagged by commit SHA and `latest`).
2. Log in to Azure via OIDC (no stored Azure credentials).
3. Deploy `infra/main.bicep` (Cosmos DB with local auth disabled, Container
   Apps environment + app, Blob Storage).
4. Assign Managed Identity roles for Cosmos DB and Blob Storage.
5. Smoke-test `/health/live` with a retry loop to absorb cold starts.

The app's FQDN changes on each deployment (the Bicep `uniqueSuffix` is the
GitHub run ID), so fetch it from the Bicep `appUrl` output or the CI log
rather than bookmarking a fixed URL.

One-time Azure setup (service principal, federated credential for GitHub
Actions, resource group, `Owner` role assignment, GitHub secrets) is
scripted in [`infra/provision.sh`](infra/provision.sh).

## Documentation

Detailed material lives in [`doc/`](doc/) — this README intentionally
summarises rather than repeats it.

| Document | Contents |
|---|---|
| [`doc/reports/report1.md`](doc/reports/report1.md) | Assignment 1 report: containerisation, inner loop, first Azure deployment (PDF: [`report1.pdf`](doc/reports/report1.pdf)) |
| [`doc/reports/report2.md`](doc/reports/report2.md) | Assignment 2 report: observability, REST API, file upload & health probes, architecture review (PDF: [`report2.pdf`](doc/reports/report2.pdf)) |
| [`doc/tasks/assignment-acd-2-swe.md`](doc/tasks/assignment-acd-2-swe.md) | Assignment 2 brief (Swedish) |
| [`doc/user_stories/`](doc/user_stories/) | User stories: browse jobs, apply to a job, manage postings |
| [`AGENTS.md`](AGENTS.md) | Project knowledge base for AI coding agents (stack, gotchas, conventions) |

## Known limitations

- **Applying to a job is not implemented.** The `JobApplication` domain
  entity exists, but there is no apply UI or service operation yet
  (see [`doc/user_stories/story-2-apply-job.md`](doc/user_stories/story-2-apply-job.md)).
- **No self-registration.** There is only a login/logout flow; users are
  provisioned by seeding or manually.
- **No automated tests.** Verification is by build, local run and the CI
  smoke test.

## License

Course assignment — not licensed for reuse.
