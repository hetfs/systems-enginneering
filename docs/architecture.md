Systems Engineering Programme — System Architecture

Document status: Approved Baseline v1.0
Programme: Systems Engineering with HPC and AI Infrastructure
Document role: Technical learning architecture and progression model

---

1. Purpose

This document defines the technical architecture of the Systems Engineering Programme. It establishes the learning layers, technical dependencies, specialization boundaries, practical integration model, assessment requirements, and progression rules.

The programme is designed to develop strong systems engineering foundations before progressing into advanced systems engineering, high-performance computing (HPC), and AI infrastructure.

It uses an evidence-based approach. Competency is demonstrated through implementation, testing, measurement, technical explanation, and external review—not course completion alone.

1.1 Scope

This architecture owns:

- Technical learning dependencies.
- Foundation and specialization boundaries.
- Learning blocks and progression.
- Practical deliverables and evidence requirements.
- Integration with existing engineering projects.
- Testing, assessment, and competency tracking.
- Capstone structure.
- Governance and unresolved Gate 2 decisions.

The programme's objectives, intended career outcomes, time commitment, language roles, and public portfolio commitments are defined in "README.md".

1.2 Architectural principles

1. Foundations before specialization: Establish the necessary computer science and systems fundamentals before advanced topics.
2. Existing projects before artificial projects: Use existing engineering work where it provides sufficient practical evidence.
3. Systems engineering is primary: Systems engineering is the programme's central specialization.
4. HPC is secondary: HPC and AI infrastructure extend the systems foundation rather than replace it.
5. Alternating specialization blocks: Systems and HPC blocks alternate after the shared foundation.
6. Evidence-based progression: Every learning block produces assessable evidence.
7. Performance must be measured: Performance claims require reproducible experiments.
8. Specialization remains open-ended: Advanced topics provide direction without promising professional mastery in every area.

---

2. High-Level Learning Architecture

The programme consists of four layers.

2.1 Shared technical foundation

The shared foundation establishes the knowledge required for both systems engineering and performance-oriented computing.

It includes:

- Computer architecture.
- C programming.
- Memory management.
- Assembly and instruction execution.
- Compiler fundamentals.
- Operating system concepts.
- C++ fundamentals.
- Concurrency and synchronization.
- Debugging and testing.

2.2 Systems engineering specialization

The systems specialization develops the ability to design, implement, debug, secure, and operate software that interacts closely with operating systems and computing infrastructure.

It includes:

- Operating system and Linux internals.
- Networking.
- Storage and databases.
- Distributed systems.
- Virtualization and isolation.
- Security engineering.
- Observability and reliability.
- Systems performance.

2.3 HPC and AI infrastructure specialization

The HPC specialization develops the ability to understand and optimize computational workloads across CPUs, GPUs, and distributed environments.

It includes:

- CPU microarchitecture.
- SIMD and vectorization.
- Numerical computing.
- Memory bandwidth and cache behavior.
- GPU architecture.
- CUDA programming.
- Triton programming.
- Distributed computation.
- AI inference infrastructure.

2.4 Integrated engineering application

The final layer combines systems engineering and performance engineering in practical projects.

Potential application areas include:

- High-performance network services.
- GPU-backed inference systems.
- Distributed compute infrastructure.
- Resource-efficient runtimes.
- Performance-aware storage systems.

Integrated projects must demonstrate both correctness and measurable performance.

---

3. Technical Dependency Model

The following sections define the technical foundations that support the specialization blocks.

3.1 Hardware and execution foundations

Core concepts

- Binary representation and data encoding.
- CPU registers and instruction execution.
- Instruction sets and machine instructions.
- CPU pipelines.
- Memory hierarchy and cache behavior.
- Virtual memory.
- Assembly inspection.

Practical deliverable

Compile three C functions and inspect their generated assembly. Annotate the output and explain how the compiler translates the source operations into machine instructions.

Minimum pass criteria

- All three functions compile using a documented compiler configuration.
- Each function has annotated assembly output.
- Relevant instructions, memory accesses, and control flow are explained.
- The explanation connects generated instructions to the corresponding C operations.

3.2 Systems programming

Core concepts

- C syntax and compilation.
- Pointers and pointer arithmetic.
- Stack and heap allocation.
- Object lifetime and ownership.
- Manual memory management.
- Undefined behavior.
- System calls.
- Debugging and memory diagnostics.

Practical deliverable

Implement a small memory allocator. Investigate allocation behavior, fragmentation, and memory errors.

