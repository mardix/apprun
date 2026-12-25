# AppRun — Architecture and Implementation Handoff

Status: **Design specification / approved direction; implementation pending.**

AppRun is the working name for a lightweight, open-source, self-hosted application runtime evolved from Ployer. This document is the architectural handoff, not a claim that the features below have already shipped. Do not begin the architectural refactor without explicit approval. Preserve the existing working build and related fixes until the migration is ready.

## 1. Product goal and constraints

Build, deploy, scale and run web applications and background workers on privately operated infrastructure. The initial target is one Docker server, with existing multi-server management retained. AppRun takes inspiration from managed application runtimes without copying their interfaces or requiring their infrastructure.

- Simple installation via one Docker image and Docker Compose; optionally run as a standalone Rust binary.
- One Rust binary, one embedded HTML file, one persistent SQLite database.
- Build once, run multiple processes from the same image.
- Git-driven deployment, including private GitHub repositories, webhooks, environment variables, templates and deployment logs.
- One instance-wide administrator login with one password; no multi-user accounts, teams, roles or tenancy.
- Two process types only: HTTP and Worker.
- Manual replica scaling and health-aware routing; no Kubernetes, Docker Swarm, Redis, autoscaling or scale-to-zero required.
- No separate metrics, scheduler, load-balancer or frontend service. Retain lightweight, persisted HTTP traffic analytics and worker execution/runtime reports; general host/container resource monitoring remains out of scope.
- External reverse proxies are optional and independently managed.
- Preserve useful upstream functionality where it does not conflict with this scope. Prefer a focused deployment platform over another general-purpose container administration or observability system.

## 2. Target architecture

~~~text
Git repositories / webhooks
          |
          v
+---------------------------------------------------+
| AppRun: single Rust binary                        |
| - Embedded dynamic HTML management interface      |
| - REST API, authentication, WebSocket live logs    |
| - Git / build / deployment engine                 |
| - Process and replica lifecycle reconciliation    |
| - Persistent port allocator and HTTP gateway      |
| - Worker engine and integrated scheduler          |
| - HTTP traffic and worker reports                 |
| - Domain / route discovery registry               |
| - Local / remote server manager and templates     |
| - SQLite persistence                              |
+---------------------------------------------------+
          |
          v
Docker Engine: images, networks, containers
   |                              |
   v                              v
HTTP process replicas       Worker process replicas/runs

External proxy (optional) -> stable AppRun gateway endpoint
External proxy manager -> authenticated AppRun route discovery API
~~~

Use Rust/Axum for the server, Tokio for asynchronous work, SQLite/SQLx for durable state, the Docker Engine API (Bollard), and Git support (currently Git2). Preserve JWT authentication, Argon2 password hashing, encrypted secrets, request authorization, and authenticated deployment webhooks. Use WebSockets for live logs and deployment events. Minimize new dependencies and use established HTTP/proxy libraries rather than handwritten protocol parsing.

### 2.1. Single-administrator authentication

AppRun is a single-user, single-administrator system. Configure the one administrator password during initial setup; the login screen requires only that password (the administrator identity is fixed). Store only an Argon2id password hash, never plaintext. Allow changing the password under Settings → Security, requiring the current password, and provide a privileged administrative CLI reset command for recovery. No default or hard-coded password. Rate-limit failed login attempts, use secure HttpOnly SameSite session cookies over HTTPS, expire/revoke sessions, and enforce authentication server-side for the API, UI, live logs and terminal. Retain existing JWT internals if appropriate, but do not require multi-user account management.

No signup, additional accounts, invitations, roles/permissions management, teams, organizations, multi-tenancy, OAuth or SSO. The single administrator manages all applications, workers, templates, credentials and servers. Preserve narrowly scoped machine credentials for route discovery and authenticated Git webhooks; these are service credentials, not extra user logins. Safely migrate legacy authentication data to the single administrator without silently selecting an account or exposing an unauthenticated setup after initialization.

## 3. Applications, releases and process definitions

An application is a source/build and configuration boundary: Git URL, branch, build strategy, build context, Dockerfile path, image or template/Compose configuration, environment variables and target server. Keep Dockerfile builds, Git deployments, Compose support, the template system, and multi-server management. Templates may supply reusable process defaults; the template marketplace remains optional. Do not assume an arbitrary Compose stack can use the HTTP replica machinery unchanged.

### 3.1. Deployment sources and credentials

Support public and private GitHub repositories as first-class deployment sources. Public Git repositories need no credentials; private repositories support a GitHub personal access token (prefer fine-grained read-only repository access) over HTTPS or an SSH deploy key. Preserve existing Git SSH functionality. Support public and private Docker images (the latter with registry credentials), and Docker Compose from direct configuration or a Git repository.

