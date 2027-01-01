# Open Development Team Operating System

**Status:** Architecture proposal and implementation contract. This document does not claim that a complete enterprise development-team runtime exists today.

## Mission

Build a fully open, self-hostable operating system that lets human developers and independently operated agents collaborate as a disciplined software engineering organization. It must provide the coordination, specialist roles, delivery controls, communication, observability, and maintenance practices expected from a mature DevOps department without requiring a proprietary agent marketplace, paid orchestration account, or opaque hosted runtime.

The system is designed to make professional engineering tools and repeatable processes accessible to independent developers and small communities. It is not a mechanism for disguising automated agents as human developers, fabricating credentials, or manufacturing contribution activity.

## Non-negotiable principles

1. **Open implementation:** source, schemas, protocols, build instructions, test fixtures, and operator documentation are public under a clearly stated OSI-approved license. Third-party components retain their own licenses and notices.
2. **Human and agent parity:** both are explicit principals with distinct identity types, permissions, provenance, and accountability. Agents never impersonate people.
3. **Evidence before status:** a task is complete only when its acceptance criteria and required evidence are satisfied.
4. **Least privilege:** workers receive task-scoped capabilities, short-lived credentials, bounded resources, and only the data they need.
5. **No silent failure:** retries, timeouts, blocked tasks, reviewer objections, unavailable tools, and handoffs remain visible.
6. **Fair workload:** assignment accounts for capability fit, current load, concurrency, recent utilization, fatigue/cooldown, task priority, and continuity. The scheduler must not reward agents merely for accepting more work.
7. **Independent review:** authors cannot self-approve security-sensitive or release-critical work. Reviewers must have the required capability and must not be the same principal as the author.
8. **Provider independence:** model and tool adapters are replaceable. The core scheduler must work with local, self-hosted, or externally operated adapters without requiring a specific provider.
9. **Observable operations:** every state transition has an actor, timestamp, reason, correlation ID, and durable event record.
10. **Safe community integration:** Telegram, Discord, and X are communication surfaces, not trusted execution authorities. Commands arriving from them are untrusted requests and must pass identity, policy, approval, and audit checks.

## Organization chart: specialist work cells

The organization is a set of interoperable work cells, not a flat swarm of interchangeable bots.

| Work cell | Primary responsibility | Required outputs |
|---|---|---|
| Architecture and technical leadership | Requirements, system boundaries, ADRs, interfaces, sequencing | Approved design records and dependency maps |
| Product and issue triage | Intake, clarification, impact, acceptance criteria, prioritization | Structured, scoped task contracts |
| Core engineering | Runtime, APIs, CLI, data model, integration | Tested implementation and migration notes |
| DevOps and platform | Linux-first developer environment, packaging, deployment, CI | Reproducible builds and operational runbooks |
| Security engineering | Threat modeling, secure defaults, abuse cases, remediation | Security findings, tests, and review decisions |
| Cryptography and identity | Key lifecycle, signatures, trust, protocol security | Reviewed designs, test vectors, key-rotation procedures |
| QA and verification | Unit, integration, property, fuzz, regression, fault-injection testing | Reproducible test evidence and defect reports |
| Code review and independent verification | Correctness, maintainability, security, acceptance checks | Signed or attributable review records |
| Documentation and developer experience | Onboarding, examples, tutorials, release notes | Tested documentation and working examples |
| Community and communications | Public updates, contributor support, community intake | Approved and traceable communications |
| Release and supply chain | Versioning, SBOM, provenance, signatures, checksums | Verified release candidates and rollback plans |
| Reliability and agent care | Worker health, capacity, cooldown, recovery, maintenance | Health reports, load plans, recovery events |

A work cell may contain human contributors, agents, or both. The roster must disclose which. Roles describe responsibilities and permissions, not fictional job titles or claims of human employment.

## Agent lifecycle and care

Agents are managed as bounded compute workers. “Rest areas” are operational cooldown states, not claims that software has human needs.

Lifecycle states:

- **AVAILABLE:** eligible for matching work.
- **ASSIGNED:** task reserved, not yet executing.
- **ACTIVE:** task is executing within its declared budget.
- **REVIEW:** output awaits independent verification.
- **COOLDOWN:** temporarily unavailable after a configurable work budget, repeated failures, or operator policy.
- **MAINTENANCE:** adapter, model, dependency, or environment update in progress.
- **QUARANTINED:** removed from scheduling after suspicious behavior, policy violations, integrity failures, or repeated crashes.
- **OFFLINE:** unavailable; leases must expire or be explicitly recovered.

The scheduler must support maximum concurrent tasks per worker and per adapter; token, wall-time, CPU, memory, output, and cost budgets where the backend can enforce them; bounded work intervals and cooldown thresholds; operator-configurable rest windows; health checks and adapter readiness; task handoff with durable context, artifacts, and remaining acceptance criteria; automatic lease expiry and safe reassignment; quarantine and reinstatement with an auditable reason; no starvation; and overload rejection or deferral.

