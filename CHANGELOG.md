# Changelog

## v0.13.6 — 2026-12-31

- Explain how to inject the master password at launch and protect process environments, legacy files and backups. Use HTTPS for remote management APIs and restrict plaintext examples to unauthenticated loopback.
- Documentation and release metadata only. Runtime behavior and governance are unchanged.

## v0.13.5 — 2026-12-29

- Reject empty, null or undecodable JSON reads with an explicit API error. Keep legitimate empty write acknowledgements.
- Route malformed nonempty write responses through the existing uncertain-outcome path.
- Preserve metrics text and reject unreadable inventory responses.

## v0.13.4 — 2026-12-29

- Declare sensitive configuration/query bodies and values at the MCP and applicable direct CLI audit call sites; new audit parameters use the existing redactor. Raw input still reaches the operation unchanged.
- Add 10 privacy regressions covering 3 MCP field cases and 1 direct CLI cases, including pending write intents and completion outcomes where applicable.
- Preserve authorization, risk levels, budgets, operation results, undo behavior and historical audit/undo data.

## v0.13.3 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

## v0.13.2 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.13.1 — 2026-11-06

- Clarified the searchable display name to identify the supported products. Install IDs and API behavior are unchanged.

## v0.13.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.12.0 — 2026-10-15

### Fixed
- Traefik `list_routes` / `route_rca`: a router with no explicit priority (or
  priority 0, which Traefik ignores) was read as priority 0, so every such route
  sorted to the bottom and the shadowed-route verdicts were computed in the
  wrong match order. Traefik's documented default is the rule length; that is
  now the effective `priority`, with `prioritySource` (`explicit` /
  `ruleLength`) saying which applied.

## v0.11.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `proxy_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `proxy-aiops-mcp` could start another tool's server, and
  `proxy-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `proxy-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `proxy_aiops.mcp_server`.

## v0.10.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

## v0.9.4 — 2026-09-17

### Fixed
- `agent-guardrails.md` promised, in the table headed "what the tool enforces — do not
  waste prompt budget on these", that all four RCAs "rank findings worst-first" with
  "priority in the payload". `backend_health_rca` sorts its findings on an internal score
  removed before return, and `route_conflict_analysis` is in the proxy's own evaluation
  order — route priority, which is not returned, and which is match order rather than
  severity. `error_rate_rca` and `cert_expiry_sweep` are genuinely checkable (`errorRatePct`
  with a `critical`/`warning` `severity`, and `daysToExpiry`), and the row now says only
  that. The copyable system prompt gained a line about not reading priority off position.

## v0.9.3 — 2026-09-15

### Fixed
- CLI commands that read the engine without calling an MCP tool now write an
  audit row, as every MCP call does: they run through the same `@governed_tool`
  harness, budget and runaway guard included. Before, an operator's CLI reads
  left no trace in `audit.db`, contrary to the documented guarantee that MCP
  and CLI are audited alike. A test fails if any engine command escapes it.

## v0.9.2 — 2026-09-12

### Changed
- **The ClawHub bundle plugin moved from `@aiops-tools/proxy-aiops` to
  `@zw008/proxy-aiops`**, matching the publisher the skill has always been under.
  ClawHub cannot move a package between scopes — the scope is the publisher
  identity — so this is a republish under the new name; the old name is
  withdrawn. Install with:
  `openclaw plugins install clawhub:@zw008/proxy-aiops`. Nothing about the Python
  package, the CLI, the MCP server or the Claude Code plugin changes.

## v0.9.1 — 2026-09-12

### Added
- **The OpenClaw install path is documented.** The ClawHub bundle channel went
  live but neither the README nor this skill said how to install from it:
  `openclaw plugins install clawhub:@aiops-tools/proxy-aiops`. States the `uvx`
  prerequisite (without it the skill installs but reports `Visible to model:
  no`) and that the MCP server is pinned to this exact release.
- **Where an exported master password lives** is now stated next to the
  instruction to export it: readable by every process the shell starts, and
  kept in shell history.

