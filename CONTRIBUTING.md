# Contributing

Contributions are welcome in architecture, Go/Linux engineering, distributed systems, cryptography review, testing, documentation, and operations.

## Local standards
- Keep changes small, reviewable, and backed by tests.
- Do not add arbitrary remote shell execution.
- Do not introduce cryptographic primitives or protocol formats without review.
- Document resource limits and trust assumptions.
- Add real integration tests for distributed behavior.
- Never use simulations to satisfy operational release gates.
- Do not commit credentials, private keys, personal data, or proprietary material.

## Research and testing
Use systems you own or are explicitly authorized to assess. Public protocol research must preserve source provenance and license obligations.

## Pull request checklist
- [ ] Scope and threat assumptions documented.
- [ ] Tests cover positive and negative behavior.
- [ ] No new unsafe remote execution path.
- [ ] Resource limits and failure behavior documented.
- [ ] Linux instructions updated and tested.
- [ ] Security and dependency implications reviewed.
