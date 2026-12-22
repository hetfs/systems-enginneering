Systems Engineering Programme

Status: Gate 2 Review — Proposed Revision
Programme target: 24 months
Expected completion window: 18–30 months

Understand the machine. Engineer the systems. Optimize the computation.

1. Overview

The Systems Engineering Programme is a structured engineering development framework focused on understanding, building, debugging, and optimizing software across the computing stack.

It combines two complementary engineering disciplines:

- Systems Engineering: Operating systems, Linux internals, networking, storage, distributed systems, concurrency, and infrastructure.
- High-Performance Computing (HPC): Computer architecture, parallel computing, CPU optimization, GPU programming, numerical computing, and AI infrastructure.

Systems Engineering is the primary discipline. HPC and AI infrastructure provide secondary specialization paths built on a shared technical foundation.

The programme establishes fundamental engineering competence before introducing advanced and specialized work.

It is designed to complement existing engineering projects rather than operate as an independent learning programme.

2. Objective

Develop the practical engineering competence required to transition toward systems engineering and establish a credible foundation for further specialization in performance engineering, HPC, and AI infrastructure.

The programme prioritizes:

- Understanding how software interacts with hardware.
- Building reliable, efficient, and maintainable systems.
- Investigating performance bottlenecks.
- Understanding computer architecture and operating systems.
- Implementing memory management, concurrency, and compiler fundamentals.
- Developing practical Linux and infrastructure engineering skills.
- Applying parallel computing and numerical methods.
- Understanding CPU and GPU execution.
- Developing practical experience with CUDA and Triton.
- Producing independently verifiable engineering evidence.

3. Expected Outcome

The programme targets a strong generalist engineering foundation with three complementary competency areas:

1. Systems Engineering: Systems programming, operating systems, infrastructure, networking, storage, concurrency, and distributed systems.
2. Performance Engineering: Profiling, benchmarking, optimization, memory behavior, and computational efficiency.
3. HPC and AI Infrastructure: Parallel computing, GPU programming, numerical workloads, and AI inference infrastructure.

The programme does not claim to produce a professional Linux kernel specialist, GPU performance engineer, or distributed systems specialist within a fixed period.

Specialist competence requires further experience, sustained practice, and substantial work in the relevant engineering domain.

The programme establishes foundational competence and credible engineering evidence from which deeper specialization can develop.

4. Starting Level

The starting assumption is a working software engineer with practical engineering experience and gaps in low-level systems knowledge.

The programme does not assume mastery of:

- C and manual memory management.
- Computer architecture and assembly.
- Operating system internals.
- Compiler construction.
- Low-level concurrency.
- CPU and GPU performance engineering.
- Distributed systems implementation.
- Numerical computing and parallel programming.

Foundational knowledge must be assessed rather than assumed.

The baseline assessment instrument and entry procedure are defined in "docs/curriculum.md".

Existing competence may be recognized when supported by sufficient implementation, testing, documentation, and independent assessment evidence.

5. Programme Architecture

Systems → Performance → Compute.

The programme follows a progressive nine-block structure.

A shared technical foundation establishes computer architecture, systems programming, compiler fundamentals, and programming language competence.

Systems Engineering remains the primary learning path. HPC and AI infrastructure introduce advanced computational concepts and GPU engineering on top of that foundation.

The programme uses existing engineering projects as its primary practical learning environment. Independent exercises address competencies that existing projects do not adequately cover.

Technical dependencies, sequencing, deliverables, workload estimates, and progression criteria are defined in ""docs/architecture.md"" (docs/architecture.md) and ""docs/curriculum.md"" (docs/curriculum.md).

6. Learning Strategy

Existing engineering projects are the primary source of practical learning.

Independent exercises address specific knowledge gaps that existing projects do not cover.

The programme will not duplicate work already being performed in existing repositories.

Examples include:

- Existing operating system work provides opportunities to study systems programming, operating system behavior, and infrastructure.
- A possible future microkernel project may provide deeper operating system architecture experience.
- Existing infrastructure work provides opportunities to study Linux, automation, isolation, and reliability.
- Existing compiler and environment integration work provides opportunities to study parsing, integration, and execution concepts where technically applicable.
- Independent networking exercises address networking concepts not adequately covered by existing projects.
- Performance investigations use existing implementations before introducing unrelated benchmarking projects.
- GPU experiments build on existing numerical and computational work where suitable.

The project-to-competency map identifies where existing repositories may provide sufficient evidence and where independent exercises are necessary.

Repository suitability must be established through source inspection, implementation, testing, and documentation evidence rather than assumed from project descriptions.

7. Completion Criteria

Every learning block requires three elements:

- Exposure: Demonstrate understanding of the relevant concepts.
- Deliverable: Produce a practical implementation or technical investigation.
- Assessment: Satisfy predefined, objective acceptance criteria.

Acceptance criteria must be documented before implementation or assessment begins.

A deliverable must include appropriate evidence, such as:

- Source code.
- Automated tests.
- Reproducible experiments.
- Benchmark results, where applicable.
- Profiling or debugging evidence.
- Documented design decisions.
- Technical reports.
- Known limitations.

Independent external assessment is required for every block.

Self-assessment alone is insufficient.

The assessment framework, evidence requirements, and progression policy are defined in ""docs/curriculum.md"" (docs/curriculum.md).

8. Engineering Languages

Languages are selected according to their engineering purpose.