## v0.9.0 — 2026-09-12

### Added
- **Installable as a Claude Code plugin.** `.claude-plugin/plugin.json` plus a
  root `.mcp.json` make this repo a plugin, so `/plugin install proxy-aiops@aiops-tools`
  delivers the skill and registers the MCP server in one step. The server is
  pinned to the exact package version the manifest declares, so an audit row
  stays traceable to the code that produced it. Nothing about the tool itself
  changed — the CLI and the standalone MCP server work exactly as before.
- **Installable from ClawHub as an OpenClaw bundle plugin** (`@aiops-tools/proxy-aiops`): one install delivers the skill *and* its MCP
  server, pinned to this exact release. `clawhub.ai/plugins`.

### Fixed
- **The skill was invisible to the model in OpenClaw.** Its metadata
  declared `requires.config` (OpenClaw reads that as config *keys*, not file
  paths, so it can never be satisfied), `requires.env` and `requires.bins`
  naming our own CLI — which a plugin user never has on PATH — plus a
  `primaryEnv` that turned a config path into an API-key prompt. Measured on
  OpenClaw 2026.6.35: `Visible to model: no`. It now requires
  `anyBins: [proxy-aiops, uvx]` — either one suffices — with every variable kept
  in `optional.env` (still declared, no longer a load gate), which the same
  command reports as `Visible to model: yes`.
## v0.8.0 — 2026-08-10

