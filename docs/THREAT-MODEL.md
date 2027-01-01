# Threat Model

## Assets
Node identity keys, operator policy, task payloads, local data, execution resources, audit journal, release signing keys, and peer trust records.

## Adversaries
Malicious enrolled peer, compromised peer, network attacker, malicious task submitter, dependency compromise, insider with local access, and accidental operator misconfiguration.

## Principal threats and controls

| Threat | Required controls |
|---|---|
| Peer impersonation | Mutual authentication, key pinning/enrollment, rotation and revocation |
| Replay | Nonces, message IDs, expiry, durable replay cache |
| Malformed messages | Strict schemas, bounded framing, fuzzing |
| Unauthorized task execution | Local allowlist, capability grants, operator policy |
| Resource exhaustion | CPU/memory/disk/time quotas, concurrency caps, backpressure |
| Worker escape | Separate OS identity, sandboxing, syscall/filesystem/network restrictions |
| Supply-chain compromise | Locked dependencies, provenance, SBOM, signed releases |
| Downgrade | Minimum protocol/security versions, explicit negotiation policy |
| Audit tampering | Append-oriented journal, integrity checks, restricted write access |

## Explicit non-goals

The system does not promise protection against a fully compromised host kernel, malicious hardware/firmware, or an operator who intentionally disables local safeguards. Cryptographic authentication does not make a peer trustworthy or its task safe.

## Security testing

Required before alpha: negative authorization tests, replay tests, malformed-input fuzzing, resource-limit tests, peer-disconnection tests, and real multi-process integration tests.