For Git-based application creation/editing, show repository URL, optional saved Git credential, branch or tag, build context directory, Dockerfile path, and optional authenticated push-webhook deployment. Fetch/clone and build private repositories using the selected credential, with SSH host-key verification and TLS verification. Do not embed credentials in stored repository URLs, build arguments, release images, logs or API responses. Credentials are reusable across applications, encrypted at rest, and managed through Settings → Credentials; support Git tokens, deploy keys and registry credentials. Mask secrets after entry, and allow replacement or revocation without displaying secret values.

### 3.2. Process definitions and shared releases

An application can define multiple processes that share a built immutable release image. An application with only one HTTP process or only one worker is also valid. Build once per release, then run the appropriate startup command for each process. Inherit application-level environment variables and allow process overrides. Commands should support a predictable Docker entrypoint/Cmd override, preferably an argument array; shell execution should be explicit. Resolve defaults from the image when no override is configured. Give each process resource limits, restart behavior, health configuration and desired state appropriate to its type.

Example (all names and addresses are illustrative):

| Process | Type | Command | Configuration |
|---|---|---|---|
| Public API | HTTP | granian app:app | 3 replicas, internal port 8000, endpoint 20001 |
| Admin API | HTTP | python -m admin | 1 replica, internal port 8000, endpoint 20002 |
| Queue consumer | Worker | python -m workers.queue | 2 continuous replicas |
| Document processor | Worker | python -m workers.documents | 4 continuous replicas |
| Cleanup | Worker | python -m jobs.cleanup | daily schedule, one execution at a time |

All these processes can reuse the same versioned image (e.g., example-backend:release-42). A deployment of a schedule definition does not itself trigger the job unless explicitly requested.

| Capability | HTTP | Worker |
|---|---|---|
| Docker image / command | Yes | Yes |
| Environment overrides and CPU/RAM limits | Yes | Yes |
| Replicas | Yes | Continuous mode |
| Persistent endpoint / published port | Yes | No |
| Load balancing | Yes | No |
| Health | HTTP/container | Process/container |
| Continuous execution | Yes | Yes |
| Scheduled execution | No | Yes |
| On-demand execution | No | Yes |
| Execution / deployment logs | Yes | Yes |

Cron is a worker execution feature, not a third process type or a separate deployment system.

## 4. HTTP applications: stable ports and replicas

Every HTTP process owns one persistent endpoint regardless of how many replicas or releases run behind it. The operator may specify the port, or AppRun allocates a free port from a configurable range (example: 20000–29999). Keep the reservation in SQLite, unique per deployment server and applicable listener/bind address. Validate against the management port, reserved ports, Docker bindings and actual listener availability. An availability check alone is not atomic: coordinate transactional allocation and binding, handle conflicts and roll back a failed reservation.

Reserve the port through redeployments, scaling, stops and restarts; release only on explicit release or authorized deletion of the process. A stopped process may keep its port reserved and present an unavailable response rather than route to a different application. Reconcile reservations, Docker containers and gateway listeners after a restart. Do not silently reassign a stable port. Keep internal replica ports separate from the persistent endpoint.

Example:

| HTTP process | Internal container port | Stable gateway port | Replicas |
|---|---:|---:|---:|
| Public API | 8000 | 20001 | 3 |
| Console | 80 | 20002 | 2 |
| Document API | 8080 | 20003 | 5 |
| Website | 80 | 20004 | 1 |

AppRun Gateway (a proposed apprun-gateway crate) provides one shared load-balancer engine with multiple stable listeners:

~~~text
port 20001 (public API) -> api-r1:8000, api-r2:8000, api-r3:8000
port 20002 (console)    -> console-r1:80, console-r2:80
~~~

- Manual desired replica count with configurable safe limits. Start with 1 replica; scale horizontally by changing desired count.
- Give each replica a unique container identity, labels, release identifier, process identifier and runtime status. Distinguish desired and observed replica counts.
- Round-robin healthy upstreams initially. Use explicit health readiness and remove unhealthy or draining upstreams from selection. Return an appropriate unavailable response when none are healthy.
- Support HTTP streaming, WebSocket upgrades, backpressure, configurable timeouts and connection draining. Correctly handle proxy headers, request routing and hop-by-hop headers; do not invent a new HTTP parser.
- Use a shared user-defined Docker network and stable discovery/inspection of replica addresses. Individual replica ports do not need to be published to the host. Prefer private binds/network access for gateway ports; explicitly configure external exposure.
- No separate per-application proxy process. No autoscaling or sticky sessions required initially. Document that stateful workloads need their own storage/session strategy when scaled.

