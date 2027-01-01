# Protocol Requirements

This document defines requirements, not a claim that the wire protocol is implemented.

## Envelope

Every message must include protocol version, message identifier, sender node identifier, creation time and expiry, message type, payload length and schema identifier, replay/idempotency identifier where applicable, and cryptographic authentication material.

Receivers must enforce maximum frame sizes, strict schema validation, expiry windows, replay detection, and version policy before processing payloads.

## Enrollment

Peer enrollment must be explicit. A peer is not trusted merely because it is discoverable on a LAN or can reach a port. Enrollment records peer identity, trust domain, permitted message classes, and operator approval.

## Task lifecycle

PROPOSED -> AUTHORIZED -> ACCEPTED -> RUNNING -> SUCCEEDED | FAILED | CANCELLED | EXPIRED

Transitions must be journaled. A worker may reject tasks outside local policy. Retry behavior must be bounded and idempotency-aware. Remote messages must never become shell commands by implicit conversion.

## Compatibility

Protocol changes require versioned schemas, compatibility tests, downgrade policy, and documented migration. Unknown critical fields or unsupported message versions must fail closed.
