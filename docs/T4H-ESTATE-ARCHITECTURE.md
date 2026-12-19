# T4H WebMCP estate architecture

**Target operating model: one shared estate capability, event-driven only.**
**Status: architecture direction committed; runtime conversion is not yet implemented or verified.**

## Non-negotiable deployment model
- Operate WebMCP as one shared T4H estate capability on the existing Cloudflare estate.
- Do not deploy one Worker per customer, website, hostname, or domain.
- Do not create a Worker, queue, registry, database, or control plane per site.
- Existing sites retain their current hosting, source repositories, routes, identity, design and user journeys. Integrate in place.
- Resolve each request to a registered site/provider using the canonical origin/host and an estate-owned site mapping.
- Keep site-specific tool declarations and permissions logically scoped by site, but centrally governed by the estate. A site's registration must never grant access to another site's tools or data.
- Reuse the existing T4H WebMCP estate Worker, event router, control plane, registry and evidence facilities where their deployed bindings and source are verified. Do not create duplicate runtimes.

## Event-driven only
The system is activated by actual events. It must not depend on scheduled polling, cron, periodic scans, timers or per-site heartbeat loops.

Accepted event classes:
1. Site lifecycle: registered, updated, suspended, retired, origin changed.
2. Provider lifecycle: registered, version published, disabled, health failure/recovery.
3. Policy: capability/profile approved, permission changed, origin-trial status changed, exception granted/revoked.
4. Delivery: deployment completed, preview promoted, production completed, rollback completed.
5. Runtime interaction: browser discovery, tool invocation, authorization decision, execution outcome, timeout or failure.
6. Evidence: test receipt created, verification failed, deployment evidence reconciled.

Events must be authenticated, schema-validated, assigned stable event/delivery IDs, idempotently processed, and recorded with outcome receipts. Duplicate delivery must not duplicate registration, execution, or side effects.

No scheduled handler, cron trigger, recurring poll, or timer-based reconciliation is permitted. Recovery is triggered by a failure/dead-letter/retry event or an explicit operator action, not by a periodic sweep.

## Request/response boundary
Event-driven only governs orchestration, registration, reconciliation, lifecycle and recovery. Browser-native WebMCP discovery and tool invocation remain request/response interactions because the browser API requires an immediate result. Those interactions are treated as runtime events and pass through the same site-scoped policy and evidence boundary.

Do not replace native browser WebMCP with a generic MCP endpoint, polling agent, background crawler, or injected per-domain Worker fleet.

## Estate topology
```text
Existing websites (Pages / existing Workers / approved external hosts)
       | browser-native WebMCP on each site's own origin
       v
Shared T4H WebMCP estate Worker
       |-- site/origin resolver
       |-- central capability registry and policy check
       |-- site-scoped provider dispatch
       |-- bounded execution and result validation
       |-- idempotency / event receipt
       v
Existing T4H control plane + event router + registry/evidence services
       | lifecycle and deployment events
       | failure/recovery events
       v
Shared estate ledger / evidence receipts
```

The diagram is a target contract, not proof that every box is already implemented or bound in production. Verify the deployed Worker source and bindings before wiring or changing runtime components.

## Site onboarding and future-site rule
- Existing sites are onboarded in place. Do not rebuild, redesign, migrate or consolidate them.
- Each site has a central estate record: canonical origin, owner, source repository, hosting surface, provider type, capability profile, tool contract, policy boundary, current deployment and evidence state.
- A site may use a native provider, an existing direct Worker provider, or the shared estate provider. Do not add duplicate generic tools where a native provider already exists.
- New websites must emit a site-registration/deployment event and pass the mandatory WebMCP acceptance gate before release acceptance.
- No safe public capability means a recorded owner-approved exception, not a meaningless tool.
- Rollout state is tracked independently for source, preview, production, browser discovery/invocation, permission tests and origin-trial availability.

## Runtime requirements before implementation is called complete
- One shared estate Worker; no per-domain Worker deployment model.
- Event-triggered site/provider/policy/deployment lifecycle; no cron or polling.
- Central registry and policy enforcement with strict site/tenant isolation.
- Stable event IDs, idempotent consumers, bounded retries, dead-letter handling and explicit recovery receipts.
- Native browser discovery and real tool invocation on each site's own origin.
- Read-only by default; consequential actions require exact permission and user confirmation at execution time.
- Existing sites' normal user journeys remain unchanged.
- Preview and production are verified separately.
- Source commit, Worker version/deployment ID, site origin, tool IDs, event/receipt IDs and test outcomes are retained as evidence.

## Migration rule for this repository
The existing upstream-derived implementation is a per-customer-domain proxy product. It is not the target T4H estate runtime. Treat it as a source of reusable publisher-side patterns only.

Before any runtime conversion:
1. Identify and verify the deployed t4h-webmcp-estate source repository, commit, Worker version and bindings.
2. Map this repository's routes, config generator, per-site TOML, secrets, R2 use, cache and origin proxy behavior against the deployed estate implementation.
3. Reuse only components that fit the shared estate and event-driven boundaries.
4. Build and test in an isolated branch/sandbox against existing estate contracts.
5. Prove event delivery, idempotency, site isolation, native browser discovery/invocation and failure recovery.
6. Do not deploy, bind production routes, add a Worker, or migrate any website until the evidence passes and the owner authorizes the production change.

## Explicitly prohibited
- One Worker per customer/domain/site.
- Per-site copies of this repository or per-site TOML deployments as independent runtimes.
- Cron, scheduled polling, periodic scans or timer-based reconciliation.
- A parallel registry, event router, control plane or evidence store.
- Rebuilding or migrating existing websites to fit this project.
- Treating a green unit test, static manifest, API response, preview, or source commit as production proof.