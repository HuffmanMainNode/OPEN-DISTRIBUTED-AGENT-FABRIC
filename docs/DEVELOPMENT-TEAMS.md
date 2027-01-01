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
