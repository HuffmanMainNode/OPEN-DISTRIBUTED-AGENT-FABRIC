# Roadmap

## Stage 0 — Repository and engineering controls
- [x] Public repository initialized.
- [x] Architecture, threat model, protocol requirements, PQC strategy, team charters, and release gates documented.
- [ ] Select and add an explicit open-source license.
- [ ] Add signed contribution and security-reporting process.

## Stage 1 — Single-node Linux runtime
- [ ] Go module and reproducible build.
- [ ] Persistent Ed25519 node identity with restrictive file permissions.
- [ ] Local node daemon, health endpoint, structured logs, and graceful shutdown.
- [ ] Local policy engine and resource limits.
- [ ] CLI for identity, status, config validation, and daemon lifecycle.
- [ ] Unit tests, race detector, static analysis, dependency review.

## Stage 2 — Real two-node networking
- [ ] Authenticated peer handshake and explicit trust enrollment.
- [ ] Peer directory with expiry and reconnect behavior.
- [ ] Signed, versioned protocol envelopes.
- [ ] Real task dispatch to a remote node using an allowlisted handler.
- [ ] Idempotency, timeout, cancellation, and bounded retries.
- [ ] Integration test launching two independent node processes.
- [ ] Network partition and restart/recovery tests.

## Stage 3 — Distributed worker execution
- [ ] Capability-scoped worker plugins.
- [ ] Sandboxed execution backend; no arbitrary shell by default.
- [ ] CPU, memory, disk, time, and concurrency quotas.
- [ ] Durable task journal and recovery semantics.
- [ ] Operator approval for sensitive task classes.

## Stage 4 — Security hardening
- [ ] Formal protocol review and abuse-case testing.
- [ ] Fuzz parsers and protocol state machines.
- [ ] Supply-chain provenance, SBOM, signed artifacts.
- [ ] Key rotation, revocation, replay protection, audit integrity.
- [ ] Hybrid post-quantum key establishment and signatures using standardized, reviewed implementations.
- [ ] Interoperability and downgrade-resistance tests.

## Stage 5 — Federation and extensibility
- [ ] Pluggable transports and discovery backends.
- [ ] Federated trust domains and explicit cross-domain policy.
- [ ] Extension SDK and compatibility contract.
- [ ] Multi-node scale and fault-injection testing.

## Release gates

No release may claim a stage is complete unless its code, documentation, automated tests, and reproducible evidence exist. The first public alpha requires a real two-node Linux integration test. No simulations may satisfy that gate.
