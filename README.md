# Open Distributed Agent Fabric

**Linux-first infrastructure for independently operated, decentralized agent nodes.**

ODAF is an engineering project to build a real, operator-controlled distributed runtime. Each node is installed and operated by its owner. Nodes communicate over explicitly configured network paths, exchange authenticated protocol messages, and execute only tasks permitted by local policy.

## Current implementation status

**Repository stage: initialized — runtime not yet implemented.**

This repository establishes architecture, threat model, protocol requirements, development organization, and release gates. The new [Open Development Team Operating System](docs/OPEN-DEVELOPMENT-TEAM-OPERATING-SYSTEM.md) and [Team Runtime Integration Baseline](docs/TEAM-RUNTIME-INTEGRATION-BASELINE.md) defines the intended human-and-agent engineering organization, fair workload allocation, agent lifecycle/cooldown, independent review, DevOps workflow, and approval-gated Discord, Telegram, and X adapters. It is an architecture contract, not an implemented team runtime. This repository does not yet contain an operational distributed swarm. No simulation, mock node, diagram, or planned feature is represented as a working deployment.

The first executable milestone must prove real multi-process operation across at least two Linux hosts or isolated Linux VMs before the project claims distributed execution.

## Design principles

- **Operator sovereignty:** each node owner controls installation, identity, resources, policy, updates, and shutdown.
- **No mandatory central coordinator:** bootstrap peers may assist discovery, but no single service is required for ongoing operation.
- **Real execution only:** integration tests launch actual node processes and exchange real network traffic.
- **Least privilege:** no arbitrary remote shell, implicit code execution, or privileged worker by default.
- **Evidence-led security:** threat models, protocol review, test evidence, and limitations accompany claims.
- **Post-quantum migration:** use standardized algorithms through maintained implementations; never invent cryptographic primitives.
- **Expandable by operators:** documented module interfaces, transport adapters, worker handlers, and deployment profiles.
- **Linux first:** primary build, test, deployment, and operations target is Linux.

## Planned architecture

1. Node identity and local policy.
2. Authenticated peer transport and peer directory.
3. Signed task envelopes, bounded scheduling, and durable task state.
4. Sandboxed worker interface with explicit capability grants.
5. Event journal, observability, and operator audit.
6. Hybrid classical/post-quantum key establishment and signature migration.
7. Federation, governance, and independently managed extensions.

See [Architecture](docs/ARCHITECTURE.md), [Protocol](docs/PROTOCOL.md), [Threat Model](docs/THREAT-MODEL.md), [Post-Quantum Plan](docs/POST-QUANTUM.md), and [Open Development Team Operating System](docs/OPEN-DEVELOPMENT-TEAM-OPERATING-SYSTEM.md).

## Development

The first implementation target is a Linux node daemon and CLI, followed by a real two-node integration test. See ROADMAP.md and docs/DEVELOPMENT-TEAMS.md.

## Security boundary

This project is for authorized distributed computing and defensive engineering. Nodes must not execute arbitrary commands supplied by remote peers. Operators must explicitly enable task types and resource limits. Never connect nodes you do not own or have permission to administer.

## Claims and release policy

A feature is implemented only when code exists and tests exercise it. A feature is operational only when a reproducible integration test demonstrates the real workflow. Post-quantum protection is not claimed until a reviewed, interoperable implementation is integrated and tested. No certification or military-grade claim is made.

## License

**Open-source publication blocker:** no license has been selected or added. Until an OSI-approved license is committed, default copyright applies and redistribution/modification rights must not be assumed. License selection and a complete third-party notice review are required before describing this repository as open source.