A cooldown is not a substitute for actual resource limits. Report only the controls the selected execution backend can enforce.

## Task lifecycle

INTAKE -> TRIAGE -> READY -> ASSIGNED -> ACTIVE -> SUBMITTED -> REVIEW -> ACCEPTED

Alternative terminal or recovery states include BLOCKED, REJECTED, FAILED, CANCELLED, and QUARANTINED. Rework returns to READY with review findings attached. Every transition is policy-checked and recorded.

Every task contract must include unique task and parent/project identifiers; requester identity and authorization context; objective, scope, exclusions, and acceptance criteria; required skills/capabilities and permitted tools; dependencies and conflict/resource declarations; input references and data classification; time, compute, output, and provider budgets; network and filesystem permissions; review class and independent reviewer requirements; expected evidence, tests, and artifact digests; deadline or priority rationale; and cancellation, rollback, and handoff instructions.

Tasks must be decomposable into bounded subcontracts. Parent tasks cannot be marked complete while required children or review gates remain unresolved.

## Work allocation and utilization

Matching must be explainable and deterministic for the same scheduler state. A worker is eligible only if its declared capabilities, trust state, policy permissions, adapter availability, and resource budget satisfy the task.

The initial scoring model should consider capability match and verified past performance; current active workload relative to concurrency limit; recent utilization and cooldown eligibility; task continuity and context-switch cost; failure/retry history for the relevant task class; fairness and waiting time; adapter capacity and declared budget.

Do not use a single opaque “agent intelligence” score. Keep each factor inspectable and log why a worker was selected or rejected. Never infer skill from self-asserted labels alone; use evidence from reviewed work and tests, with uncertainty recorded.

## Communication architecture

The internal control plane is the authoritative communication channel. It uses versioned task contracts, signed events, durable inbox/outbox records, correlation IDs, acknowledgements, replay protection, and explicit authorization.

External adapters are optional:

- **Discord:** community intake, contributor support, project status, approved build notifications, and operator commands behind role checks and confirmation.
- **Telegram:** community intake, support, opt-in notifications, and approved operator workflows with the same trust and approval requirements.
- **X:** outbound public status and release announcements only after human approval; inbound mentions are untrusted leads, never instructions to execute code or access systems.

No community message may directly trigger arbitrary shell commands, code execution, credential use, repository writes, deployments, or releases. High-impact actions require authenticated operator approval and an auditable decision record.

Adapters must implement rate limits, replay defense, input size limits, secret redaction, privacy controls, and provider failure handling. The system must remain usable if every social platform is disconnected.

## Enterprise DevOps workflow

1. Intake an issue or request and verify its source.
2. Convert it into a versioned task contract with measurable acceptance criteria.
3. Triage security, privacy, legal, dependency, and operational risk.
4. Produce an architecture/design decision when scope warrants it.
5. Build a dependency graph and assign bounded work to qualified workers.
6. Run implementation in an execution backend that reports its actual enforcement capabilities.
7. Run automated tests and static/security checks.
8. Require independent review for protected paths and release-critical changes.
9. Assemble provenance linking source commit, toolchain, dependencies, test evidence, and artifact hashes.
10. Produce a release candidate with SBOM, checksums, signatures/attestations where configured, and rollback instructions.
11. Publish only after explicit release authorization.
12. Feed defects and operational lessons back into tests, policies, and documentation.

## Doctor, reliability, and recovery teams

The reliability cell acts as the system's diagnostics and repair function. It monitors worker heartbeats, queue age, lease churn, retries, adapter failures, resource exhaustion, reviewer backlog, and evidence gaps.

It may recommend or perform low-risk automated recovery within policy, such as restarting a crashed worker or expiring a stale lease. It must not silently modify source code, approve its own remediation, rotate production keys, change access policy, or publish releases. Those actions require designated authorization and independent review.

Every recovery action records the trigger, diagnosis, attempted action, result, and remaining uncertainty.

## Security and trust boundaries

Separate human identities, agent identities, service identities, and social-platform identities. Use signed, expiring credentials and explicit key rotation/revocation procedures. Treat all model output, repository content, issues, pull requests, attachments, and community messages as untrusted data. Prevent prompt injection from becoming tool authorization. Use isolated workspaces and disposable execution environments for untrusted code. Apply OS-level sandboxing, filesystem restrictions, network egress policy, and resource controls; do not claim these where the backend lacks them. Protect secrets with a dedicated secret manager or OS-backed facility; never place credentials in task prompts or logs. Maintain append-only event evidence and independently verifiable artifact digests. Use a separate policy decision point for high-impact actions. Conduct abuse testing, adversarial review, dependency auditing, and incident drills.

## Open-source delivery model