### Gateway networking / deployment constraints

AppRun's own container may listen on many application ports, but Docker does not automatically publish new host ports after container creation. For same-server proxies, attach AppRun and the external proxy to a shared user-defined network and route to apprun:<stable-port>. For direct host access, configure a deliberately limited published port range or an appropriate host-network deployment; do not expose the full range to untrusted networks by default. Keep the operator/admin API private or behind authenticated TLS. The gateway must also reach its app replica network. The actual advertised upstream may be a DNS name, host name or IP reachable by the proxy, not necessarily a container's transient IP. A separate server must have a reachable gateway colocated with or connected to its workloads. Retain remote-server management but implement and validate single-host gateway behavior before expanding it across hosts.

## 5. Releases, rolling deployment and rollback

Current Ployer's deployment path uses a fixed latest image tag and replaces a single named container, then points its Caddy configuration at an ephemeral published host port. The new process/replica model deliberately changes this.

1. Build a versioned image and record a release (commit, image ID or digest, build output). Do not overwrite the only known-good image.
2. For every affected HTTP process, start new replica(s) on the private network without binding the stable host endpoint directly.
3. Verify readiness before adding new upstreams to the gateway. Check available resources and support a bounded rolling strategy when appropriate.
4. Switch traffic to healthy new replicas without changing the process's domain mapping or reserved port.
5. Drain old HTTP connections with a configurable deadline, then stop/remove old replicas. Gracefully stop workers to allow in-flight jobs to finish.
6. Mark the release successful only after reconciling the desired state. On failure keep the last healthy release active when possible; retain bounded prior images/releases for rollback.
7. Rollback starts the prior image and safely repoints the gateway. Clean up only AppRun-owned obsolete containers/images under a deliberate retention policy; do not globally prune other managed workloads.

Zero-downtime rollout is a target when capacity, readiness and the application support it, not a guarantee for all workloads. Keep previous instances available during a failed build or failed health check.

## 6. Workers: one engine, three execution modes

Workers use the same image and process definition concept as HTTP processes but have no HTTP endpoint, published application port, or gateway registration.

- **Continuous:** maintain desired replica count. Restart on failure according to policy, gracefully terminate during updates, and support long-running processes, queue consumers and background compute. Consider duplicates during updates: workload semantics may require stop-before-start rather than concurrent replacement.
- **Scheduled:** execute a worker command according to a cron expression and configured timezone, starting a temporary container based on the selected release. Default to no overlap per process. Record scheduled time, start/end times, result, exit code, duration and logs. Define timeout, retry limit and missed-schedule behavior explicitly. Avoid silently replaying a large backlog after downtime.
- **On demand:** manual dashboard trigger or authenticated API call runs a temporary worker container; return an execution ID and expose its status and logs. Support configurable timeout and explicit cancellation with graceful stop.

Use an integrated Rust scheduler with SQLite-backed durable schedules, execution records and a concurrency guard; no separate cron daemon, Redis, queue broker or scheduling service. External application queue systems may still be used by continuous workers; AppRun does not implement a general-purpose message broker. No cron-specific application type or main navigation section. Keep execution records/logs useful but bounded by retention limits. Clean up ephemeral containers after capturing exit status and logs. On restart, reconcile running jobs and avoid inadvertently executing the same scheduled slot twice; exactly-once application side effects are not promised. Design worker commands to be idempotent where relevant.

Worker configuration fields: name, mode, command, optional env overrides, resource limits, target release, continuous desired replicas/restart policy, cron schedule/timezone/non-overlap policy, timeout, retry policy and stop grace period.

## 7. Reverse-proxy independence and route discovery

External proxy management is the default direction. AppRun owns deployment, stable ports, health-aware routing and domain-to-endpoint records; an external Caddy/Nginx/other service owns public HTTPS and reverse-proxy configuration. HTTP applications should also work without a reverse proxy when their gateway endpoint is reachable.

Expose an authenticated, read-only discovery API. Proposed endpoint and response:

~~~http
GET /api/v1/routes
Authorization: Bearer <scoped-read-only-token>
~~~

~~~json
{
  "revision": 42,
  "routes": [
    {
      "application": "example-backend",
      "process": "api",
      "domain": "api.example.com",
      "upstream": "apprun:20001",
      "port": 20001,
      "enabled": true
    },
    {
      "application": "example-frontend",
      "process": "web",
      "domain": "app.example.com",
      "upstream": "apprun:20002",
      "port": 20002,
      "enabled": true
    }
  ]
}
~~~

