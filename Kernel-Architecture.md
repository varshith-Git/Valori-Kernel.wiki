# Valori Kernel Architecture

Valori enforces deterministic execution through staged ingestion:

1) Pre-substrate normalization
2) Fixed-point quantization
3) Deterministic WAL write
4) Snapshot-anchored replay
5) Cross-hardware validation

The kernel functions as a **deterministic execution boundary**.

It does not attempt to accelerate computation.
It prevents divergence in state evolution.

---

## Design Goals

- same input
- same environment state
- same log history

must produce:

- same output
- on any machine
- at any time

The kernel enables:

- deterministic ingestion replay
- identical WAL reconstruction
- bit-level snapshot verification
- migration without world-line drift

---

## What Valori Is Not

Valori is not a:

- vector database
- index engine
- search accelerator

Those belong at the application layer.

Valori is:

- a deterministic substrate
- an execution foundation
- a continuity enforcement layer

Evaluator pipelines are built on top of it,
but the kernel remains small, strict, and verifiable.
