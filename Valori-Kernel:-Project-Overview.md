# Valori Kernel: Project Overview

**Valori** is a deterministic computation kernel designed to eliminate **substrate-induced divergence** across heterogeneous architectures (x86 / ARM / GPU / embedded).

It serves as the **Virtual Substrate Layer ($\Sigma_v$)** for mission-critical AI, ensuring that computation is not an artifact of the hardware, but a mathematical constant.

## The Core Mandate
Valori provides:
* **Fixed-Point Arithmetic Execution:** Eliminating floating-point drift at the ingest layer.
* [cite_start]**Substrate-Invariant Memory Evolution:** Preserving the "World Line" of the agent across hardware migrations[cite: 1].
* **Deterministic Ingestion + Transformation:** Acting as a "Boundary Operator" for incoming data.
* **Reproducible State:** Enabling bit-exact replay and forensic audit.

## The Systems Constraint
Valori treats determinism not as a numerical optimization problem, but as a **substrate-level systems constraint**.

The kernel operates on the premise that floating-point computation produces divergent world-lines across substrates even under:
* Identical Models
* Identical Code Paths
* Identical Random Seeds

## The Solution: A Virtual Substrate
Valori introduces a deterministic execution layer that **normalizes computation** before the substrate has the opportunity to diverge. 

The project focuses on:
1.  **Correctness** over throughput.
2.  **Reproducibility** over performance shortcuts.
3.  **Verifiable Execution** over approximate arithmetic.

## Scope
**Valori Kernel** is the open-source research core of the system.
Commercial evaluator pipelines (Audit, Forensics) are built on top of the kernel but are not part of this open repository.