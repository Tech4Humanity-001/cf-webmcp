# Shared T4H Systems Contract: Signal, Speedo, Spiral, SYNAL, SYNTAX and the Trajectory Instrument

**Purpose:** keep shared terminology, system boundaries and operational expectations consistent across repositories. This is a cross-repository working contract, not a claim that every integration is already live. Preserve source documents and historical wording; record corrections and superseding decisions rather than silently rewriting history.

## Shared story

T4H systems must work as a connected environment, not as isolated products with overlapping names. A signal can originate anywhere and be sensed, interpreted, routed, displayed or acted upon across authorised surfaces. The common lifecycle is:

**Observe / collect → represent evidence → interpret → measure / experiment → evaluate → notify or escalate → authorise → act → independently verify → learn / correct.**

A detection is not authority to act. A successful command is not proof of a successful outcome. Important actions and outcomes require attributable receipts, timestamps, provenance, status, confidence and an explicit record of what remains unverified.

## Product and concept boundaries

- **SIGNAL** is connective tissue across the T4H environment: meaningful changes, observations, context and opportunities can travel between systems and surfaces. SIGNAL is not confined to one UI, Worker, runtime, product or database table. The separate SIGNAL product and public story site are not the same experience as SYNAL.
- **SYNAL** is a place and environment where people encounter and use capabilities across contexts and surfaces. It is one consumer and distribution environment, not the owner of every capability it exposes.
- **SYNTAX** is an independent search, retrieval, library, context and information-interaction capability. It can be surfaced through SYNAL, WASAME, browser extensions and other products. It is not a SYNAL-only feature and does not absorb or replace Memory.
- **WASAME** is an independent marketplace and ecosystem product. It provides catalogue, discovery, product presentation and distribution capabilities. Other products may embed or link to WASAME experiences without becoming dependent on the WASAME application for unrelated functions.
- **Memory** is a separate product and ecosystem capability. Syntax and other services may supply authorised data to Memory, but must not duplicate or absorb its functionality. Memory extensions remain separate products.
- **SOCme** is the secure people-side use, measurement, analysis and operational visibility layer. It must distinguish intended design from measured live status. SOCme does not own the T4H portfolio register.
- **Zkuh** is the machine-side operation validation and safety capability. Invoke it when an operation requires validation; it is not a universal gate for every build, runtime or routine action.
- **ConsentX** is a distinct consent product and collection layer. Consent controls should be available in the appropriate settings and workflows without turning consent into a mandatory front-facing interruption for every action.
- **CAFI** collects access, identity, authority and policy information and supports access decisions.
- **UCASMA** manages credentials and connections.
- **KeyForge** manages the operational lifecycle and interface for keys, tokens, secrets and variables.
- **Mimir** provides mobility and edge capabilities.
- **mcPIE** provides MCP rating and usage-table capabilities.
- **Speedo** is a named product/concept with existing implementations and historical descriptions. Those descriptions differ. Do not treat any one code implementation, widget or current working model as the final recovered original definition until source lineage has been reviewed. Preserve existing meaning and provenance; do not silently redefine it as the Trajectory Instrument.
- **Spiral** is a distinct named concept with historical material still to reconcile. Some current working notes associate it with deterioration/downward trajectories and an intervention loop; treat that as a working interpretation, not permission to erase earlier definitions. Do not collapse Spiral into Speedo or SIGNAL.
- **Trajectory Instrument** is a separate measurement, experimentation, trigger, intervention and outcome-verification capability. It must not redefine Speedo or Spiral. It should support named measures, baselines, targets, experiments, data collection, digital representations, displays, messages, alerts and alarms, authorised action, independent outcome checks, correction and learning.
- **Proof / Reality Ledger** records what actually happened and what was verified. A proposed action, green dashboard or successful dispatch alone is not proof of outcome.

## Shared capability and experience model

A capability may be exposed through multiple forms: a full product, page, embedded panel, browser extension, API, MCP server, Worker/service, agent or workflow. A new interface does not automatically create a new product, and embedding a capability does not transfer ownership of the underlying product.

The target pattern is **one maintained capability, multiple products, multiple interfaces and multiple distribution channels**, while preserving product identity and independent operation.

Keep these three forms of sharing distinct:

1. **Shared experience:** the same maintained page or interaction is consumed by more than one product.
2. **Shared data contract:** multiple consumers use a versioned data/API contract. This is not proof that they share the same page or implementation.
3. **Shared runtime:** multiple consumers call the same service through an explicit interface, with failure isolation, access boundaries and recovery.