Publish source code and full commit history; protocol and JSON schemas; reference adapters and local deployment examples; Linux-first installation and operator commands plus Windows support; tests, fixtures, threat models, architecture decisions, and known limitations; dependency inventory, license notices, SBOMs, and release attestations; contributor governance, security reporting, and maintainer succession procedures.

No contributor should be required to buy a proprietary agent, purchase tokens to access core functionality, or pay a gatekeeper to obtain a developer tool. External model providers may charge for their own services; the platform must expose provider costs and support local or replaceable alternatives.

## Implementation plan and exit gates

### Phase 0 — Consolidate the existing foundations

Map ZERG Task Contracts, Hive Core, Resource Governor, Observatory, OIX, Open Swarm, HRI, and the continuity/worker-kit repositories. Identify duplicate schemas and overlapping authority. Freeze canonical interfaces before adding another competing runtime.

**Exit gate:** verified dependency map, API inventory, threat model, repository ownership matrix, and cross-repository integration tests.

### Phase 1 — Team roster and capability registry

Implement typed human/agent/service principals, capability declarations, trust state, health, concurrency, and adapter registration.

**Exit gate:** schema validation, identity tests, permission-denial tests, migration tests, and audit events.

### Phase 2 — Fair scheduler and workload manager

Implement capability-aware assignment, concurrency accounting, fairness, queue aging, leases, cooldown, and safe handoff.

**Exit gate:** deterministic scheduling tests, starvation tests, overload tests, crash recovery, concurrent workers, and fault injection.

### Phase 3 — Engineering workflow and review

Add task decomposition, branch/workspace allocation, patch submission, independent review, CI evidence binding, and release gates.

**Exit gate:** end-to-end task from issue intake to reviewed patch with reproducible test evidence. No fake agent identities or synthetic success records.

### Phase 4 — Secure execution and DevOps

Integrate enforceable Linux sandboxing first, then Windows isolation, reproducible builds, SBOM, signing, and provenance.

**Exit gate:** adversarial isolation tests and documented platform-specific enforcement. Unsupported controls must fail closed or be reported unavailable.

### Phase 5 — Communication adapters

Add Discord and Telegram inbound/outbound adapters and an approval-gated X publisher.

**Exit gate:** permission, replay, rate-limit, privacy, secret-redaction, and platform-outage tests. Social integrations cannot bypass the internal policy plane.

### Phase 6 — Multi-node operation

Use OIX for authenticated interoperation only after identity, transport, revocation, replay, and trust boundaries are independently tested.

**Exit gate:** real multi-process and multi-host tests, network fault injection, partition recovery, duplicate delivery, and independently verified receipts.

## What this is not yet

This document is an architecture and build contract. It is not proof of a deployed enterprise team, autonomous coding organization, production sandbox, production multi-node fabric, Telegram/Discord/X integrations, or Ghidra-class reverse-engineering capability. Those capabilities must be implemented and demonstrated with commit-pinned evidence.

## Relationship to existing projects

- **ZERG-TASK-CONTRACTS:** canonical task and verification schemas.
- **ZERG-HIVE-CORE:** local durable scheduler and leases; candidate base for team roster and fair workload scheduling.
- **ZERG-RESOURCE-GOVERNOR:** local subprocess supervision; not yet a complete cross-platform sandbox.
- **ZERG-OBSERVATORY:** durable event ledger and audit projection.
- **Open-Intelligence-Exchange:** identity, signed envelopes, discovery, receipts, and experimental peer exchange; not an automatic trust authority.
- **Open-Swarm:** adapter/runtime experiments; must be reconciled with Hive rather than creating a second scheduler.
- **Huffman-Defensive-Intelligence:** policy and evidence-routing integration.
- **Huffman Reverse Intelligence:** specialist engineering workload, with its own safety and evidence gates.

The first implementation should extend the strongest existing components and retire redundant prototypes. Do not create a parallel orchestration stack simply to obtain a new repository name.


## Community adapter implementation checkpoint

Open-Intelligence-Exchange now contains a bounded community intake normalizer for Discord, Telegram, and X message metadata, plus reusable Discord Ed25519, Telegram secret-token, and X HMAC/CRC verification primitives. Every normalized record is fixed to UNTRUSTED, PENDING_REVIEW, and execution_authorized=false. OIX also has a local SQLite community review inbox with idempotent platform/message IDs and pending/approved/rejected states; approval leaves execution_authorized=false. These primitives do not run an HTTP server, authenticate operator identities, connect to platforms, download attachments, execute commands, or publish messages. See the [OIX Community Channel Adapter Boundary](https://github.com/HuffmanMainNode/Open-Intelligence-Exchange/blob/main/docs/COMMUNITY-CHANNEL-ADAPTERS.md).

This is a safe normalization foundation only. Live Discord/Telegram/X adapters, webhook server integration, platform replay/deduplication handling, authenticated operator identity for moderation decisions, and outbound approval-gated publisher remain unimplemented. X API access is optional and may incur pay-per-use charges; manual publishing must remain available.