The exact schema can be extended with stable route identifiers, target server, scheme and wildcard/TLS intent where useful. Provide a full authoritative snapshot with monotonic revision/ETag or equivalent, so an external service can poll and determine additions, changes and deletions idempotently. Optional event notifications later; polling is sufficient initially. Do not include secrets, internal replica addresses, environment variables or admin credentials in discovery responses. Validate/normalize domains, enforce ownership and prevent duplicate active routes. Increment the revision only for changes affecting published routes. Consumers should reconcile only the routes they own.

Example external Caddy configuration when connected to the shared network:

~~~caddyfile
api.example.com {
    reverse_proxy apprun:20001
}
app.example.com {
    reverse_proxy apprun:20002
}
~~~

Proxy modes:
- **External (default):** publish discovery records and stable upstream addresses. No direct Caddy writes, reloads or admin calls.
- **Managed Caddy (optional):** retain and refactor upstream's Caddy integration into an explicit mode. Use a safe, scoped integration with the existing proxy; do not assume that Caddy is installed inside AppRun's container or that its local config files are available. Avoid rewriting unrelated proxy configuration.
- **None:** no automatic reverse proxy changes; direct reachable endpoints still work.

The current Ployer client writes apps.caddy and invokes caddy reload locally; the runtime image does not contain the Caddy binary. Merely changing the admin URL does not solve that coupling. Decouple all startup reconciliation, deployment, domain and dashboard settings paths from mandatory Caddy access. Never expose the Caddy Admin API publicly; use a restricted private connection if a managed integration is enabled. Route discovery is independent of whether direct Caddy integration is enabled.

## 8. Single-file frontend

Replace SvelteKit with one self-contained dynamic HTML file:

~~~text
frontend/
  index.html
~~~

Embed the HTML into the Rust binary and serve it from the API server. Use semantic HTML, embedded CSS, vanilla JavaScript, fetch/REST for operations and WebSocket events for live logs and state. No separate frontend server, Svelte, TypeScript compilation, Vite, Bun, npm install, package lockfiles or frontend Docker build stage. Prefer a responsive, compact and accessible interface with explicit action states and error handling. Render untrusted data (logs, repository fields, commands, labels) as text; avoid injecting HTML. Keep authentication and authorization checks on the server.

Navigation: Applications, Servers, Templates, Reports, Settings. Settings includes General, Credentials, Networking & Proxy, and Security (single administrator password change). No user-management, team, separate cron or infrastructure-metrics sections. Reports is dedicated to application traffic and worker execution/runtime analytics, with a retention configuration under Settings. The new-application form offers HTTP or Worker, server selection and source (Docker image, Git repository or Compose); show only relevant source and process settings. The Add Worker action inside an existing application defaults to its release image and inherited environment; expose command, mode, replicas for continuous workers, schedule/time zone/overlap policy for scheduled workers, execution timeout where appropriate, and resource/env overrides. Workers never require a domain or published HTTP port. Application detail: Overview, Processes, Deployments, Environment, Domains, Logs, Settings. The Processes tab provides HTTP/Worker selection, editable commands, shared defaults and overrides, port and health settings for HTTP, mode-specific worker controls, resource limits and an add-process action. Display assigned port, reachable upstream, domain, desired/running/healthy replica counts and proxy mode. Provide deployment, scale, start, stop and worker trigger controls. Show individual execution history/logs under workers and cross-application execution analytics in Reports. Retain the existing browser terminal capability if it can be safely supported in the single-file interface; evaluate the appropriate terminal implementation without reintroducing the npm build chain. Keep WebSocket log and terminal access authenticated.

### Approved visual direction

The approved AppRun look and feel combines the Dark Operations layout with the Developer Workspace navy-and-cyan theme. Treat the visual mockups as design references for the single embedded HTML UI, not production code or a replacement for the functional requirements in this handoff.