Minimum pass criteria

- Tests cover allocation, deallocation, alignment, and boundary conditions.
- The test suite passes.
- AddressSanitizer (ASan) reports no memory errors during the defined test run.
- The allocation strategy, design decisions, and limitations are documented.

3.3 Compiler fundamentals

Required concepts

- Lexical analysis.
- Parsing.
- Abstract syntax trees (ASTs).
- Intermediate representations (IR).
- Optimization passes.
- Code generation.
- Linking.

Practical deliverable

Implement a small expression compiler that:

- Accepts arithmetic expressions with variables.
- Builds an AST or simple intermediate representation.
- Performs constant folding.
- Emits C or assembly output.

Minimum pass criteria

- The compiler accepts a defined expression grammar.
- Valid expressions produce expected results.
- Invalid input produces controlled diagnostics.
- Tests cover parsing, evaluation, and generated output.
- At least one constant-folding example is explained before and after optimization.
- Generated output is compiled and executed to verify its behavior.

A complete programming language, bytecode virtual machine, or production-grade compiler is not required.

---

4. Systems Engineering Architecture

The systems specialization develops practical knowledge of operating systems, networking, storage, distributed computing, isolation, security, and reliability.

4.1 Operating systems and Linux internals

Core concepts

- Processes and threads.
- Scheduling.
- System calls.
- Virtual memory.
- Filesystems.
- Kernel architecture.
- Device I/O.
- Kernel and user-space boundaries.

Advanced exposure

- Kernel modules.
- eBPF.
- Kernel debugging.
- Kernel security mechanisms.

Exposure to advanced kernel topics does not automatically establish kernel engineering proficiency. Practical competency must be demonstrated separately.

4.2 Security engineering

Core concepts

- Buffer overflows.
- Memory corruption.
- Use-after-free vulnerabilities.
- Address Space Layout Randomization (ASLR).
- Control-Flow Integrity (CFI).
- Memory-safe programming.
- Linux capabilities.
- Seccomp.
- User namespaces.
- Sandboxing and isolation.

Practical work

Identify a memory-safety defect, explain its consequences, and investigate applicable mitigation techniques.

Rust forms part of the programme's memory-safety strategy. It does not replace the need to understand unsafe behavior, memory corruption, or the underlying execution model.

4.3 Networking

Core concepts

- TCP/IP.
- UDP.
- Socket programming.
- Connection management.
- Asynchronous I/O.
- Buffering.
- Kernel networking.
- Protocol design.

Practical deliverable

Build a concurrent network server or proxy and evaluate its connection handling, latency, and resource consumption.

Minimum pass criteria

- Automated tests cover protocol behavior and error handling.
- Concurrent clients can be handled without data corruption or unhandled failures.
- Stress tests evaluate connection handling and resource limits.
- Latency and resource consumption are measured under a documented workload.
- The concurrency model and known limitations are documented.

4.4 Storage and databases

Core concepts

- Memory versus persistent storage.
- Filesystem behavior.
- Indexing.
- Write-ahead logging (WAL).
- Crash recovery.
- Buffer management.
- Storage performance.

Practical work

Investigate storage durability, recovery behavior, data layout, and performance.

A storage deliverable must define its durability guarantees and demonstrate recovery behavior through repeatable tests.

4.5 Distributed systems

Core concepts

- Replication.
- Consistency models.
- Linearizability.
- Consensus.
- Fault tolerance.
- Failure detection.
- Clock behavior.
- Distributed coordination.

Required practical milestone

Implement and assess the Raft consensus algorithm.

Minimum evidence

- Tests cover leader election.
- Tests cover log replication.
- Tests exercise defined failure scenarios.
- Safety properties and implementation limitations are documented.

Physical clocks are not perfectly synchronized. The programme must establish why wall-clock timestamps cannot be treated as a universally reliable ordering mechanism in distributed systems.

4.6 Virtualization and isolation

Core concepts

- Process isolation.
- Linux namespaces.
- Control groups (cgroups).
- Containers.
- Virtual machines.
- Hypervisors.
- Container runtimes.

Practical work

Investigate how containers, kernel isolation primitives, and virtual machines relate to one another. Demonstrate the differences in their execution and isolation models.

4.7 Observability and reliability

Observability is introduced during the systems specialization survey and developed further in networking and distributed systems work.

Core concepts

- Structured logging.
- Metrics.
- Distributed tracing.
- Latency distributions.
- Error rates.
- Resource utilization.
- Health checks.

