# Valori Kernel — Deterministic Substrate Compute Layer

Valori Kernel is a deterministic computation substrate designed to eliminate
floating-point divergence across architectures (x86 / ARM / embedded).

The goal is not to be a faster database or search engine.

Valori enforces **bit-exact, reproducible state evolution** across hardware,
by constraining computation before the substrate has an opportunity to diverge.

The kernel guarantees:

- deterministic ingestion
- deterministic arithmetic
- deterministic snapshots + WAL replay
- deterministic migration across machines

Valori treats nondeterminism not as a numerical artifact,
but as a **substrate-level systems failure mode**.

This project is the open-source research core.
Application-layer evaluator pipelines are built on top of the kernel
and remain private.

---

## Core Principles

Valori prioritizes:

1) correctness over speed  
2) reproducibility over approximation  
3) substrate continuity over floating-point convenience  

The kernel exists for:

- research
- verification
- compliance
- safety-critical inference
- deterministic analytics / forensics

It is not intended to compete with:

- FAISS
- Pinecone
- Milvus

Those systems optimize for performance.

Valori optimizes for **provable execution identity**.

---

## Mission

To provide a **substrate-invariant deterministic execution boundary**
that preserves state continuity across architectures.

Valori is a foundation,
not an application.