- Dark developer console: page background #0B1422, surfaces #111E2D, primary accent #22D3EE, healthy/success #22C55E, blue-gray borders, high-contrast white/slate text. Use restrained violet for worker types and amber for scheduled/warning states; use status text in addition to colors. Keep compact typography, restrained rounding, consistent spacing, keyboard focus and accessible contrast.
- Persistent left navigation: Applications, Servers, Templates, Reports, Settings; single administrator identity and global search. No redundant top navigation or unnecessary dashboard cards.
- Applications screen: dense, searchable/filterable operations table with name/type, replica counts, stable endpoint, last deployment and status. Selecting an application opens a contextual right-hand panel for release, deploy/scale, HTTP and worker process controls, routes, logs and settings; provide full details when needed. A dismissible bottom-docked live log panel uses monospace typography and a process filter.
- Create Application and Add Worker forms use the same dark theme, compact labelled fields and conditional HTTP/Worker and source/credential options. Support private GitHub credentials and inherited application images for added workers. Within workers, display only mode-relevant fields; no HTTP port/domain for a worker.
- Reports keeps the same shell, theme and density. Include date range/server/application filters, HTTP traffic time-series and busiest-site rankings, error/latency summary, worker runtime and outcomes, and access-log drill-down. Use real computed values; mockup numbers and example strings are illustrative and may be internally inconsistent. Scheduled and on-demand workers have execution duration, not 24-hour uptime.
- Reference gallery: [approved dashboard, creation forms and Reports mockups](docs/mockups/index.html). The gallery is documentation only; do not bundle its sample data or embedded image assets into the runtime. Implement the actual UI using semantic HTML, CSS and vanilla JavaScript rather than raster screenshots.

### 8.1. Reports: HTTP traffic and worker activity

AppRun should capture and persist useful application-level operational analytics, not general host/container CPU, RAM or network monitoring. Reports is a top-level section in the single-file HTML UI. It uses the existing Rust API and SQLite database without an external analytics service, metrics database or separate collector.

**HTTP traffic and access logs**

- Instrument the integrated HTTP gateway once per incoming request, associating traffic with the stable application/process ID, server and matched domain when available; count retries separately from incoming requests. Exclude internal readiness probes and management traffic from site rankings by default. Record the time, HTTP method, response status or gateway error, request duration, and optionally request/response bytes when measurable. Include a request ID for diagnostic correlation. Treat WebSocket upgrades as HTTP handshakes and streamed requests as completed/aborted on termination; document how long-lived connections affect duration.
- Keep structured, bounded access logs for recent troubleshooting, with search/filter by application, HTTP process, domain, time, status and method. Do not store bodies, cookies, authorization headers, query strings or raw client IP by default. Optional path logging must be explicitly enabled and redact sensitive values; exclude high-cardinality URLs from aggregate dimensions. Do not conflate true unique visitors with request counts.
- Capture traffic in external, managed Caddy and direct-port modes whenever requests traverse the AppRun gateway. Do not count traffic that bypasses it; external-proxy rejected requests and cache hits served before the gateway are not observable. Show source/coverage and distinguish zero traffic from unavailable data. Do not require proxy-specific logs or credentials as a prerequisite.
- Report request counts and requests per second/minute, successful and failed requests (status classes and gateway failures), error rate, response latency (average and p95 where supported by bounded histograms), and transferred bytes where available. Rank the busiest applications/domain mappings by requests for the selected period ("hot sites"), not resource utilization. Aggregate across all replicas without double-counting.

**Worker activity and runtime**

- Share the durable worker execution history with reporting. For scheduled and on-demand executions, persist execution ID, worker/process and application IDs, server, trigger type, scheduled/start/finish timestamps, elapsed runtime, status and exit code when available. Include skipped, failed, timed-out and cancelled executions with explicit outcomes. Record scheduling delay separately from execution duration.
- For continuous workers, capture per-replica start/stop/restart timestamps, current uptime, completed running intervals, restart counts and observed running time; aggregate replica runtime separately from elapsed wall-clock time. Do not claim to know the number or duration of internal queue jobs unless the application explicitly supplies that information; worker runtime is container/process runtime.
- Show total executions, success/failure counts and rate, runtime totals and average/p95 where supported, busiest workers by execution count and runtime, runtime trends, and recent executions. Keep individual execution logs accessible from the worker details. Reconcile interrupted intervals on restart and avoid duplicate execution records.

**Reports UI**

- Overview: date range (last hour, 24 hours, 7 days, 30 days, custom), server/application filters, request total, error rate, activity and busiest applications.
- HTTP Traffic: multi-series time chart of request volume by HTTP application (top series plus Others), selectable by domain/process; top-sites table with request totals, error rate and latency; status/latency trends; recent access logs.
- Workers: chart of execution counts, runtime and outcomes over time; rankings by total runtime/executions; continuous-worker uptime/restarts and recent scheduled/on-demand runs.
- Keep charts responsive, accessible and embedded in the same dynamic HTML using lightweight native SVG/Canvas or similarly small bundled code. No required third-party CDN. Provide meaningful empty states, human-readable times, correct unit labels, and click-through filters to application or worker details. Show data freshness and report any dropped samples or unavailable server data.

