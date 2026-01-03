# Why Valori Uses Fixed-Point Arithmetic

IEEE-754 floating-point is consistent in specification,
but non-invariant in practice.

Different substrates produce different trajectories due to:

- instruction-level optimization
- reduction ordering
- fused multiply-add contraction
- microarchitecture scheduling

Even when outputs appear “close”,
the world-line of the memory state diverges.

---

## The Valori Approach

Valori constrains computation using deterministic fixed-point arithmetic.

Current execution mode:

- Q16.16 fixed-point

Properties:

- substrate-invariant
- reproducible
- bit-exact

Trade-off:

- reduced dynamic range
- dramatically improved determinism

This is deliberate.

Valori prioritizes:

- continuity
- auditability
- invariance

over unconstrained magnitude.

---

## Roadmap

The kernel architecture is designed to expand into:

- Q32.32
- Q48.16
- precision-selectable computation profiles

These are intended for:

- scientific workloads
- high-magnitude embeddings
- robotics & embedded compute
- safety-critical systems
