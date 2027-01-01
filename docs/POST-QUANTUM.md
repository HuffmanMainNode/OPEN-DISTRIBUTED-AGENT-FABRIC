# Post-Quantum Security Strategy

## Objective
Prepare the fabric for cryptographic migration without inventing algorithms or claiming quantum resistance before implementation and review.

## Standards direction
Evaluate NIST-standardized ML-KEM for key establishment and ML-DSA for digital signatures. Assess SLH-DSA where its security/performance trade-offs fit. Use maintained implementations with published test vectors and a clear update policy. Algorithm selection and deployment profiles require explicit cryptographic review.

## Migration requirements
- Hybrid classical plus post-quantum key establishment during transition where protocol design and vetted libraries support it.
- Algorithm agility with strict downgrade protection.
- Versioned key identifiers and rotation/revocation.
- Domain separation and transcript binding.
- Interoperability tests across supported implementations.
- Key-size, latency, bandwidth, memory, and CPU benchmarks on target Linux hardware.
- Documented fallback and incident response procedures.

## Prohibited shortcuts
Do not design custom lattice schemes, combine algorithms ad hoc, label classical Ed25519 as post-quantum, or claim FIPS validation without evidence. A dependency on a PQC library alone does not establish end-to-end PQC protection.
