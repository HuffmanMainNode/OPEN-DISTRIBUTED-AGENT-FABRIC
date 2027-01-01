# Ecosystem Market Review

**Status:** research snapshot  
**Scope:** public, open-source agent orchestration and distributed execution infrastructure  
**Purpose:** reuse mature components where they solve an established problem; reserve original engineering for the interoperability, trust, policy, and operator-sovereignty gaps this project is intended to address.

This is an evidence-led starting point, not a claim that every project has been exhaustively benchmarked. Verify current release activity, license terms, security posture, and compatibility before adopting any dependency.

## Executive decision

Do not build a new general-purpose agent framework, workflow engine, message broker, sandbox, or identity system from scratch.

Build a small, auditable **federation and execution layer** that composes established components through explicit adapters. Keep the protocol, peer identity/enrollment, authorization policy, task contracts, audit receipts, and operator controls independent of any one model vendor or orchestration framework.

The architecture should support independently operated nodes without requiring a central scheduler. Optional federation services may improve discovery or convenience, but must not become mandatory trust roots or single points of failure.

## Market map

| Capability | Mature projects to evaluate | Candidate use in this project | Main caution |
|---|---|---|---|
| Agent orchestration | [LangGraph](https://github.com/langchain-ai/langgraph), [Microsoft Agent Framework](https://github.com/microsoft/agent-framework), [CrewAI](https://github.com/crewAIInc/crewAI), [Google ADK](https://github.com/google/adk-python), [Agno](https://github.com/agno-agi/agno), [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Adapter layer for agent logic, tool use, delegation, and human approval | Frameworks differ in state, execution semantics, licenses, and operational assumptions. Do not make one framework the wire protocol. |
| Durable execution | [Temporal](https://github.com/temporalio/temporal) | Optional durable workflow backend for deployments that choose to operate it | A durable workflow service is not itself a decentralized peer network. |
| Agent interoperability | [A2A](https://github.com/a2aproject/A2A), [Model Context Protocol](https://github.com/modelcontextprotocol) | A2A for agent-to-agent discovery/delegation; MCP for tool/context interfaces | Protocol support does not replace authentication, authorization, task policy, or trust decisions. |
| Peer networking | [libp2p](https://github.com/libp2p), [NATS](https://github.com/nats-io/nats-server) | Evaluate libp2p for peer-to-peer transports; NATS for optional brokered deployments | Brokered messaging and peer-to-peer connectivity are different deployment models; neither should be mislabeled. |
| Identity and workload trust | [SPIFFE](https://github.com/spiffe/spiffe), [SPIRE](https://github.com/spiffe/spire) | Workload identity concepts and interoperable identity material | Identity issuance and trust-domain administration remain explicit operator responsibilities. |
| Authorization | [Open Policy Agent](https://github.com/open-policy-agent/opa), [Cedar](https://github.com/cedar-policy) | Policy evaluation for task, tool, peer, and resource permissions | Policy must fail closed; policy distribution and versioning need authenticated provenance. |
| Sandboxed execution | [Wasmtime](https://github.com/bytecodealliance/wasmtime), [gVisor](https://github.com/google/gvisor), [Firecracker](https://github.com/firecracker-microvm/firecracker) | Select execution isolation by workload risk and deployment constraints | No sandbox is a substitute for least privilege, host hardening, resource limits, and defense in depth. |
| Observability | [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-collector), [Prometheus](https://github.com/prometheus/prometheus) | Standardized traces, metrics, and logs | Telemetry can expose sensitive task data; redact and minimize by default. |
| Software supply chain | [Sigstore](https://github.com/sigstore), [in-toto](https://github.com/in-toto/in-toto), [Syft](https://github.com/anchore/syft), [Grype](https://github.com/anchore/grype) | Signing, provenance, SBOM generation, and vulnerability scanning | A generated SBOM or signature is evidence only when its origin and verification are checked. |

## Recommended architecture boundary

### Build and own

1. Versioned task and result contracts with strict schemas.
2. Peer enrollment, trust-domain configuration, and revocation semantics.
3. Authorization decisions and operator-defined capability policies.
4. Signed task envelopes, replay resistance, expiry, and idempotency rules.
5. Portable audit receipts that record the policy and software identity used for execution.
6. A transport-neutral node interface and conformance test suite.
7. A federation model in which nodes can operate independently and reject untrusted peers.

### Integrate rather than reinvent

- Agent frameworks through adapters.
- Durable execution engines through optional backends.
- MCP tool servers and A2A agent interfaces through bounded gateways.
- Established peer transports and brokers where they fit the deployment.
- Workload identity, policy engines, sandbox runtimes, telemetry, and supply-chain tools.

### Explicitly out of scope

- A custom cryptographic algorithm or home-grown key exchange.
- An unbounded remote-shell or arbitrary-code execution interface.
- A mandatory central coordinator or universal trust authority.
- Claims of production readiness, decentralization, isolation, or post-quantum security without corresponding implementation and tests.

## Selection gates

Every dependency proposal must include:

- Exact upstream repository, release/tag, commit, license, and maintenance status.
- Supported operating systems and language/runtime compatibility.
- Threat-model fit and known security advisories.
- Data flows, network listeners, privileges, and persistence requirements.
- Resource footprint and reproducible benchmark method.
- Adapter boundary and an exit strategy if the dependency is replaced.
- Automated compatibility and failure-mode tests.

Do not select a dependency solely by star count, popularity, benchmark marketing, or a feature checklist. Run a small proof of compatibility against the actual node protocol and threat model.

## First implementation sequence

1. Freeze the node/task contract and threat-model requirements before choosing a framework.
2. Prototype a single-node Linux runtime with a strict allowlist of task handlers.
3. Prove two independently configured nodes can authenticate, exchange a task, enforce local policy, and return a verifiable receipt.
4. Add one agent-framework adapter and one sandbox backend; keep both replaceable.
5. Add replay, malformed-message, authorization, resource-exhaustion, and disconnect/recovery tests.
6. Add Windows compatibility after the Linux behavior is stable. CI targets Linux and Windows; macOS runners are intentionally excluded.
7. Publish a pre-release only after reproducible builds, test evidence, dependency review, and release artifacts are verified.

## Research references

- [Multi-agent framework survey (2026)](https://www.mdpi.com/1999-5903/18/6/326) — comparative overview of orchestration patterns and framework trade-offs.
- [Awesome AI agent orchestration](https://github.com/awesome-llms-labs/awesome-AI-agent-orchestration) — broad discovery index; treat as a lead list, not an authoritative security or licensing assessment.
- [Awesome agent infrastructure](https://github.com/backblaze-labs/awesome-agent-infrastructure) — discovery index for runtime, sandbox, memory, tool, and observability components.
- [ETSI GR ENI 056](https://www.etsi.org/deliver/etsi_gr/ENI/001_099/056/04.01.01_60/gr_ENI056v040101p.pdf) — standards-oriented survey of multi-agent frameworks and patterns.

## Research limitations

This snapshot identifies candidates and architectural boundaries. It does not establish that a dependency is currently secure, production-ready, license-compatible, or suitable for this repository. Those conclusions require per-project review of upstream source, release history, advisories, license text, and reproducible tests at the time of adoption.
