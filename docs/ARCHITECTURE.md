# Architecture

## Operating model

Each node is an independently installed process under a local operator account. A node has a persistent identity, local policy configuration, resource limits, and an explicitly managed peer set. Bootstrap services are optional discovery aids, not authorities over node execution.

## Components

- Identity: node key material, identity metadata, rotation, revocation.
- Transport: authenticated encrypted connections, protocol version negotiation, bounded message framing.
- Peer manager: enrollment, peer health, expiry, reconnect, trust-domain boundaries.
- Task plane: signed task envelopes, policy evaluation, scheduling, cancellation, idempotency.
- Worker host: registered handlers with declared capabilities; sandbox backend required for untrusted workloads.
- State journal: durable transitions and recovery-safe task lifecycle.
- Observability: structured logs, metrics, health status, audit events.
- Extension API: versioned interfaces for handlers, transports, discovery, and storage.

## Trust boundaries

1. Local operator to local daemon.
2. Node daemon to remote peer.
3. Scheduler to worker handler.
4. Worker to host operating system.
5. One trust domain to another.
6. Build pipeline to release artifact.

Every boundary requires authentication, authorization, input validation, quotas, and auditability appropriate to its risk.

## Failure model

Assume peers can be offline, misconfigured, compromised, delayed, partitioned, or malicious. Treat network messages as untrusted. Do not assume clocks are synchronized. Design task execution as at-least-once unless an operation explicitly proves stronger semantics; require idempotency keys for retryable effects.

## Decentralization

No global coordinator is required for an already enrolled set of peers to communicate. Discovery and federation may use optional bootstrap endpoints. Trust enrollment and policy remain under node-operator control. Consensus is not implied by peer discovery or replicated metadata.
