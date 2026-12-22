# Systems Engineering Programme

**Status: Approved Baseline v1.0**

**Understand the machine. Engineer the systems. Optimize the computation.**

## 1. Overview

The Systems Engineering Programme is a structured engineering development framework focused on understanding, building, debugging, and optimizing software across the computing stack.

It combines two complementary engineering disciplines:

- **Systems Engineering:** Operating systems, Linux internals, networking, storage, distributed systems, concurrency, and infrastructure.
- **High-Performance Computing (HPC):** Computer architecture, parallel computing, CPU optimization, GPU programming, and AI infrastructure.

The programme establishes a shared technical foundation before introducing specialized engineering work.

It is designed to complement existing engineering projects rather than operate as an independent learning programme.

## 2. Objective

Develop the practical engineering competence required to transition toward systems engineering and establish a credible entry point into performance engineering and HPC.

The programme prioritizes:

- Understanding how software interacts with hardware.
- Building reliable, efficient, and maintainable systems.
- Investigating performance bottlenecks.
- Understanding operating systems and computer architecture.
- Understanding compiler fundamentals and generated code.
- Applying concurrency and parallel computing.
- Developing practical experience with CPU and GPU execution.
- Producing independently verifiable engineering evidence.

## 3. Expected Outcome

The programme targets a strong generalist foundation with two specialization entry points:

1. Systems engineering.
2. High-performance computing and AI infrastructure.

It does not claim to produce a professional Linux kernel specialist, GPU performance engineer, or distributed systems specialist within a fixed period.

Specialist competence requires further experience, sustained practice, and substantial work in the relevant engineering domain.

The programme establishes foundational competence and credible engineering evidence from which deeper specialization can develop.

## 4. Starting Level

The starting assumption is a working software engineer with practical engineering experience and gaps in low-level systems knowledge.

The programme does not assume mastery of:

- C and manual memory management.
- Computer architecture and assembly.
- Operating system internals.
- Low-level concurrency.
- CPU and GPU performance engineering.
- Distributed systems implementation.

Foundational knowledge will be assessed rather than assumed. The assessment instrument and entry procedure are defined through Gate 2.

## 5. Programme Architecture

**Systems → Performance → Compute.**

A shared technical foundation, including compiler fundamentals, is followed by alternating learning blocks: systems engineering (primary), then HPC (secondary).

The programme uses existing engineering projects as its primary practical learning environment. Independent exercises address competencies that existing projects do not adequately cover.

Technical dependencies, sequencing, deliverables, and progression criteria are defined in `architecture.md`.

## 6. Learning Strategy

Existing engineering projects are the primary source of practical learning.

Independent exercises address specific knowledge gaps that existing projects do not cover.

The programme will not duplicate work already being performed in existing repositories.

Examples include:

- Existing operating system work provides practical systems programming and operating system experience.
- A possible future microkernel project may provide deeper operating system architecture experience.
- Existing infrastructure work provides opportunities to study Linux, automation, isolation, and reliability.
- Independent networking exercises address networking concepts not adequately covered by existing projects.
- Performance investigations use existing code before introducing unrelated benchmarking projects.

The project-to-competency map, maintained as part of the programme architecture, identifies where existing repositories provide sufficient evidence and where independent exercises are necessary.

Repository suitability must be established through implementation, testing, and documentation evidence rather than assumed from project descriptions.

## 7. Completion Criteria

Every learning stage requires three elements:

- **Exposure:** Demonstrate understanding of the relevant concepts.
- **Deliverable:** Produce a practical implementation or technical investigation.
- **Assessment:** Satisfy a predefined, objective pass test.

The pass test must be documented before the stage begins. See `architecture.md`, section 11.

A deliverable must include appropriate evidence, such as:

- Source code.
- Automated tests.
- Reproducible experiments.
- Benchmark results, where applicable.
- Profiling or debugging evidence.
- Documented design decisions.
- Known limitations.

At least one external check is required per stage. Acceptable checks include peer review, external code review, a reviewed open-source contribution, or adversarial technical review.

Self-assessment alone is insufficient.

## 8. Engineering Languages

Languages are selected according to their engineering purpose.

| Language | Purpose |
|---|---|
| C | Memory management and low-level systems programming |
| C++ | Performance-critical software and CUDA development |
| Rust | Memory-safe systems programming |
| Assembly | Understanding machine instructions and compiler output |
| Python | Automation, numerical experiments, and Triton development |
| CUDA | NVIDIA GPU programming |
| Triton | GPU kernel development |

C comes first, and C++ precedes CUDA.

Rust may start any time after the C and memory fundamentals, when project work calls for it. It does not have to wait for C++.

Assembly is learned through practical inspection of compiler-generated output rather than as a separate language specialization.

## 9. Hardware and Development Environment

The programme uses a CPU-first development strategy.

GPU development follows a cloud-access model when compatible local hardware is unavailable.

GPU experiments must document:

- GPU model.
- Available memory.
- Software and driver versions.
- CUDA and compiler versions.
- Benchmark configuration.
- Workload characteristics.

Cloud resources must be used selectively, with cost and reproducibility considered.

Provider selection, budget ceiling, and the standard GPU environment record are confirmed at Gate 2.

## 10. Portfolio Requirements

Engineering competence must be independently inspectable.

The programme requires a public portfolio built around:

- GitHub repositories.
- Technical documentation.
- Architecture decisions.
- Testing and benchmark results.
- Performance investigations.
- Meaningful open-source contributions.

Technical writing should explain engineering decisions, implementation trade-offs, debugging investigations, and measured results.

Project completion without supporting evidence does not satisfy the portfolio requirement.

A performance claim without a reproducible measurement and documented environment is not portfolio evidence.

The minimum open-source contribution threshold is confirmed at Gate 2. The provisional target is at least one reviewed patch in a systems-adjacent project, with the review publicly inspectable.

## 11. Time Expectations

An initial planning horizon of approximately 18 months may provide 800–1,170 focused hours at 10–15 hours per week.

The weekly 10–15 hours include work on existing projects when that work produces programme evidence. The programme adds no separate hour budget.

This is a scheduling estimate, not a mastery guarantee.

The actual duration depends on existing competence, project complexity, available hardware, and assessment results.

The programme advances through demonstrated outcomes rather than calendar deadlines. The workload estimate must be validated against the actual deliverables during Gate 2.

## 12. Governance

The programme follows three explicit review gates.

- **Gate 1: Architecture approval** — Approve programme scope, starting level, career outcome, learning architecture, track sequencing, and completion model.
- **Gate 2: Curriculum approval** — Approve curriculum, technical dependencies, learning resources, workload assumptions, assessment instruments, and progression criteria.
- **Gate 3: Engineering execution approval** — Approve practical projects, engineering standards, testing requirements, and decision records.

The roadmap must be reviewed at the end of every learning stage.

Changes to programme scope, sequencing, language strategy, or specialization priorities must be documented through Architecture Decision Records (ADRs).

## 13. Guiding Principle

Understand the machine.

Engineer the systems.

Optimize the computation.

Measure everything.

Define what done means before starting.