Do not infer shared implementation from visual similarity. Trace source, runtime, data and consumers. Do not create a central dependency where a product can remain independently useful. A shared service outage must not disable unrelated product functions.

Every shared capability record must identify:
- Stable capability ID, name and purpose.
- Product boundary and source repository/revision.
- Maintained implementation and supported versions.
- Forms, interfaces and distribution channels.
- Consumers and dependencies.
- Data contracts and permission scopes.
- Runtime state, deployment evidence and telemetry.
- Failure modes, fallback and recovery.
- Lifecycle state and material commercial/access limits.

The operational owner is a verified service, product or repository responsibility where known. Do not assign the human principal as a routine owner, assignee, reviewer or notification recipient. Involve the principal only by exception under [T4H Portfolio Authority](https://github.com/tech4humanity-002/T4H-command-centre/blob/main/governance/T4H_PORTFOLIO_AUTHORITY.md).

## Verified shared surfaces and runtime status: 5 December 2026

### WASAME and SYNAL: shared Discover and Ecosystems experience

The production WASAME page at [wasame.tech4humanity.com.au/index-live](https://wasame.tech4humanity.com.au/index-live) is embedded in the Discover and Ecosystems navigation of [synal.pages.dev](https://synal.pages.dev/). The SYNAL frame is sandboxed and includes an accessible status message and a direct-open fallback. Both production deployments have been verified.

This is a **REAL shared-page integration**. WASAME remains independently accessible and independently operated. SYNAL consumes the page; it does not own the WASAME marketplace.

WASAME also exposes a separate `shared/discovery-ecosystems.json` content contract and inventory/service APIs. These are distinct from the embedded page. The inventory API currently reports 811 records and 53 priority candidates, with no qualified or published records. Live script discovery currently returns zero candidates and remains PARTIAL. Do not describe the discovery feed as fully operational.

### Syntax

The former `syntax-223.pages.dev` standalone host no longer resolves. The embedded [SYNAL Syntax route](https://synal.pages.dev/syntax/) remains live. The private source repository `tech4humanity-002/syntax` is still present and must be preserved.

The Syntax repository contains a historical capability and trust plan referenced by other repositories. Move the shared architectural material out of the Syntax repository before archiving it. Preserve Syntax-specific source, history and assets. The current SYNAL source synchronisation still relies on a local Mac build path and is PARTIAL; remove that dependency before claiming repeatable estate-wide distribution.

The GitHub app installation currently covers `Tech4Humanity-001` and `tech4humanity-002`, not `tech4humanity-003`. Transfer and archive work that requires writing to `tech4humanity-003` is BLOCKED until that organisation is connected. Do not archive the source repository in place before transfer.

### Other implementations that must not be mistaken for live sharing

- `tech4humanity-002/synal-nexus` contains Discover and Ecosystems routes with demo data, but has no current Cloudflare Pages deployment. It is an architectural prototype, not a live consumer.
- The separate SIGNAL public story site is live, but the inspected site does not expose the same Discover and Ecosystems left-navigation experience. Do not conflate SIGNAL with SYNAL.
- Q4&More has its own Worker runtime and a separate `q4more.pages.dev` landing site. The Pages landing deployment has no GitHub source connection and is marked as an ad-hoc upload from a dirty working tree. The old Syntax-hosted Q4&More page no longer resolves. Do not treat the landing page as the Worker source or claim its former WebMCP provider is live without a new runtime check.

The existing draft at `runtime/inbox/t4h-multi-form-capability-architecture.md` is useful design input, but its DRAFT status is not evidence that the architecture has been implemented.

## Measurement and experiment minimum

Every measure or experiment should identify: stable ID and name; purpose; owner; subject/population; operational definition and units; collection method/source; baseline and comparison; target or expected range; observation window and freshness; confidence/quality; experiment design and controls where applicable; trigger and severity rules; notification destinations; authority/permission requirements; stop/rollback conditions; result; independent verification method; provenance; and receipt/audit trail. Record missing data and uncertainty rather than filling gaps with invented values.

## Notifications and SOC operations

Messages, notifications, alerts and alarms are distinct levels of urgency and required response. Define severity, routing, acknowledgement/escalation, deduplication/cooldown, stale-data handling and recovery ownership. Verify the actual path end-to-end: source → collection → storage/representation → evaluation → display → notification → authorised response → verification. Record the hardware and software used, where each runs, its live/last-seen state, dependencies and evidence. Do not label an integration REAL until it has been exercised and evidenced.

## Cross-repository change rule

This contract is the shared narrative to reference from each participating repository. Changes to shared definitions should be made once in the designated shared source, then propagated by a repeatable, auditable workflow to participating repositories, with per-repository commit receipts and a failure report. Do not bulk-overwrite product-specific pages or source history. The intended global update mechanism is a controlled Cloudflare Worker or locally invoked shell process with an explicit repository allowlist, versioned contract, change diff, per-repository validation, commit/PR receipts and a run ledger. Do not depend on GitHub Actions or hosted runners. A propagation process is not claimed to be live until its deployment and end-to-end execution have been verified.

## Shared Spiral / Speedo vocabulary

The terminology register is maintained in FATS at [`docs/semantics/spiral-speedo-vocabulary-register.md`](https://github.com/tech4humanity-002/FATS-Feelings-Ambience-Telemetry-Semantics/blob/main/docs/semantics/spiral-speedo-vocabulary-register.md). Use that register for recovered terms, definitions, provenance and open questions. It explicitly includes **Space** and distinguishes working interpretations from verified source definitions. Preserve source history; do not treat the register as proof that unresolved historical definitions have been reconciled.

## Ambient micro-nudges, warning signs and Spiral-to-Speedo support

The micro-nudge / warning-sign / spiral-pattern capability belongs to the **Ambient Computing product layer and Trajectory Instrument**, not to SIGNAL and not to a system for measuring people. Its intended surfaces include desktop, browser, mobile, optional wearables/audio, shared living-room displays, and vehicle/EV interfaces only where device APIs, permissions, privacy and safety rules are verified. The 753-message catalogue and candidate registers remain in SYNAL for discovery and cross-reference only; they are not executable or sufficiently detailed to establish measurable detection, hardware support, or runtime operation. The current specification, including hardware matrix, event contracts, cadence/suppression, measurement, outcomes, safety, validation and implementation sequence, is here: https://github.com/tech4humanity-002/own-your-ai/blob/main/docs/ambient-computing/AMBIENT_MICRO_NUDGES_TRAJECTORY_INSTRUMENT.md.

Status remains PARTIAL: the specification and catalogue exist; detector runtime, device adapters, telemetry, outcome measurement and hardware acceptance receipts are not yet verified. Do not describe these patterns as live, validated, or measuring people.

## Event routing and shared queue policy

**Current authority:** SOCme owns the estate-wide event taxonomy, event/asset relationship contract, route health and incident governance. The current register is [SOCme Event Routing and Queue Register](https://github.com/tech4humanity-002/SOCme/blob/main/docs/operations/EVENT-ROUTING-AND-QUEUE-REGISTER.md), with the machine-readable [event routing register](https://github.com/tech4humanity-002/SOCme/blob/main/data/event-routing-register.json) and [event envelope schema](https://github.com/tech4humanity-002/SOCme/blob/main/schemas/event-envelope.v1.schema.json).

Route by **event type or task type**, not by site. A product, repository, service or deployment declares its identity and supported event types; routing resolves the type to an existing queue and consumer. Do not create one Worker, queue or audit loop per site. Do not create a new Worker to fill an unverified route gap.

The 5 November 2026 Cloudflare snapshot contains 29 queues: 8 operational queues with producer and consumer, 2 producer-only, 5 consumer-only, 6 empty operational queues and 8 dead-letter queues without consumers. This is configuration evidence, not end-to-end delivery proof. The existing shared work pool currently supports `http_probe` only; it is not a universal executor. No estate-wide universal event router is verified as deployed.

Every event must carry the versioned envelope, stable event ID/type, occurrence time, source, correlation ID and idempotency key. Include product/repository/asset/environment, accountable and technical owner, evidence, severity and requested action where known. Unknown is explicit; never infer ownership from a repository or Worker name.

Each route must expose producer, queue, consumer, owner, evidence/receipt, health/freshness and recovery. Missing producer/consumer, stale source, unconsumed DLQ or unverified recovery stays BLOCKED/PARTIAL/DEGRADED. Queue acceptance is not completion; consumer acknowledgement is not independent outcome verification; a DLQ is not a recovery process.

**Boundary:** this shared contract points to the current routing register. It does not itself implement event dispatch, create queues, alter Workers or certify a live route. All runtime changes require their own evidence and receipt.

## Current status

**Contract status: working baseline / pending source-lineage reconciliation.**  
**Global propagation automation: not yet proven.**  
**Runtime integrations and SOC paths: require per-system verification.**

When reporting progress, separate REAL, PARTIAL, BLOCKED, DEGRADED, QUARANTINED, ASPIRATIONAL and INVALIDATED states. Attach evidence and receipts. No receipt, no REAL.