Projects must expose enough operational information to investigate failures and evaluate performance.

4.8 Systems performance

Systems performance is developed across the specialization rather than treated as an isolated final topic.

It includes:

- CPU and memory profiling.
- Allocation behavior.
- I/O performance.
- Concurrency overhead.
- Latency analysis.
- Throughput measurement.
- Resource utilization.
- Bottleneck identification.

Performance investigations must use documented workloads and reproducible measurement methods.

---

5. HPC and AI Infrastructure Architecture

The HPC specialization extends the shared foundation into performance-oriented computing.

5.1 Computer architecture for performance

Core concepts

- CPU execution behavior.
- SIMD instructions.
- Cache hierarchy.
- Memory bandwidth.
- NUMA.
- Cache coherence.
- Parallel execution.
- CPU profiling.

Practical work

Investigate how CPU architecture affects workload performance. Compare scalar and vectorized implementations where appropriate.

5.2 Numerical computing

Core concepts

- IEEE 754 floating-point representation.
- Rounding behavior.
- Numerical stability.
- Error propagation.
- Matrix operations.
- BLAS and cuBLAS conventions.
- Arithmetic intensity.
- Roofline analysis.
- Quantization and precision trade-offs.

Practical work

Compare implementations and numerical precision levels. Explain correctness differences, performance behavior, and the effect of precision choices.

5.3 GPU architecture

Core concepts

- GPU execution model.
- Threads and warps.
- Thread blocks.
- Streaming multiprocessors (SMs).
- GPU memory hierarchy.
- Global and shared memory.
- Memory coalescing.
- Occupancy.
- Synchronization.

5.4 GPU programming

The progression is:

1. C and C++ foundations.
2. CUDA programming.
3. Triton programming.

Python supports automation, numerical experimentation, and Triton development.

Practical deliverable

Implement matrix multiplication on both CPU and GPU. Document:

- Correctness.
- Numerical precision.
- Memory behavior.
- Performance.
- Arithmetic intensity.
- Roofline analysis using measured arithmetic intensity.

Minimum pass criteria

- CPU and GPU implementations pass the same correctness tests.
- Numerical differences are measured against a reference implementation or documented tolerance.
- A baseline and reproducible workload are established.
- Arithmetic intensity is calculated using documented operation and data-movement assumptions.
- Roofline analysis compares measured performance with relevant hardware limits.
- Performance differences and bottlenecks are explained.
- The GPU environment record is attached to the results.

5.5 AI infrastructure

Core concepts

- Model inference.
- Tensor operations.
- Memory allocation.
- Batching.
- Quantization.
- Kernel fusion.
- GPU scheduling.
- Model serving.
- Distributed inference.

AI infrastructure is an advanced specialization area. Its inclusion provides a progression path, not a guarantee of professional mastery across all AI infrastructure disciplines.

---

6. Learning Progression

The programme follows a dependency-driven sequence.

Sequence| Learning block| Priority
1| Computer architecture and C| Foundation
2| Systems programming and compilers| Foundation
3| Operating systems and concurrency| Foundation
4| C++ and Rust fundamentals| Foundation
5| Systems engineering specialization| Primary
6| HPC and GPU foundations| Secondary
7| Advanced systems engineering| Primary
8| Advanced HPC and AI infrastructure| Secondary
9| Integrated engineering capstone| Integration

6.1 Progression rules

- The sequence represents technical dependencies, not fixed calendar durations.
- Curriculum and assessments determine completion.
- C precedes C++ and CUDA-dependent work.
- C++ fundamentals must be established before CUDA-dependent programming.
- Rust may begin after C and memory fundamentals when project work calls for it. It does not need to wait for C++ completion.
- Systems engineering remains the primary specialization.
- HPC and systems blocks alternate after the shared foundation.
- The systems specialization survey is a structured learning block. Its internal ordering and stage boundaries are defined in "curriculum.md".
- Networking, storage, virtualization, security, distributed systems, and observability must have explicit sequencing and assessment ownership in the curriculum.

6.2 Foundation deliverables

The following table defines minimum evidence for the shared foundation. Gate 2 establishes the complete test specifications, workloads, and acceptance thresholds.

Foundation block| Required artifact| Minimum pass test
Architecture and C| Three annotated C functions and generated assembly| All functions compile; relevant instructions and memory accesses are explained
Systems programming and compilers| Memory allocator and expression compiler| Tests pass; allocator has no ASan errors; compiler output produces expected results
OS and concurrency| Thread-safe queue| Functional and stress tests pass; no ThreadSanitizer data-race reports
C++ and Rust| One practical component in each language| Tests pass; ownership, resource management, and design decisions are documented

