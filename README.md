# Systems Engineering Programme

> **Document control**
> - Document: `README.md`
> - Status: `Gate 2 draft — not approved`
> - Version: `1.1-draft`
> - Owner: `Programme Lead`
> - Review date: `2026-12-22`
> - Approval record: `Gate 1 architecture approved; Gate 2 curriculum pending`

A 24-month programme (planning objective; 18–30 month completion window) that builds systems-engineering competence from computer-systems foundations through distributed systems, GPU computing, and a systems capstone.

The programme is **not execution-ready**. Gate 1 approved the architecture baseline. Gate 2 is open: the curriculum and hardware baseline are drafts, and the mandatory open items in `docs/architecture.md` §15 (B1–B12) remain unresolved. Do not represent the programme as approved until Gate 2 closes.

---

## 1. What this programme is

The programme trains a systems engineer to build, measure, and reason about real systems across the stack: machine model, memory and concurrency, multi-language engineering, Linux and containers, GPU computing, distributed systems, observability and performance, ML systems, and a capstone.

It is **not** a course catalogue. Every block is:

- **outcome-driven** — an action-verb outcome statement, not a topic list;
- **evidence-gated** — a block is complete only when a reviewer records a pass;
- **spine-aligned** — six capabilities (lifetime, concurrency, measurement, failure analysis, trade-off reasoning, systems boundary reasoning) recur at increasing complexity across the programme;
- **externally assessed** — the learner is never the sole assessor of their own work.

---

## 2. Who this is for

- **Learners** building professional systems-engineering depth beyond coursework.
- **Reviewers** who assess block deliverables against published criteria.
- **Maintainers** who own documents, blocks, and decisions in this repository.

See [repository.md](repository.md) for the role-based navigation map.

---

## 3. Programme structure

```text
Stage 0 — Readiness
  B0  Diagnostic Placement and Environment Record

Stage 1 — Machine Foundations
  B1  Computer Systems Foundations
  B2  Memory & Runtime Systems
  B3  Concurrency & Synchronization

Stage 2 — Engineering Practice
  B4  Multi-Language Engineering (C++, Rust, Python)
  B5  Linux Systems, Networking & Containers

Stage 3 — Accelerated and Distributed Systems
  B6  GPU Computing Foundations
  B7A Distributed Systems (bounded Raft)
  B7B Observability & Performance Engineering

Stage 4 — Applied Systems
  B8  ML Systems & Inference Optimization
  B9  Capstone