Language| Engineering role
C| Memory management, low-level programming, and systems interfaces
C++| Resource management, abstractions, and performance-oriented programming
Rust| Memory-safe systems programming and reliable systems components
Python| Automation, testing, numerical computing, benchmarking, and AI infrastructure
Assembly| Understanding machine instructions and compiler output
CUDA| NVIDIA GPU programming and optimization
Triton| GPU kernel development and experimentation

C comes first because it establishes the foundations of memory management and low-level execution.

C++ builds on those foundations and introduces resource management, abstractions, and performance-oriented programming.

Rust follows the established C and memory fundamentals. It may be introduced when project work calls for it and does not have to wait for C++ mastery.

Python is included as an assessed engineering language in the proposed Gate 2 curriculum. Its practical applications include automation, testing, numerical experiments, benchmarking, and AI infrastructure workflows.

C++ precedes CUDA. Assembly is learned through practical inspection of compiler-generated output rather than as a separate language specialization.

9. Hardware and Development Environment

The programme follows a local-first, CPU-capable development strategy with supplementary GPU resources.

The approved hardware procurement requirements are maintained in ""hardware.md"" (hardware.md).

The hardware baseline prioritizes:

- NVIDIA RTX 4060 Laptop GPU with 8 GB VRAM.
- Upgradeable system memory, preferably 32 GB DDR5.
- A capable modern H-series or HS/HX processor.
- NVMe storage.
- Effective sustained cooling.
- Linux compatibility.

GPU development uses compatible local hardware as the primary environment where available.

Cloud GPU resources supplement local development when workloads exceed available hardware capabilities or require additional compute resources.

GPU experiments must document:

- GPU and CPU models.
- Available memory.
- Operating system.
- Driver and CUDA versions.
- Compiler and framework versions.
- Benchmark configuration.
- Workload characteristics.
- Measurement methodology.

Cloud resources must be used selectively, with cost and reproducibility considered.

No paid cloud GPU resource may be provisioned or used without explicit budget authorization.

CPU implementations remain available for essential algorithmic learning objectives when compatible GPU hardware is unavailable.

10. Portfolio and Open-Source Requirements

Engineering competence must be independently inspectable.

The programme requires a public technical portfolio built around:

- GitHub repositories.
- Practical implementations.
- Technical documentation.
- Architecture and design decisions.
- Automated testing.
- Reproducible experiments.
- Benchmark and profiling results.
- Performance investigations.
- Meaningful open-source contributions.

Technical writing should explain engineering decisions, implementation trade-offs, debugging investigations, and measured results.

Project completion without supporting evidence does not satisfy the portfolio requirement.

A performance claim without a reproducible measurement and documented environment is not sufficient evidence.

The proposed minimum open-source contribution requirement is at least one substantive, accepted upstream contribution to a systems-related project. Its formal acceptance criteria are defined in "docs/curriculum.md".

11. Programme Duration and Workload

The programme adopts the following duration policy:

- Target duration: 24 months.
- Expected completion window: 18–30 months.
- Extension: Permitted beyond 30 months when necessary to meet competency and assessment requirements.

The 24-month target is a planning objective, not a guaranteed completion deadline.

The revised curriculum estimates a core workload of 835–1,120 hours.

A 15% contingency allowance has been proposed to account for debugging, integration, remediation, assessment preparation, and unexpected technical complexity.

If approved, the resulting planning estimate will be approximately 960–1,290 hours, including contingency.

The expected weekly commitment is 10–15 hours.

Weekly commitment| Estimated completion
10 hours| 22–30 months
12.5 hours| 18–24 months
15 hours| 15–20 months

The weekly commitment includes qualifying work on existing engineering projects when that work produces programme evidence. The programme does not add a separate hour budget for unrelated project activities.

These figures are planning estimates, not mastery guarantees.

Actual completion time depends on existing competence, project complexity, available hardware, assessment outcomes, and remediation requirements.

The programme advances through demonstrated outcomes rather than calendar deadlines. Technical requirements must not be reduced simply to meet the target duration.

The detailed workload breakdown and contingency decision are maintained in "docs/curriculum.md".

12. Governance

The programme follows three explicit review gates.

- Gate 1: Architecture approval — Approve programme scope, starting level, career outcome, learning architecture, track sequencing, and completion model.
- Gate 2: Curriculum approval — Approve curriculum blocks, technical dependencies, workload assumptions, learning resources, assessment instruments, and progression criteria.
- Gate 3: Engineering execution approval — Approve practical projects, engineering standards, testing requirements, and execution readiness.

The roadmap must be reviewed at the end of every learning block.

Changes to programme scope, sequencing, language strategy, specialization priorities, or acceptance requirements must be documented and reflected in the relevant programme documentation.

Programme-level curriculum decisions and their approval status are maintained in "docs/curriculum.md". No separate ADR-001 document is required.

The README, architecture, curriculum, and hardware requirements must remain consistent.

13. Programme Documentation

The repository maintains four primary documentation files:

Document| Responsibility
"README.md"| Programme overview, objectives, duration, and navigation
"docs/architecture.md"| Programme architecture, principles, dependencies, and structural design
"docs/curriculum.md"| Curriculum blocks, workload, assessments, progression, and programme decisions
"hardware.md"| Hardware procurement requirements and specifications

The curriculum is the single source of truth for programme execution and curriculum-level decisions.

The architecture defines how the programme is structured.

The hardware document defines the procurement baseline and hardware requirements.

The README provides the entry point and high-level programme description.

14. Guiding Principle

Understand the machine.

Engineer the systems.

Optimize the computation.

Measure everything.

Define what done means before starting.