**Persistence and overhead**

- Store raw HTTP access log records for a short configurable period; persist compact per-minute/per-hour aggregated counters, byte counts, duration sums and bounded latency histograms keyed by application/process/server/domain (as applicable) and time bucket. Do not average percentile values across buckets; merge histogram counts. Store UTC timestamps, display in the selected time zone.
- Reuse worker execution rows and keep continuous-replica runtime intervals plus rollups as needed. Use stable IDs and preserve useful historical labels when an application is renamed/deleted, subject to retention.
- Use bounded, non-blocking buffers and batch database writes/rollups so traffic does not require a synchronous SQLite write per request. Use transactions, indexes, bounded report queries and incremental retention cleanup. If the buffer fills, prioritize serving HTTP traffic and report dropped samples; do not silently present incomplete counts as exact. Flush on graceful shutdown and document possible recent data loss on abrupt failure. For remote servers collect only from observable gateway/worker events, with idempotent writes, consistent IDs and visible coverage.
- Retention is configurable, with proposed starting defaults of 7 days for raw HTTP access logs, 30 days for detailed/minute-level observations, and 365 days for compact hourly/daily aggregates. Keep the existing worker execution-log retention policy compatible, and retain only necessary historical data. Prune/compact incrementally, provide storage usage/retention settings, and allow retention caps without changing deployment behavior.
- Require the single administrator session for reports and access logs. Do not expose traffic records through the external route-discovery API. Permit metrics collection to be disabled through Settings if desired; retain worker operational status and deployment health independent of reporting.

## 9. Proposed Rust workspace

Rename the product and internal crate identifiers deliberately during migration (names below are a proposed target layout, not existing crates):

~~~text
apprun/
  Cargo.toml
  Cargo.lock
  Dockerfile
  docker-compose.yml
  HANDOFF.md
  frontend/index.html
  migrations/
  config/
  crates/
    apprun-core/       # models, configuration, encryption
    apprun-api/        # API, UI, auth, WebSocket
    apprun-db/         # SQLite schema / repositories / migrations
    apprun-docker/     # Docker image / lifecycle operations
    apprun-git/        # Git / deploy keys / repository operations
    apprun-server/     # local and remote server management
    apprun-templates/  # reusable templates and Compose parsing
    apprun-gateway/    # allocated listeners and replica routing
    apprun-worker/     # worker lifecycle and scheduling
    apprun-proxy/      # route discovery and optional managed proxy
~~~

Keep the single executable distribution. Separate internal crates only where their boundaries simplify ownership; no unnecessary microservices. Preserve remote SSH management and private repository deploy-key functionality. Preserve template/Compose parsing and do not remove the template crate merely to remove the marketplace.

## 10. Persistence and API

Expected SQLite entities: applications, process definitions, versioned releases/deployments, replica instances, port reservations/listeners, domains/routes, worker execution history/schedules, HTTP access logs and time-bucketed HTTP traffic aggregates, worker runtime intervals and optional report aggregates, encrypted environment variables and settings, servers, a single administrator password-hash/configuration record, sessions (if server-managed), and encrypted reusable credentials. Preserve existing IDs and configuration where possible. Migrations must be versioned and safe; add new schema, migrate existing apps into a default process and reconcile existing ephemeral port mappings without accidentally exposing applications or losing data. Avoid destructively deleting legacy metrics tables until migration/retention policy is explicit. Enable appropriate SQLite constraints and transactions.

Illustrative API surface (exact route names may evolve; preserve backward compatibility where practical):

| Method / path | Purpose |
|---|---|
| GET /api/v1/applications | List apps |
| POST /api/v1/applications | Create app |
| POST /api/v1/applications/:id/deploy | Build/deploy release |
| GET /api/v1/applications/:id/processes | List definitions |
| POST /api/v1/applications/:id/processes | Create process |
| PATCH /api/v1/processes/:id | Update settings |
| POST /api/v1/processes/:id/scale | Set desired replica count |
| POST /api/v1/processes/:id/start | Start process |
| POST /api/v1/processes/:id/stop | Stop process |
| POST /api/v1/workers/:id/run | Trigger execution |
| GET /api/v1/workers/:id/executions | Execution history |
| GET /api/v1/routes | Authenticated route discovery |
| GET /api/v1/ports | Port reservations |
| GET /api/v1/health | AppRun health |
| GET /api/v1/reports/http | Time-bucketed HTTP traffic and busy-site rankings |
| GET /api/v1/reports/workers | Worker activity, runtimes and outcome aggregates |
| GET /api/v1/reports/access-logs | Filtered, paginated HTTP access logs |
| WS /api/v1/ws | Deployment/run events and live logs |

