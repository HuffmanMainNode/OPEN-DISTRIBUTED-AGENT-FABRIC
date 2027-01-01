# Development Teams and Ownership

These are engineering workstreams and contribution charters, not claims that staffed teams or automated agents already exist.

| Workstream | Responsibility | Required deliverables |
|---|---|---|
| Architecture and protocol | System boundaries, schemas, compatibility | ADRs, protocol specs, review records |
| Linux runtime | Daemon, CLI, service lifecycle, packaging | Reproducible binaries, systemd example, tests |
| Distributed systems | Peer management, scheduling, recovery | Real multi-process integration and fault tests |
| Security engineering | Threat model, authorization, hardening | Abuse cases, security tests, remediation records |
| Cryptography/PQC | Algorithm integration and migration | Standards mapping, test vectors, benchmarks |
| Worker isolation | Plugin contract, sandbox, quotas | Capability model, isolation tests |
| QA and reliability | Test strategy, fuzzing, fault injection | Coverage, reproducible test reports |
| Release and supply chain | Builds, SBOM, provenance, signatures | Signed artifacts and checksums |
| Documentation/community | Onboarding, examples, governance | Tested Linux guides and contributor review |

## Review policy
Security-sensitive changes require at least one independent review before merge. Cryptographic changes require specialist review. No contributor may self-certify a release gate solely from documentation. Test evidence must identify commit, environment, command, result, and limitations.


## Expanded operating model

The workstreams above are engineering charters, not staffed teams or currently running agents. The proposed full human-and-agent organization is specified in [Open Development Team Operating System](OPEN-DEVELOPMENT-TEAM-OPERATING-SYSTEM.md).

That operating model adds:
- product intake and task-contract triage;
- architecture, core engineering, platform/DevOps, security, cryptography, QA, independent review, documentation, community, release, and reliability/agent-care cells;
- explicit human, agent, and service identities with non-impersonation rules;
- explainable capability-aware assignment, concurrency limits, queue fairness, cooldown, handoff, and quarantine;
- durable internal communication and approval-gated Discord, Telegram, and X adapters;
- evidence-linked task completion, release provenance, and independent review.

These capabilities remain planned until implemented and tested. The first implementation should extend the existing ZERG task-contract and Hive scheduler foundations, use the Resource Governor only within its documented enforcement limits, and integrate OIX only across independently verified trust boundaries. Do not create a second competing scheduler or claim a functioning enterprise dev team from these documents alone.