---

7. Existing Project Integration

Existing engineering repositories are practical learning environments. The programme should not create duplicate projects solely to satisfy a syllabus.

A repository may serve as evidence when its implementation, complexity, measurable outcomes, tests, and design documentation meet the competency requirements.

If existing work is insufficient, the programme uses a focused exercise or extends an existing project.

7.1 Candidate competency map

The following are candidate mappings, not confirmed evidence of completed competency. Every mapping must be verified through repository inspection during Gate 2.

Competency| Candidate source| Candidate evidence| Identified gap
Sandboxing and isolation| Arch-Hyprland or Engineer OS| Isolation and capability tests, if implemented| Memory-corruption investigation and mitigation
Storage and recovery| Engineer OS| Crash-recovery tests, if the relevant capability exists| Indexing and buffer management
Rust systems programming| Engineer OS| Rust implementation, tests, and design decisions| Competency depth requires assessment
Kernel architecture| Possible future microkernel project| Design and implementation evidence, if undertaken| Not available until the project starts
Networking| No confirmed existing source| Concurrent server or proxy| Independent exercise unless an existing repository qualifies
GPU programming| No confirmed existing source| Matrix implementation and benchmarks| Independent exercise
Compiler fundamentals| Envo, where relevant| Integration and compiler-pipeline evidence| Expression compiler and low-level code-generation concepts
Shell and process integration| shell-config and powershell-profile| Cross-shell configuration and process-integration tests| Low-level process and memory behavior

7.2 Mapping procedure

For each competency:

1. Identify candidate repositories.
2. Inspect implementation and tests.
3. Compare the available evidence with competency acceptance criteria.
4. Record the repository, evidence location, and remaining gap.
5. Decide whether to use existing work, extend it, or create an independent exercise.

Each mapping record must contain:

- Competency.
- Source repository.
- Evidence location and type.
- Acceptance criteria.
- Identified gap.
- Final decision.

Decisions that introduce substantial independent work or change programme scope require an Architecture Decision Record (ADR).

The mapping is reviewed at every stage exit.

---

8. Development and Testing Architecture

The programme uses appropriate engineering tools for implementation, debugging, validation, and performance analysis.

8.1 Tool categories

Category| Tools
Compiler toolchains| GCC, Clang, LLVM, CMake, Ninja, Cargo
Debugging and memory diagnostics| GDB, LLDB, Valgrind, ASan, UBSan, TSan
Performance analysis| Linux perf, flame graphs, bpftrace, eBPF, NVIDIA Nsight Systems, NVIDIA Nsight Compute

Tool selection depends on the learning block, host environment, and target workload.

8.2 Testing ownership

Testing is part of the curriculum, not an activity reserved for final documentation.

Testing method| Primary ownership
Unit testing| Foundation
Integration testing| Foundation and specialization
Property-based testing| Foundation
Fuzz testing| Foundation, especially C and compiler work
Differential testing| Compiler and numerical computing
Concurrency testing| OS and concurrency foundation, extended in systems specialization
Fault injection| Systems specialization, especially storage and distributed systems
Regression testing| Every learning block and maintained project

Each deliverable must define the tests relevant to its behavior and risks.

---

9. Hardware and Execution Environment

The programme follows a CPU-first and cloud-GPU approach.

CPU-based work must remain independently executable without specialized hardware. GPU resources are introduced when the curriculum reaches GPU-dependent work.

9.1 Performance experiment records

Every performance experiment must record:

- Hardware configuration.
- Software and driver versions.
- Compiler configuration.
- Workload description.
- Benchmark methodology.
- Results.

9.2 GPU experiment records

Every GPU experiment must additionally record:

- GPU model and available memory.
- Cloud provider and instance type, where applicable.
- CUDA version.
- Compiler and library versions.
- Runtime configuration.
- Experiment duration and cost, where available.

The GPU environment record must accompany the corresponding deliverable and results.

The cloud provider, budget ceiling, and experiment limits are mandatory Gate 2 decisions.

---

10. Assessment and Competency Progression

The programme uses three assessment dimensions:

1. Exposure: The learner can explain the relevant concepts and demonstrate basic familiarity.
2. Deliverable: The learner can implement the required artifact and provide supporting evidence.
3. Assessment: The artifact and understanding satisfy predefined acceptance criteria and receive an external check.