### Fixed
- **An undetermined outcome no longer exits as a plain failure.** A write whose response was lost carries *both* `error` and `outcomeUnknown`, and the harness deliberately judges unknown first when writing the audit row — the change may have taken effect, so a blind retry could apply it twice. The CLI guard judged `error` first, so the audit said "may have taken effect" while the exit status told a script it had not happened. The two layers now agree (exit 2, not 1), and a test pins the ordering so it cannot silently flip back.
- **A failed read-back after a landed write is undetermined, not failed.** `set_server_weight` verifies the new weight by re-reading the server; when that read failed the whole call raised, auditing a change that *had* happened as an error and recording no undo token for it — the mirror image of reporting an unconfirmed write as a success. It now returns `outcomeUnknown` with the prior weight and the read-back error.
- **HAProxy runtime server writes could never have worked on Data Plane API v3.** `set_server_state` and `set_server_weight` addressed `/v3/services/haproxy/runtime/servers/{name}?backend={backend}` — the **v2** shape under a v3 prefix. v3 did not merely renumber that resource, it restructured it: the backend moved into the path (`/runtime/backends/{backend}/servers/{name}`). Every drain/maint/ready and every weight change 404'd, on every HAProxy 3.x. Settled against the Data Plane API's own `/v3/specification`, which offers no `/runtime/servers/{name}` at all. The registry now carries the v3 shape and the connection reshapes it — not just re-prefixes it — for servers still on v2. Verified live: drain really drained (all subsequent traffic moved to the other server), and `undo apply` restored `ready`.
- **`set_server_weight` claimed a change the server never made.** Data Plane API 3.0.22 represents a runtime server as `{address, admin_state, id, name, operational_state, port}` — no weight — and answers a PUT carrying one with **200 while changing nothing**. The tool reported `"weight": 25` for a server still weighted 1, and captured a null prior state, so there was nothing to undo either. It now refuses with a teaching error naming what the API actually exposes, and on builds that do support weight (3.4.1 verified) it reads the value back and refuses to report a weight that did not stick. This is a Data Plane API build capability, not a v2-vs-v3 split — both were measured.
- **Integer counters stopped rendering as floats** (bug class #2). `hrsp2xx`/`hrsp4xx`/`hrsp5xx` and `rate` came back as floats while `requestsTotal`, `currentSessions` and `weight` beside them were ints — one payload disagreeing with itself — and the error-rate RCA reported `requestsTotal: 137.0` / `errors5xx: 37.0`. The Traefik path had the same defect from accumulators seeded `0.0`. Confirmed against live counters on both platforms (HAProxy 3.0 and Traefik 3.3); genuine fractions (`errorRatePct`, `avgLatencyMs`, `daysToExpiry`) stay floats.
- **Error messages no longer name the wrong API generation.** The HAProxy platform label was pinned to "Data Plane API v2", so failures on a `/v3` path reported v2 — pointing anyone debugging at the wrong generation.

## v0.7.0 — 2026-08-03

### Fixed
- **Undoing a deleted array element could never work.** `delete_config_path` is a high-risk write that records an undo, but its inverse re-created the subtree with POST — and once `routes/1` is deleted the array is shorter, so Caddy answers *"array index out of bounds"*. Array paths (`routes/N`, `handle/N`, `upstreams/N`) are the norm in a Caddy config, so the token for a destructive write was routinely un-replayable. The inverse now inserts with PUT, which is Caddy's insert-at-index. Verified live against Caddy 2, including deleting the **last** element and restoring it into an empty array.
- **`set_config_value(insert=True)` no longer pre-reads the index.** There is nothing at that index by definition, and Caddy answers a GET of an out-of-range index with **400, not 404**, so the pre-read re-raised and the insert never reached the wire — which is what made the undo above look like a rejected write rather than a missing capability.
- **`undo apply` replays against the target the original write ran on.** It dispatched the inverse against whatever target the *caller* named — in practice the config's first entry — while the write's own target sat unused in the undo record. On a multi-target config the inverse therefore ran against the wrong host; it only looks harmless because the resource usually is not there, but two hosts holding the same name and the inverse **succeeds on the wrong one, silently**. An explicitly named target still wins. Line-wide: all 24 copies had the identical defect. Caught live in container-host-aiops, where a stop recorded against a Podman target replayed against a Portainer one.

## v0.6.0 — 2026-08-02

### Changed (BREAKING)
- **Requires MCP SDK 2.0** (`mcp[cli]>=2.0,<3.0`). `mcp.server.fastmcp` no longer exists in 2.0; the server is now built with `MCPServer` and reports its package version in the stdio handshake.

### Fixed
- **`undo apply` works from the CLI.** Every write tool is imported lazily inside its own CLI command, so a CLI-driven undo ran in a process where the inverse tool was never registered and failed with "inverse tool is not registered" — for every write tool. Only the MCP entry point, which imports the whole server, worked. Found while live-verifying against a real cluster.
- **An undetermined outcome is audited `unknown`, not `ok`.** The harness only classified a result as undetermined when the payload *also* carried an `error` key, so a write that looked successful but had not been confirmed was recorded as a success.


## v0.5.0 — 2026-07-21

### Changed (BREAKING)
- **Removed the authorization layer** — read-only mode, the approver gate, and rules.yaml deny are gone. The skill no longer decides read vs write; that is the agent's judgement or the connecting account's permissions. `<PREFIX>_READ_ONLY` now has no effect (a startup warning is logged); `<PREFIX>_AUDIT_APPROVED_BY`/`_RATIONALE` are optional audit annotations.
- The retained guarantee is **unbypassable audit over MCP and CLI alike** — no unaudited entry point. Harness = audit + runaway safety guard + undo + sanitize; `risk_level` is a descriptive audit label, not a gate.

See RELEASE_NOTES.md for tool-specific changes.


## v0.4.0 — 2026-07-20

### Fixed
- **Caddy config writes refuse the `admin` subtree.** The Caddy admin API is this tool's own transport, and `admin` is an ordinary top-level key in the config tree — so `set_config_value("admin/disabled", true)` tore down the listener mid-request and left the undo with nowhere to go.
- Harness: a write whose response is lost is audited `status=unknown`, not `error` — it may have taken effect. Undo tokens gain `effectVerified` (undo.db migrated in place).
- Harness: a dry-run no longer records an undo token, and no longer requires a named approver. Guards now run on the preview path.
- Truncated strings end in an ellipsis instead of being cut silently; error messages are capped at 800 chars, not 300.

See RELEASE_NOTES.md for the full detail.

All notable changes to proxy-aiops are documented here. This project adheres
to [Semantic Versioning](https://semver.org/).

## v0.1.0 — 2026-07-17

Initial preview release: governed AI-ops for **Traefik**, **Caddy** and
**HAProxy** reverse proxies / load balancers, with a bundled governance
harness. One MCP server spans all three platforms via a per-target `platform`
field; an explicit support matrix raises teaching errors for ops a platform
cannot do (never a silent no-op).
**Mock-validated only — not yet verified against a live proxy.**

### Added

- **26 MCP tools** (21 read, 5 write), every one wrapped with the bundled
  `@governed_tool` harness (audit, policy, token/runaway budget, undo,
  risk-tiers):
  - **Status (read)** — `proxy_overview`, `version_info`, `list_entrypoints`.
  - **Routes (read)** — `list_routes` (normalised hosts/paths across
    platforms), `route_detail`, `find_route` (static host/path match).
  - **Services (read)** — `list_services`, `service_detail`, `list_upstreams`
    (server-level up/down/maint/drain + check info), `upstream_detail`,
    `list_middlewares`.
  - **Certificates (read)** — `list_certificates` (TLS domain inventory +
    optional bounded live handshake probe).
  - **Traffic (read)** — `traffic_stats`, `error_counters` (traefik /metrics
    text parsed per status code; haproxy Data Plane stats per class).
  - **Config (read)** — `config_snapshot`, `search_config`, `get_config_value`.
  - **Flagship analyses (read)** — `backend_health_rca`, `cert_expiry_sweep`,
    `error_rate_rca`, `route_conflict_analysis` — transparent heuristics that
    report their numbers, not a black-box verdict.
  - **Writes** — caddy `set_config_value` (med, prior subtree captured →
    undo restores it), `delete_config_path` (**high**, subtree captured → undo
    re-creates it), `load_config` (**high**, full prior config snapshotted →
    undo re-loads it); haproxy `set_server_state` (med, ready/drain/maint,
    undo restores prior admin state), `set_server_weight` (med, undo restores
    prior weight). Every write takes a `dry_run` preview; high-risk writes
    require an approver.
- **Platform abstraction with a support matrix** — a name-keyed registry maps
  each target's `platform` (`traefik` / `caddy` / `haproxy`) to its auth style
  + REST resource paths, and unsupported ops raise **teaching errors**:
  traefik writes point at its providers, haproxy config edits point at the
  runtime writes, caddy error counters point at access logs.
- **Encrypted secret store** — the haproxy Data Plane API password (required)
  or an optional Basic-auth credential for traefik/caddy is stored encrypted
  in `~/.proxy-aiops/secrets.enc` (Fernet + scrypt); never plaintext on disk.
  Traefik/caddy targets without a secret are treated as unauthenticated
  localhost endpoints. Legacy `PROXY_<TARGET>_SECRET` env var honoured as a
  fallback.
- **CLI** (`proxy-aiops`) — `init` platform-picking wizard (TLS-verify default
  ON, seeds a starter rules.yaml with the dual-control high-risk tier),
  `overview`, `routes list/show/find`, `services list/show/upstreams`,
  `analyze health/errors/conflicts`, `certs --sweep`,
  `config snapshot/search/get/set/delete` and `server state/weight`
  (dry-run + double-confirm, executed through the governed twins so CLI writes
  are audited + undo-recorded), `secret` management, and a `doctor`
  connectivity check (health/info probe per platform).

### Known limitations

- Preview / mock-only: Traefik, Caddy and HAProxy responses are mocked and
  need live verification; the modelled REST paths especially (the haproxy
  runtime-server weight write in particular).
- haproxy host/path routing lives in haproxy.cfg ACLs and is not statically
  analysed; `route_conflict_analysis` covers dead-backend detection there.
- **Missing a capability? Open an issue or PR** — contributions welcome.
