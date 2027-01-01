# Team Runtime Integration Baseline

**Assessment date:** 2026-12-31 UTC  
**Scope:** Existing public ZERG/HuffmanMainNode repositories reviewed for the open development-team operating system.  
**Status:** Integration assessment; not a production readiness or conformance certification.

## Executive finding

The strongest starting point is the existing ZERG stack. Do not build another scheduler.

ZERG-HIVE-CORE already provides a local SQLite scheduler, role/adapter matching, required-capability matching for Task Contract 0.2.0, concurrency limits, queue aging, lease lifecycle, worker cooldown/maintenance/quarantine states, a worker roster with available-slot and heartbeat-health fields, cancellation/recovery, and signed verification-receipt acceptance. Its current verified implementation head `7a86a715dc4b45911078352ad3cf31b4485d61da` passed all six Linux and Windows Python 3.11–3.13 jobs in [run #53088203429](https://github.com/HuffmanMainNode/ZERG-HIVE-CORE/actions/runs/53088203429).

This is meaningful scheduler groundwork, but it is not yet a complete enterprise development organization. Worker capabilities are operator-provided metadata, not verified competence. Cooldown is operator-configured (manual or timed) and auto-clears on a subsequent claim after expiry; it is not adaptive workload/health scoring. The doctor command reports conditions but does not remediate. Hive is local SQLite, not a multi-host coordinator. The local event table is not tamper-evident. Hive does not launch workers or enforce OS sandboxing.

## Existing component map

| Component | Verified repository role | Integration decision | Material gap |
|---|---|---|---|
| ZERG-TASK-CONTRACTS | Versioned task/handoff/verification schemas, validation, duplicate-key rejection, conflict analysis | Canonical work contract and receipt interface | Identity/role authorization and runtime policy enforcement remain external |
| ZERG-HIVE-CORE | Local SQLite task scheduler, worker registry, leases, concurrency, capability matching, cooldown, queue aging, signed receipt acceptance | Canonical local scheduler; extend rather than replace | No autonomous worker runtime, adaptive scheduling, multi-host coordination, or tamper-evident event ledger |
| ZERG-RESOURCE-GOVERNOR | Local subprocess supervisor; wall-clock process-tree termination; POSIX CPU/address-space limits; bounded captured output | Host-side execution supervision | Windows hard CPU/memory Job Objects, filesystem isolation, network egress, and provider cost/token enforcement are not implemented |
| ZERG-OBSERVATORY | Local event/evidence ledger and schemas | Evidence projection and audit interface | Integration with Hive and tamper-evident remote replication need implementation/verification |
| ZERG-WORKER-KIT | Skill manifest plus capability-evidence schema; Linux/Windows schema CI | Capability declarations and evidence lifecycle contract | No evidence store, cryptographic reviewer identity, or worker runtime; schema validation is not evidence verification |
| ZERG-AGENT-CONTINUITY-CENTER | Lifecycle/continuity documentation and schemas | Handoff and checkpoint specification | No executable continuity service |
| ZERG-FEEDBACK-ENGINE | Feedback/review workflow foundations | Human correction and quality feedback | Must prove integration and prevent feedback from silently changing policy |
| ZERG-SAFE-WORKSPACES | Filtered Git workspace views and Docker execution with digest-pinned non-root image, network none, read-only root/view, scoped write mounts, dropped capabilities, no-new-privileges, PID/memory/CPU limits, zerg-gov wall-clock supervision, and verified container cleanup after supervisor exit | Candidate execution boundary; contract-scoped patch export | Exact-head Linux/Windows Python 3.11–3.13 unit matrix passed #53089984163; includes orphan cleanup after missing supervisor report. Docker is mocked in CI, no live daemon or adversarial escape test; no native Windows AppContainer or Linux Landlock backend |
| OPEN-INTELLIGENCE-EXCHANGE | Identity/envelope/discovery/receipt research; new bounded community normalizer, Discord Ed25519, Telegram secret-token, X HMAC/CRC verification primitives, and SQLite review inbox | Future inter-node interoperability and community intake | New community layer exact-head CI #53090109805 is pending; no live webhook server, SDK adapter, authenticated moderator identity, or outbound publisher. Do not treat discovery or signed messages as authorization |
| Open-Swarm | Runtime/adapter experiments | Reconcile with Hive | Avoid a second competing scheduler |
| Huffman Reverse Intelligence | Specialist analysis workload | First specialist engineering team use case | Analysis engines and adapters have separate implementation/release gates |

## Existing Hive team features: exact boundaries

**Implemented and documented in Hive:**
- worker role and adapter matching;
- required capability matching against Task Contract 0.2.0;
- per-worker concurrency and global active-worker ceiling;
- queue aging to reduce starvation;
- explicit HUMAN, AGENT, and SERVICE principal type labels, immutable per worker ID;
- re-registration that preserves existing lifecycle state, including COOLDOWN and QUARANTINED;
- explicit AVAILABLE, BUSY, COOLDOWN, MAINTENANCE, QUARANTINED, OFFLINE, DRAINING, and RETIRED states;
- indefinite manual cooldown or operator-timed cooldown (1–86,400 seconds), auto-cleared on the next claim after expiry with an audit event;
- operator reason recorded for worker state changes;
- roster output including declared capabilities, active leases, available slots, and heartbeat age/health;
- lease expiry, explicit recovery, cancellation acknowledgement, and task event history.

**Not implemented or not established by those features:**
- cryptographically authenticated human/agent/service principal identity;
- verified skill/competence scoring;
- automatic worker diagnosis, cooldown, recovery, or quarantine decisions;
- dynamic fair scheduling across heterogeneous providers and costs;
- provider token/cost telemetry and budget enforcement;
- actual worker adapters that run work through a secure sandbox;
- tamper-evident event integration with Observatory;
- independent reviewer identity enforcement across all workflows;
- social-platform command adapters;
- multi-host or federated scheduling.

## Secure execution boundary evidence

ZERG-SAFE-WORKSPACES now pins ZERG-TASK-CONTRACTS at `ee3f5204281a9f0568b692e910c7f561d878d01f` and ZERG-RESOURCE-GOVERNOR at `892b8702d5d686dc08863db580362ba79aae3557`. Its CI was expanded to Linux/Windows Python 3.11–3.13 and passed all six jobs on exact head `91101f81b0a42c2e1cfed15f0143f4a9b7f0df02` in [run #53089369674](https://github.com/HuffmanMainNode/ZERG-SAFE-WORKSPACES/actions/runs/53089369674). The test suite validates filtered views, scope audits, patch handling, recovery, and mocked Docker flags. It does not launch a live Docker daemon or test host/container escape. The manager also rejects Git index symlink entries overlapping declared scopes, addressing Windows symlink materialization behavior.

## New capability-evidence foundation

ZERG-WORKER-KIT now publishes `schemas/capability-evidence.schema.json` and `docs/CAPABILITY-EVIDENCE.md`. The schema separates DECLARED capability from CLAIMED, OBSERVED, VERIFIED, DISPUTED, EXPIRED, and REVOKED evidence. VERIFIED evidence requires reviewer identity, review timestamp, exact artifact SHA-256, and a review-record reference. A synthetic CLAIMED fixture is validated by seven tests across Linux and Windows Python 3.11–3.13 in [run #53088694634](https://github.com/HuffmanMainNode/ZERG-WORKER-KIT/actions/runs/53088694634). The schema does not authenticate the issuer/reviewer or store evidence, and Hive does not yet consume it for scheduling.

## Immediate engineering sequence

1. **Identity model:** define distinct HUMAN, AGENT, SERVICE, and EXTERNAL_PLATFORM principals; bind worker records to stable IDs, key fingerprints, issuer, trust state, and revocation state. Do not infer identity from a display name or social handle.
2. **Capability evidence:** integrate the new Worker Kit schema into a durable evidence store. Preserve declared capabilities separately from verified evidence. Store evidence references, reviewer, timestamp, scope, expiry, and revocation; never turn self-declared skills into authorization.
3. **Fair scheduling:** formalize explainable allocation factors, capacity accounting, queue aging, task continuity, provider budgets, and anti-starvation tests. Do not optimize only for throughput.
4. **Lifecycle policy:** add policy-controlled cooldown windows, maintenance scheduling, heartbeat thresholds, quarantine triggers, and explicit human override. Existing operator states remain the baseline until automated policies have tests.
5. **Independent review:** define reviewer eligibility, author/reviewer separation, conflict-of-interest rules, and evidence binding to exact commits and artifacts.
6. **Execution adapters:** connect Hive to Safe Workspaces and Resource Governor; expose per-platform enforcement as capabilities and fail closed when a required control is unavailable.
7. **Observability:** publish task/worker lifecycle events to Observatory with correlation IDs, actor identity, schema version, and integrity protection.
8. **Communication gateways:** add Discord and Telegram intake/notifications and an approval-gated X publisher only after identity, authorization, audit, privacy, rate-limit, and replay protections exist.
9. **Multi-node:** integrate OIX only after authenticated transport, key lifecycle, revocation, replay defence, trust policy, and two-host failure tests pass.

## Required acceptance tests

- Distinct human, agent, service, and external-platform identities cannot impersonate one another.
- Revoked, expired, unknown, or quarantined identities cannot receive new work.
- Worker capabilities are matched to task requirements, while unverified declarations remain explicitly unverified.
- Scheduling respects per-worker and global capacity; starvation and overload tests are deterministic.
- Cooldown and maintenance workers receive no new leases; policy transitions and operator overrides are auditable.
- Worker crash, stale heartbeat, expired lease, cancellation, handoff, and recovery do not duplicate active writes.
- Author cannot self-approve protected work; reviewer identity and exact artifact digest are bound to the review record.
- Every task completion links contract, source commit, patch digest, test evidence, reviewer, and acceptance decision.
- Social messages cannot invoke shell, modify repositories, use secrets, deploy, or release without separately authenticated approval.
- Platform-specific sandbox tests prove only the controls claimed by the adapter.
- Two independent processes and then two independent hosts pass concurrency, replay, partition, duplicate-delivery, and recovery tests before distributed claims.

## Release and license gate

The public ODAF repository currently has no selected license. Do not label it OSI-licensed or invite redistribution until an explicit OSI-approved license and complete third-party notices are committed. The public ZERG Coding master README also currently states that no license is asserted. These are open-source publication blockers to resolve deliberately, not silently.

No release is proposed by this assessment. First implement and test the identity, worker registry, fair scheduler, execution adapter, and evidence integration against the existing component contracts.