A learning stage without a predefined pass test is not ready to begin.

Assessment must distinguish:

- Conceptual understanding.
- Implementation correctness.
- Operational behavior.
- Performance.
- Known limitations.

10.1 Stage-exit record

Every completed learning block produces a stage-exit record containing:

- Block and completion dates.
- Competencies addressed.
- Deliverable and source repository.
- Evidence, including tests, benchmarks, profiling, or debugging results.
- Pass criteria and outcome.
- External review and outcome.
- Known limitations.
- Decision for the next learning block.

10.2 Competency matrix

The competency matrix uses three states:

State| Meaning
Unassessed| No sufficient evidence has been reviewed
Exposure demonstrated| Conceptual understanding and basic familiarity have been demonstrated
Deliverable demonstrated| Required implementation and supporting evidence have passed assessment

The matrix is the baseline assessment instrument and the competency record for stage exits.

At programme entry, the matrix determines which competencies require work. Existing competencies may shorten or remove a foundation block only when evidence has been reviewed against that block's acceptance criteria.

Exposure alone does not automatically justify skipping an implementation block.

The matrix is updated at every stage exit and reviewed at each programme governance gate.

Gate 2 defines the complete competency inventory, evidence requirements, review responsibilities, and entry procedure.

10.3 External assessment

Every stage requires an external assessment check. Self-assessment alone is insufficient.

Acceptable review mechanisms include:

- Peer review by a relevant engineer.
- External code review.
- Reviewed open-source contribution.
- Adversarial technical review that challenges assumptions, design decisions, and evidence.

Each review must record:

- Reviewer.
- Review scope.
- Findings.
- Required changes.
- Resolution or accepted limitations.

Gate 2 defines reviewer qualifications, review arrangements, and a fallback process when an appropriate reviewer is unavailable.

---

11. Portfolio and Evidence Organization

The public portfolio requirements are defined in "README.md". This architecture defines how technical evidence is organized and linked.

Each completed block should reference the relevant evidence:

- Source repository and implementation.
- Architecture and design documentation.
- Tests and test reports.
- Benchmark results.
- Profiling and debugging evidence.
- Technical explanation.
- External review.
- Stage-exit record.

Performance claims must be reproducible from the documented workload, environment, and measurement procedure.

A project that runs successfully but lacks sufficient evidence does not establish competency.

---

12. Programme Governance

The programme uses three governance gates.

12.1 Gate 1 — Architecture approval

Gate 1 establishes the programme's approved architecture and learning direction.

Status: Approved Baseline v1.0.

The README and architecture documents form the approved reference baseline for Gate 2.

12.2 Gate 2 — Curriculum approval

Gate 2 converts the approved architecture into an executable curriculum.

It must establish:

- Subject coverage and technical dependencies.
- Learning block boundaries and sequence.
- Resources and learning references.
- Stage deliverables.
- Objective assessment and acceptance criteria.
- Competency matrix and entry procedure.
- Existing project-to-competency mapping.
- Workload and resource assumptions.
- External assessment arrangements.
- GPU provider and budget guardrails.
- Capstone acceptance criteria.

The curriculum must also be compared with current job postings for the intended engineering roles. The review must identify recurring requirements, gaps, and any justified curriculum changes.

Gate 2 is not complete until its mandatory open items have been resolved and the curriculum has been approved.

12.3 Gate 3 — Engineering execution

Gate 3 governs practical execution and ongoing engineering quality.

It establishes:

- Project implementation.
- Testing and validation.
- Portfolio evidence.
- Engineering decision records.
- Repository conventions.
- Stage-exit reviews.
- Roadmap updates.

12.4 Architecture decision records

Changes to fundamental programme decisions must be documented using ADRs.

The ADR template must be established in "decisions/" before Gate 3.

Each ADR contains:

1. Context.
2. Decision.
3. Consequences.
4. Alternatives considered.

---

13. Architectural Constraints

The following constraints govern curriculum design and execution.

1. Systems engineering remains the primary specialization.
2. HPC and AI infrastructure remain secondary specializations.
3. Shared foundations precede specialization.
4. Systems and HPC specialization blocks alternate.
5. Existing projects take priority over duplicate exercises when they provide sufficient evidence.
6. C precedes C++ and CUDA-dependent work.
7. Rust may begin after C and memory fundamentals when project work calls for it; it does not require C++ completion.
8. Assembly is studied through compiler output inspection and explanation.
9. Specialized GPU hardware is not required for foundation work.
10. Every learning stage requires a practical deliverable and assessment.
11. Professional specialization in every advanced subject is not guaranteed.
12. Performance claims must be reproducible.
13. Pass tests must be defined before a learning stage begins.
14. Every stage requires an external assessment check.
15. Every GPU experiment requires a documented environment record.