All changes require appropriate authorization. Use asynchronous execution/job IDs for long-running tasks and make lifecycle operations idempotent where possible. Keep sufficient logs for debugging and persist the HTTP traffic and worker runtime reports described in section 8.1. Historical host/container CPU/RAM/network monitoring and general-purpose statistics collection remain out of scope. Report queries support bounded time ranges, bucket intervals, application/server/process/domain filters as applicable, pagination for logs, and authenticated read access.

## 11. Configuration and distribution

Proposed environment variables (not yet supported; document migrations from the existing PLOYER_ variables during implementation):

~~~yaml
APPRUN_PORT: "3001"
APPRUN_DATABASE_URL: "sqlite:///data/apprun.db?mode=rwc"
APPRUN_JWT_SECRET: "${APPRUN_JWT_SECRET}"
APPRUN_PROXY_MODE: "external"
APPRUN_PORT_RANGE_START: "20000"
APPRUN_PORT_RANGE_END: "29999"
APPRUN_APP_NETWORK: "apprun"
~~~

Example target Compose layout, illustrative only; image and variables must be implemented first:

~~~yaml
services:
  apprun:
    image: apprun:local
    container_name: apprun
    restart: unless-stopped
    ports:
      - "3001:3001"
    environment:
      APPRUN_PORT: "3001"
      APPRUN_DATABASE_URL: "sqlite:///data/apprun.db?mode=rwc"
      APPRUN_JWT_SECRET: "${APPRUN_JWT_SECRET}"
      APPRUN_PROXY_MODE: "external"
      APPRUN_PORT_RANGE_START: "20000"
      APPRUN_PORT_RANGE_END: "29999"
      APPRUN_APP_NETWORK: "apprun"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - apprun_data:/data
    networks:
      - apprun
volumes:
  apprun_data:
networks:
  apprun:
    name: apprun
~~~

Attach the external proxy to the shared Docker network or configure an explicitly scoped host-port exposure strategy. The example publishes only the management port; it does not publish every dynamic gateway port to the host. The Docker socket grants broad control over the host and must be treated as a privileged interface. Restrict AppRun management access, enforce authorization, never log secrets and never commit real credentials. Use strong secrets, private network access or TLS as appropriate. Do not require extra privileges or expose public listeners unnecessarily.

The current repository already includes independent build fixes: the Bun lockfile was repaired for the missing xterm dependencies (398224e), and the Dockerfile updated to Rust 1.91.1 Alpine with Cargo Chef 0.1.79 pinned (f22483a). The complete image build was not verified in the prior work. Future work should remove the frontend build stage only when the embedded HTML replacement is functional, maintain a minimal multi-stage Alpine runtime, align RUSTFLAGS between Cargo Chef and final build for cache consistency, audit unused dependency features, strip release symbols, consider thin LTO with measured size/time trade-offs, and validate SQLx offline metadata before switching to offline compilation. Cargo Chef and the Rust toolchain are build-time dependencies, not final runtime dependencies. Benchmark before claiming memory or image-size savings.

## 12. Agreed feature decisions

| Feature | Decision |
|---|---|
| Product working name | AppRun |
| Rust, SQLite, Docker Engine, Git | Keep |
| Authentication, encrypted secrets, private deploy keys, webhooks | Keep; simplify to one administrator password |
| Private GitHub repositories with PAT or SSH deploy key; private registries | Support; reusable encrypted credentials |
| Multiple users, teams, roles, invitations, multi-tenancy, OAuth/SSO | Out of scope |
| Dockerfile builds, Compose deployments, template system | Keep |
| Local and multi-server management | Keep |
| Application health checks, logs, browser terminal | Keep |
| Caddy | Optional integration; external proxy discovery first |
| Persistent port allocation | Add |
| Manual HTTP and continuous-worker scaling | Add |
| Integrated gateway, healthy upstream selection | Add |
| Rolling deployment, versioned images, rollback | Add |
| Standalone workers, multiple processes per image | Add |
| Worker scheduled and on-demand modes | Add |
| Authenticated domain-to-upstream discovery | Add |
| Single embedded dynamic HTML UI | Add |
| Approved dark operations layout and navy/cyan developer theme | Implement consistently; use visual reference gallery |
| SvelteKit, frontend build tooling, frontend package dependencies | Remove after UI is replaced |
| Historical host/container resource metrics and continuous CPU/RAM/network collection | Remove |
| Persisted HTTP access logs, traffic analytics and busiest-site rankings | Add |
| Persisted worker execution times, outcomes, continuous uptime and restart reporting | Add |
| Reports page, time-series charts and configurable retention | Add |
| Application health checks and disk-space safety warning | Retain |
| Autoscaling, scale-to-zero, Kubernetes, Swarm, separate queue, metrics DB | Out of scope |