---

14. Integrated Engineering Capstone

The capstone combines systems engineering and performance engineering in one substantial project.

Potential directions include:

- High-performance network service.
- Resource-efficient runtime.
- GPU-backed inference system.
- Distributed compute infrastructure.
- Performance-aware storage system.

The final project is selected based on demonstrated competencies, available resources, and the approved curriculum.

14.1 Capstone proposal

The proposal must define:

- Engineering problem and correctness requirements.
- Measurable performance objectives.
- Project scope and constraints.
- Source repository and implementation plan.
- Testing strategy.
- Benchmark and measurement plan.
- Design and architecture records.
- Required correctness and performance evidence.
- External review arrangements.
- Reproducibility requirements.

14.2 Capstone acceptance

The capstone passes only when an independent reviewer can reproduce and verify its correctness and performance using the repository and supporting documentation.

A project that runs but provides no measured performance evidence fails the performance requirement.

A project that is fast but does not satisfy correctness requirements fails the correctness requirement.

Gate 2 defines the capstone template, acceptance thresholds, and assessment rubric.

---

15. Gate 2 Mandatory Open Items

The following items must be resolved before Gate 2 approval.

ID| Open item| Required resolution
B1| Baseline assessment instrument| Populate the competency matrix; define competencies, evidence, review responsibility, and how results determine the entry block
B2| Entry-point procedure| Define the evidence threshold for shortening or skipping each foundation block and the approval process
B3| Capstone acceptance criteria| Define the proposal template, deliverables, evidence, measurable thresholds, external review, and pass/fail rules
B4| Project-to-competency map| Inspect existing repositories, map every competency, record evidence and gaps, and decide whether to reuse, extend, or create work
B5| Compiler scope| Define expression grammar, supported operations, boundaries, expected effort, and acceptance tests
B6| Concurrency deliverable| Define the thread-safe queue specification, API, test workload, and ThreadSanitizer criteria
B7| Roofline analysis| Define the matrix workload, arithmetic-intensity calculation, measurement methodology, and required evidence
B8| Workload estimate| Estimate the allocator, expression compiler, concurrency, network server, storage, Raft, security investigation, CPU/GPU matrix, and capstone work; reconcile the total with the programme timeline
B9| External assessment| Define reviewer qualifications, arrangements, evidence requirements, and fallback process
B10| Open-source contribution threshold| Define the minimum contribution, review evidence, and relevance to systems engineering
B11| Cloud GPU guardrails| Select provider, spending ceiling, experiment limits, and GPU environment record requirements
B12| ADR template| Create and validate the ADR template in "decisions/"

15.1 Additional Gate 2 checks

Gate 2 must also:

- Confirm whether the microkernel project has a defined schedule. If not, it remains optional and must not become a dependency for programme progression.
- Assign testing ownership, including unit, property-based, fuzz, concurrency, and fault-injection testing.
- Validate all existing-project mappings through repository inspection.
- Confirm that portfolio requirements remain consistent with "README.md".
- Confirm that architecture evidence and stage-exit records are organized consistently.
- Compare the proposed curriculum with current job postings for the target engineering roles.
- Record justified changes to the approved baseline through ADRs.

---

16. Completion Standard

The programme is considered successfully completed when the learner can demonstrate the following:

- Strong foundations in computer architecture, C, memory, compilers, operating systems, and concurrency.
- Practical systems engineering capability supported by implementation and testing evidence.
- Understanding of networking, storage, distributed systems, security, and isolation.
- Practical performance engineering experience supported by reproducible measurements.
- Demonstrated CPU and GPU programming capability within the approved curriculum scope.
- An integrated engineering project that satisfies correctness and performance requirements.
- A technical portfolio containing implementation, testing, measurement, documentation, and external review evidence.

Completion is determined by demonstrated competency and approved assessment outcomes, not by time spent or topics merely encountered.

---

17. Final Architectural Principle

Build the foundations. Understand the machine. Engineer the system. Measure the performance. Prove the result.

The programme progresses from understanding how software executes to building reliable systems and optimizing computational workloads. Every stage must produce evidence that can be inspected, tested, explained, and independently reviewed.