Resource limits are configuration, not monitoring; retain them. The existing 60-second historical container stats aggregator and periodic stats retention cleanup are redundant for this project. Preserve a low-cost host disk-space warning independently if useful, keep application and remote server connectivity health, and avoid removing dependencies solely on the assumption that they are unused. Do not drop Git SSH authentication when adjusting remote/server code.

## 13. Implementation phases (not authorized by this document)

1. Establish a reproducible baseline build and regression tests; take care of the existing working tree. Adopt AppRun naming with explicit config/data migration compatibility and build the single embedded HTML UI while retaining required management functionality.
2. Add application/process/release/replica models, migration and process API. Preserve existing single-process app behavior.
3. Implement persistent port allocation, private networking, integrated gateway and route discovery; decouple mandatory Caddy initialization and route writes.
4. Support HTTP manual replica scaling, readiness, rolling replacement, rollback and reconciliation after restart.
5. Implement workers with continuous desired replicas, scheduled runs and on-demand execution, graceful shutdown, concurrency limits and logs. Instrument HTTP gateway traffic from phase 3 and worker execution events here; add SQLite access-log storage, runtime events and rollups, retention, authenticated reporting APIs and the Reports UI.
6. Finish optional managed proxy integration, templates/Compose and remote-server compatibility checks. Remove historical infrastructure resource monitoring and its UI without breaking health/deployment/execution status or the new HTTP/worker reporting.
7. Optimize release binary and Docker build, validate migration, documentation, security and operation on one Docker server; measure runtime resource usage and build performance before making quantitative claims.

## 14. Acceptance criteria

- A clean Rust-only Docker build serves the single HTML interface without Node/Bun/Svelte or a frontend build stage.
- A Git-backed HTTP app builds once, runs 1 or more desired healthy replicas and is reachable through one stable allocated port; duplicate reservations are rejected.
- Scale from 1 to 3 to 1 replica without changing port/domain. A failed build/readiness check leaves the last healthy release serving when possible; rolling deployment drains old connections.
- Allocated ports and routes survive restart, stop/start and redeployment; release frees only the intended reservation.
- A standalone continuous worker runs a configured command without a public port; worker replica count and restart policy function.
- A scheduled worker executes on its cron schedule without overlap by default; on-demand API/dashboard runs provide execution ID, logs and exit status. Interrupted or missed schedules have documented behavior.
- Multiple HTTP and worker processes can share a release image while respecting process-specific commands, env overrides and limits.
- External/none proxy mode does not invoke Caddy or modify proxy files. The authenticated route API accurately publishes domain/upstream mappings and revisions, excludes secrets and removes deleted mappings. An independent reverse proxy can consume it.
- Preserve Git auth, template/Compose workflows, remote-server management, encrypted env storage, auth, health checks and live logs. Validate remote features separately if cross-host gateway support is staged.
- Deploy a private GitHub repository using a saved PAT or SSH deploy key, and a private image using registry credentials. Validate branch/tag selection, Dockerfile/build context, authenticated webhooks and credential rotation; credentials must not appear in logs, images or API responses.
- First-run administrator password setup, password-only login, logout, password change and CLI recovery work; verify password hashing, login throttling, secure sessions, server-side API protection and that additional user accounts cannot be created.
- General infrastructure metrics collection/history is disabled/removed without losing required health, desired/observed replica or execution status; no new background metrics service.
- Generate HTTP traffic through multiple replicas and domains; verify counts, top-site rankings, status/latency trends, route attribution and bounded access-log queries; confirm correct behavior for failed upstreams, retries, long-lived connections and unobserved traffic. Reports survive AppRun restart.
- Verify continuous-worker runtime and restarts, scheduled and on-demand execution duration/outcomes, timeout and failure reporting without claiming internal job-level instrumentation. Confirm correct aggregation and deduplication after restart.
- Test SQLite batch writes, retention/limits, report filters, privacy/redaction, administrator-only access, and reporting load with representative traffic; deployment and gateway responsiveness must remain acceptable under load.
- No unrelated Docker containers/images/routes are modified or pruned. Test resource limits, permission checks, private networking, UI input sanitization and restart reconciliation.

This handoff is the current architectural decision record. Keep the project focused: build, deploy, scale, route and execute applications; everything else is optional or outside the scope.
