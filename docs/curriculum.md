Systems Engineering Programme — Curriculum

Document status: Proposed — Gate 2 Review
Version: 1.0
Programme target duration: 24 months
Expected completion window: 18–30 months
Core workload estimate: 835–1,120 hours
Planning contingency: 15% proposed, pending approval
Programme focus: Systems Engineering, with HPC and AI Infrastructure as secondary specializations.

---

1. Purpose

This document defines the curriculum, learning outcomes, practical requirements, assessment framework, and completion criteria for the Systems Engineering Programme.

The programme develops practical engineering competence in computer architecture, systems programming, operating systems, compilers, concurrency, infrastructure, high-performance computing, GPU programming, and AI infrastructure.

It is designed around progressive engineering practice rather than a collection of disconnected courses.

Learners will study fundamental concepts, implement systems, investigate failures, measure performance, document engineering decisions, and produce verifiable technical evidence.

The programme prioritizes:

- Strong computer science and systems foundations.
- Practical programming and systems implementation.
- Linux internals and infrastructure engineering.
- Memory management, concurrency, and performance analysis.
- Distributed systems and reliability.
- CPU and GPU architecture.
- High-performance computing and numerical computing.
- GPU programming and AI infrastructure.
- Open-source engineering and professional development.

Systems Engineering is the primary discipline. HPC and AI Infrastructure provide advanced specialization paths built on the systems foundation.

2. Programme Objectives

The programme aims to develop the ability to:

1. Understand computer architecture, memory hierarchies, processor execution, and operating-system fundamentals.
2. Write reliable low-level software using C, C++, and Rust.
3. Understand memory ownership, allocation, process isolation, and resource management.
4. Design and implement fundamental systems components.
5. Understand compiler construction and program execution.
6. Build concurrent and multithreaded systems.
7. Investigate Linux internals, networking, storage, and system security.
8. Design, deploy, and observe reliable infrastructure.
9. Analyze system performance through measurement and experimentation.
10. Understand parallel computing, numerical methods, and GPU architecture.
11. Develop and optimize GPU workloads using CUDA and Triton.
12. Understand the infrastructure requirements of modern AI workloads.
13. Produce reproducible engineering experiments and technical documentation.
14. Contribute meaningful improvements to open-source engineering projects.
15. Demonstrate engineering competence through independently reviewable work.

3. Expected Learning Outcomes

By programme completion, the learner should be able to:

3.1 Systems Programming

- Write and debug low-level programs.
- Work with memory allocation, pointers, data structures, and resource lifetimes.
- Understand system calls, process creation, and inter-process communication.
- Design safe interfaces around low-level operations.
- Diagnose memory corruption, undefined behavior, and resource leaks.

3.2 Operating Systems and Concurrency

- Explain process and thread execution.
- Understand scheduling, synchronization, and virtual memory.
- Implement thread-safe data structures.
- Diagnose race conditions, deadlocks, and contention.
- Investigate operating-system behavior using appropriate observability tools.

3.3 Compiler and Runtime Fundamentals

- Understand lexical analysis, parsing, semantic analysis, and code generation.
- Implement a bounded expression compiler.
- Understand integer representation, overflow, and arithmetic semantics.
- Inspect compiler output and diagnose execution behavior.
- Understand the relationship between source code, intermediate representations, and machine execution.

3.4 Infrastructure Engineering

- Configure and operate Linux systems.
- Understand networking, storage, virtualization, and isolation.
- Build reliable infrastructure workflows.
- Apply security, observability, and operational engineering principles.
- Investigate failures using logs, metrics, traces, and system-level tools.

3.5 HPC and GPU Engineering

- Understand CPU and GPU execution models.
- Analyze memory bandwidth, computational throughput, and parallelism.
- Implement numerical workloads.
- Develop basic CUDA and Triton programs.
- Measure and optimize GPU performance.
- Understand the infrastructure requirements of AI workloads.

3.6 Professional Engineering

- Produce maintainable and testable software.
- Write technical documentation and engineering proposals.
- Use version control and collaborative development workflows.
- Conduct performance investigations.
- Contribute to existing open-source projects.
- Present engineering decisions supported by reproducible evidence.

4. Programme Structure

The curriculum contains nine sequential blocks.

Block| Subject| Estimated hours
1| Computer Architecture and C| 65–85
2| Systems Programming and Compiler Fundamentals| 90–120
3| Operating Systems and Concurrency| 80–110
4| C++, Rust, and Python Fundamentals| 95–135
5| Systems Engineering Specialization| 120–160
6| HPC and GPU Foundations| 75–100
7| Advanced Systems Engineering| 110–150
8| Advanced HPC and AI Infrastructure| 80–110
9| Integrated Engineering Capstone| 120–150
| Total core workload| 835–1,120

The blocks establish progressive competency. They are not independent courses that can be completed without regard to prerequisite knowledge.

Existing project work may satisfy selected requirements when the work produces sufficient evidence and passes the programme's assessment criteria.

5. Programme Duration and Workload

5.1 Target Duration

The programme adopts:

- Target duration: 24 months.
- Expected completion window: 18–30 months.
- Extension: Permitted beyond 30 months when required to meet competency and assessment standards.

The 24-month target is a planning objective, not a guaranteed completion deadline.

The programme prioritizes demonstrated competence over calendar completion.

5.2 Weekly Commitment

The expected weekly commitment is 10–15 hours.

This includes qualifying work on existing engineering projects, provided that the work directly contributes to curriculum outcomes and produces assessable evidence.

Time spent on unrelated project activities does not automatically count toward programme workload.

5.3 Workload Estimate

The current core workload estimate is 835–1,120 hours.

A 15% contingency allowance has been proposed to account for:

- Debugging and investigation.
- Integration difficulties.
- Assessment preparation.
- Remediation and rework.
- Reproducibility and documentation.
- Unanticipated technical complexity.

If approved, the resulting planning estimate will be approximately 960–1,290 hours.

Weekly commitment| Estimated completion
10 hours| 22–30 months
12.5 hours| 18–24 months
15 hours| 15–20 months

These estimates are planning ranges, not completion guarantees.

The programme must not reduce technical requirements simply to meet the target duration.

6. Curriculum Blocks

Block 1 — Computer Architecture and C

Estimated workload: 65–85 hours

Objectives

Establish a foundation in computer architecture, low-level programming, memory representation, and program execution.

Topics

- Binary and hexadecimal representation.
- Integer and floating-point representation.
- CPU architecture and instruction execution.
- Registers, caches, and memory hierarchy.
- Stack and heap memory.
- Pointers and memory addresses.
- Arrays, structures, and data layout.
- C compilation and linking.
- Undefined behavior and common memory errors.
- Basic debugging and program inspection.
- Introduction to assembly language.
- Introduction to compiler output and disassembly.

Practical Work

- Implement fundamental C programs.
- Investigate memory layout.
- Inspect compiled programs.
- Examine stack and heap behavior.
- Use a debugger to investigate execution.
- Compare source code with generated machine instructions.

Required Deliverable

A documented C systems-programming project demonstrating:

- Correct memory handling.
- Appropriate data structures.
- Compilation and linking.
- Debugging and testing.
- An explanation of relevant architectural behavior.

Assessment Evidence

- Source code.
- Automated tests.
- Build instructions.
- Technical documentation.
- A short engineering report explaining memory and execution behavior.

Block 2 — Systems Programming and Compiler Fundamentals

Estimated workload: 90–120 hours

Objectives

Develop practical knowledge of memory management, systems interfaces, and fundamental compiler construction.

Topics

- Dynamic memory allocation.
- Memory ownership and resource lifetimes.
- Alignment and allocation boundaries.
- Data structures and memory efficiency.
- System calls and process interaction.
- File descriptors and basic I/O.
- Lexical analysis.
- Parsing and expression evaluation.
- Abstract syntax trees.
- Semantic validation.
- Integer arithmetic semantics.
- Compiler output and execution.

Practical Work A: Custom Allocator

Implement a bounded custom memory allocator.

The implementation should demonstrate:

- Allocation and deallocation.
- Alignment requirements.
- Free-list or equivalent allocation strategy.
- Block splitting and coalescing where applicable.
- Allocation boundary validation.
- Handling of invalid allocation requests.
- Tests for fragmentation and reuse.
- Investigation of memory corruption.

Use sanitizers where supported. Custom allocator metadata and boundaries must receive appropriate validation; AddressSanitizer does not automatically understand every custom allocation boundary. Explicit poisoning and unpoisoning or equivalent allocator-specific checks may be necessary.

Practical Work B: Expression Compiler

Implement a small expression compiler with a deliberately bounded language.

The minimum scope is:

- Integer literals.
- Parenthesized expressions.
- Unary arithmetic operators.
- Addition, subtraction, multiplication, and division.
- Operator precedence and associativity.
- Syntax and semantic diagnostics.
- Signed 64-bit integer evaluation.
- A documented output or execution strategy.

The compiler must detect invalid operations and produce controlled diagnostics.

In particular:

- Division by zero must be rejected.
- Signed overflow must be handled according to explicitly defined language semantics.
- "INT64_MIN / -1" and "INT64_MIN % -1" must not invoke undefined behavior or produce uncontrolled failures.
- Constant folding must apply the same arithmetic checks as runtime evaluation.
- Generated code must preserve the defined arithmetic semantics.

This project is an educational expression compiler, not a general-purpose programming language.

Required Deliverables

1. Custom allocator implementation.
2. Expression compiler implementation.
3. Tests and technical documentation.
4. Compiler design notes.
5. Memory allocation investigation report.

Assessment Evidence

- Reproducible builds.
- Automated correctness tests.
- Boundary and invalid-input tests.
- Memory-safety investigation.
- Compiler diagnostics.
- Design explanation.

Block 3 — Operating Systems and Concurrency

Estimated workload: 80–110 hours

Objectives

Understand operating-system execution models and develop practical concurrency engineering skills.

Topics

- Processes and threads.
- Scheduling and context switching.
- Virtual memory.
- System calls.
- Process synchronization.
- Mutexes and condition variables.
- Atomic operations.
- Race conditions.
- Deadlocks and starvation.
- Inter-process communication.
- Signals and process lifecycle.
- File descriptors and resource management.
- Linux process inspection.

Required Practical Project: Bounded MPMC Queue

Implement a bounded, thread-safe multiple-producer multiple-consumer queue using POSIX threads.

The implementation must demonstrate:

- Multiple producers and consumers.
- Correct synchronization.
- Bounded capacity.
- Blocking or well-defined full/empty behavior.
- Graceful shutdown.
- Resource cleanup.
- Correctness under concurrent execution.

The initial implementation may use POSIX mutexes and condition variables. Lock-free behavior is not a requirement.

Required Deliverables

- Queue implementation.
- Concurrency test suite.
- Stress-test harness.
- Documentation of synchronization decisions.
- Investigation of at least one concurrency failure or design hazard.

Assessment Evidence

- Correctness tests.
- Stress-test results.
- Thread-safety analysis.
- Deadlock and race-condition discussion.
- Reproducible build instructions.

Block 4 — C++, Rust, and Python Fundamentals

Estimated workload: 95–135 hours

Objectives

Develop proficiency in the major languages used throughout the programme.

C, C++, and Rust provide systems implementation foundations. Python provides an assessed engineering language for automation, numerical computing, experimentation, and AI infrastructure.

Part A: C++

Topics:

- Object-oriented and generic programming.
- RAII.
- Resource ownership.
- Smart pointers.
- Move semantics.
- Templates.
- Standard library containers.
- Error handling.
- Performance considerations.
- Interoperability with C.

Part B: Rust

Topics:

- Ownership and borrowing.
- Lifetimes.
- Structs and enums.
- Traits and generics.
- Error handling.
- Collections.
- Concurrency safety.
- Memory safety.
- C interoperability.
- Practical systems-programming patterns.

Rust follows the established C and memory-management foundation. It should be introduced through practical project needs rather than treated as an isolated language exercise.

Part C: Python

Python is an assessed foundation language.

Topics:

- Core syntax and data structures.
- Functions and modules.
- Type annotations.
- Exception handling.
- File and data processing.
- Virtual environments.
- Dependency and project management.
- Automated testing.
- Static analysis and type checking.
- Numerical computing fundamentals.
- Experiment automation.
- Benchmarking and result collection.

The project must use a declared Python version and reproducible dependency configuration.

The toolchain should include:

- Python 3.
- Virtual environments.
- "pyproject.toml".
- "pytest".
- Ruff.
- Mypy or an equivalent static type checker.
- NumPy.

Required Deliverable: Benchmark and Experiment Runner

Build a Python tool that can:

- Execute predefined experiments.
- Record configuration and environment information.
- Capture execution time and relevant measurements.
- Run repeated experiments.
- Calculate summary statistics.
- Export machine-readable results.
- Produce reproducible experiment reports.

Required Assessment Evidence

- C++ implementation or project contribution.
- Rust implementation or project contribution.
- Python benchmark and experiment runner.
- Automated tests.
- Type-checking and linting results.
- Documentation of language-specific engineering decisions.

Python must not replace C implementations required for the allocator, compiler, or concurrency projects.

Block 5 — Systems Engineering Specialization

Estimated workload: 120–160 hours

Objectives

Develop the practical ability to design, operate, and investigate production-oriented systems.

Topics

Linux Internals

- Linux architecture.
- Processes and scheduling.
- Virtual memory.
- Kernel and userspace boundaries.
- System calls.
- Linux namespaces.
- Control groups.
- Permissions and capabilities.
- Kernel interfaces and observability.

Networking

- TCP/IP fundamentals.
- DNS.
- Routing.
- Socket programming.
- HTTP and transport behavior.
- Network diagnostics.
- Reverse proxies.
- Connection management.
- Network performance.

Storage

- Filesystems.
- Block devices.
- Buffering and caching.
- Storage performance.
- Durability and consistency.
- Backup and recovery.
- Data integrity.

Isolation and Security

- Process isolation.
- Containers.
- Namespaces and cgroups.
- Capabilities.
- Resource limits.
- Least privilege.
- Security boundaries.
- Threat modeling.

Reliability and Observability

- Logs, metrics, and traces.
- Service health.
- Failure detection.
- Resource monitoring.
- Incident investigation.
- Recovery procedures.
- Reliability engineering principles.

Practical Work

Use existing engineering repositories where they provide relevant implementation and evidence.

Potential areas include:

- Process and environment management.
- System installation and deployment.
- Configuration management.
- Isolation and resource management.
- Storage and recovery.
- Networking and service integration.
- Observability and reliability.

Existing projects must be evaluated against explicit competency requirements. Their existence alone does not establish that a competency has been demonstrated.

Required Deliverables

A documented systems-engineering implementation or substantial improvement to an existing project.

The work must include:

- Architecture or design documentation.
- Implementation.
- Automated tests.
- Failure handling.
- Operational documentation.
- Reproducible validation.

Block 6 — HPC and GPU Foundations

Estimated workload: 75–100 hours

Objectives

Understand parallel computing, numerical workloads, and the hardware architecture underlying HPC and GPU execution.

Topics

CPU Architecture and Performance

- Instruction-level parallelism.
- SIMD.
- Cache behavior.
- Memory bandwidth.
- Branch prediction.
- CPU performance counters.
- Parallel execution.

Numerical Computing

- Floating-point representation.
- Precision and numerical error.
- Vector and matrix operations.
- Numerical stability.
- Data layout.
- Computational complexity.

Parallel Computing

- Data parallelism.
- Task parallelism.
- Shared-memory parallelism.
- Parallel decomposition.
- Synchronization and communication costs.

GPU Architecture

- GPU execution model.
- Streaming multiprocessors.
- Threads, blocks, and grids.
- Memory hierarchy.
- Global and shared memory.
- Host-device communication.
- Occupancy and resource constraints.

CUDA Introduction

- CUDA development environment.
- Kernel execution.
- Memory allocation and transfer.
- Thread indexing.
- Basic parallel algorithms.
- GPU correctness and debugging.

Practical Work

Implement and compare CPU and GPU versions of selected numerical workloads.

Investigate:

- Execution time.
- Data transfer overhead.
- Memory access patterns.
- Parallel scalability.
- Numerical correctness.
- Hardware utilization.

Required Deliverables

- CPU numerical implementation.
- Initial CUDA implementation.
- Reproducible benchmark.
- Performance comparison.
- GPU architecture investigation report.

Block 7 — Advanced Systems Engineering

Estimated workload: 110–150 hours

Objectives

Develop deeper systems engineering competence through distributed systems, kernel observability, and performance engineering.

Topics

Distributed Systems

- Distributed communication.
- Failure models.
- Consistency.
- Replication.
- Leader election.
- Consensus.
- Fault tolerance.
- Network partitions.
- Timeouts and retries.

Consensus

Study the Raft consensus algorithm, including:

- Leader election.
- Log replication.
- Safety properties.
- Failure handling.
- Membership considerations.

Kernel Observability

- Linux tracing.
- Performance counters.
- eBPF fundamentals.
- Kernel event investigation.
- System call analysis.
- Resource and latency profiling.

Performance Engineering

- Profiling.
- Benchmark design.
- CPU and memory analysis.
- Lock contention.
- Latency and throughput.
- Regression detection.
- Optimization validation.

Practical Work

Implement or extend a bounded distributed-systems component demonstrating selected Raft concepts.

Conduct a kernel or system-level observability investigation using suitable Linux tools.

Complete a performance investigation that identifies a measurable bottleneck and validates an improvement.

Required Deliverables

- Distributed-systems implementation or documented experimental prototype.
- Tests for normal and failure scenarios.
- Kernel observability investigation.
- Performance report.
- Reproducible measurement procedures.

Block 8 — Advanced HPC and AI Infrastructure

Estimated workload: 80–110 hours

Objectives

Apply systems and parallel-computing knowledge to GPU optimization and AI infrastructure workloads.

Topics

Advanced CUDA

- Kernel optimization.
- Memory coalescing.
- Shared-memory utilization.
- Occupancy.
- Synchronization.
- Kernel launch overhead.
- Data transfer optimization.

Triton

- Triton programming model.
- Kernel construction.
- Tiling.
- Memory access.
- Program IDs.
- Kernel optimization.
- CUDA and Triton comparisons.

Performance Analysis

- Roofline model.
- Arithmetic intensity.
- Compute-bound workloads.
- Memory-bound workloads.
- Bandwidth utilization.
- Throughput.
- Kernel-level profiling.

AI Infrastructure

- Model inference fundamentals.
- Tensor operations.
- GPU memory requirements.
- Batching.
- Throughput and latency.
- Inference performance.
- Resource utilization.
- Deployment considerations.

Required Practical Project: Matrix Multiplication and Roofline Analysis

Implement a matrix multiplication workload with:

- A CPU baseline.
- A straightforward GPU implementation.
- An optimized GPU implementation.
- A Triton implementation where applicable.

The investigation must:

1. Define matrix dimensions and data types.
2. Establish expected arithmetic operations.
3. Estimate memory traffic and arithmetic intensity.
4. Identify relevant hardware performance limits.
5. Measure execution time and throughput.
6. Compare measured performance with theoretical bounds.
7. Explain discrepancies.
8. Document optimization decisions.

Numerical tolerances must be declared before performance experiments. Correctness must be established independently of speed.

Required Practical Project: Inference Experiment

Run a reproducible inference experiment and record:

- Model and execution configuration.
- Hardware and software environment.
- Precision and memory requirements.
- Latency.
- Throughput.
- GPU memory consumption.
- Relevant resource utilization.

Required Deliverables

- CUDA implementation.
- Triton implementation.
- Roofline analysis.
- Reproducible benchmark results.
- Inference experiment report.

Block 9 — Integrated Engineering Capstone

Estimated workload: 120–150 hours

Objectives

Demonstrate the ability to combine systems engineering, infrastructure, performance, and advanced technical knowledge in a substantial engineering project.

The capstone must address a meaningful engineering problem and demonstrate measurable technical outcomes.

Project Requirements

The project must:

- Address a clearly defined engineering problem.
- Have a documented architecture.
- Identify relevant requirements and constraints.
- Include a working implementation.
- Include automated tests.
- Demonstrate reliability and failure handling.
- Include measurable performance objectives where applicable.
- Provide reproducible validation.
- Include security and operational considerations.
- Have a public technical artifact suitable for independent review.

Proposal Requirements

Before implementation begins, submit a capstone proposal containing:

1. Problem statement.
2. Motivation and engineering significance.
3. Scope and exclusions.
4. Architecture and design.
5. Technology choices.
6. Functional requirements.
7. Non-functional requirements.
8. Performance objectives and measurement methodology.
9. Testing and validation strategy.
10. Risks and limitations.
11. Expected deliverables.
12. Completion criteria.

Performance objectives and acceptance thresholds must be defined before implementation and evaluation.

Final Deliverables

- Source code.
- Architecture and design documentation.
- Automated tests.
- Build and deployment instructions.
- Performance and reliability reports.
- Reproducibility instructions.
- Engineering decision records within the project where appropriate.
- Final technical report.
- Public demonstration or equivalent reviewable artifact.

The capstone must receive independent review before programme completion.

7. Language and Toolchain Policy

The programme uses multiple languages according to their engineering responsibilities.

Language| Primary role
C| Low-level programming, memory management, systems interfaces
C++| Resource management, abstractions, performance-oriented programming
Rust| Memory-safe systems programming and reliable systems components
Python| Automation, testing, numerical computing, experimentation, AI infrastructure
Assembly| Architecture and machine-level understanding
CUDA| GPU programming and optimization
Triton| GPU kernel development and experimentation

Language selection must follow the problem being solved.

The programme does not require every project to use every language.

C remains essential for the low-level allocator, expression compiler, and concurrency foundations. Rust builds on the learner's understanding of memory and systems behavior. Python is assessed independently and supports later experimentation.

8. Hardware and GPU Resource Policy

The programme uses the hardware requirements maintained in the repository's root-level "hardware.md".

See "Hardware Requirements" (../hardware.md).

8.1 Local GPU Strategy

A compatible local NVIDIA GPU is the preferred environment for:

- CUDA fundamentals.
- GPU architecture experiments.
- Small and medium GPU workloads.
- Triton development.
- Local benchmarking.
- GPU memory investigation.

The approved procurement baseline specifies an NVIDIA RTX 4060 Laptop GPU with 8 GB VRAM.

The curriculum must not assume that the learner already owns this hardware. Exercises should provide CPU alternatives where possible and allow suitable cloud environments for workloads that exceed local capacity.

8.2 Cloud GPU Strategy

Cloud GPUs are supplementary resources for:

- Workloads exceeding local VRAM.
- Multi-GPU experiments.
- Hardware architecture comparisons.
- Larger inference experiments.
- Experiments unavailable on the local device.

Cloud usage must follow explicit cost controls.

No paid cloud GPU resource may be provisioned or used without prior budget authorization.

8.3 Reproducibility

Every significant GPU experiment must record:

- GPU model.
- GPU memory capacity.
- CPU model.
- System memory.
- Operating system.
- Driver and CUDA versions.
- Framework and library versions.
- Workload dimensions.
- Data types and precision.
- Measurement methodology.
- Execution results.

CPU implementations must remain available for essential algorithmic learning objectives when GPU hardware is unavailable.

9. Assessment and Competency Verification

Assessment is based on demonstrated engineering ability, not course attendance or time spent.

Every block must produce reviewable evidence.

9.1 Assessment Components

Each block is assessed using:

1. Conceptual understanding.
2. Implementation correctness.
3. Code quality and maintainability.
4. Automated testing.
5. Technical documentation.
6. Debugging and investigation.
7. Reproducibility.
8. Engineering reasoning.
9. Independent review.

9.2 Required Evidence

Depending on the block, evidence may include:

- Source code.
- Build instructions.
- Automated tests.
- Test results.
- Design documentation.
- Benchmark results.
- Profiling data.
- Architecture diagrams.
- Failure investigations.
- Technical reports.
- Public repository artifacts.

9.3 Objective Acceptance Criteria

Acceptance criteria must be written before assessment.

A block cannot pass solely because the implementation appears to work.

Its acceptance criteria must include:

- Required functional behavior.
- Expected boundary behavior.
- Failure and error handling.
- Relevant automated tests.
- Documentation requirements.
- Reproducibility requirements.
- Technical explanation requirements.

The assessor must evaluate the submitted evidence against those criteria.

9.4 Competency Levels

Level| Description
Not demonstrated| Insufficient evidence or incomplete understanding.
Developing| Partial implementation or understanding; significant gaps remain.
Competent| Meets the defined requirements with sufficient evidence.
Advanced| Demonstrates strong engineering judgment, depth, and independent problem-solving.

The minimum passing level is Competent.

10. Baseline Assessment and Entry Procedure

The learner's existing engineering experience must be considered without weakening programme standards.

A baseline assessment should establish current competence in:

- Programming fundamentals.
- C and memory management.
- Data structures and algorithms.
- Computer architecture.
- Operating systems.
- Linux administration.
- Networking.
- Concurrency.
- Software testing.
- Version control.
- Technical documentation.
- Numerical computing.

Existing projects may demonstrate prior competence.

However, prior experience alone is not sufficient. Evidence must be inspected and mapped to the relevant competency requirements.

A learner may receive recognition for demonstrated competence and may shorten or skip selected learning activities when the required outcomes are already verified.

A baseline assessment does not automatically waive a block's required evidence or independent assessment.

The formal assessment instrument and entry-point procedure remain Gate 2 acceptance items until their criteria are approved.

11. Existing Project Integration

The programme follows an existing-project-first approach.

Before creating a new exercise, determine whether an existing engineering repository can provide the required implementation, testing, investigation, or documentation experience.

Potential project sources include:

Competency| Candidate project| Assessment consideration
Systems programming| Engineer OS| Inspect implementation, memory behavior, and systems interfaces.
Environment integration| Envo| Assess compiler and integration concepts without treating it as a low-level language compiler.
Linux deployment| Arch-Hyprland| Assess system installation, dependencies, deployment, and integration.
User configuration| archdotfiles| Assess configuration ownership and deployment boundaries where relevant.
Shell and process integration| shell-config| Assess cross-shell behavior and process integration.
PowerShell automation| powershell-profile| Assess automation, testing, and cross-platform behavior.

These are candidate evidence sources, not automatic competency claims.

Each repository must be inspected before its implementation or tests are accepted as programme evidence.

11.1 Evidence Mapping

For every accepted project contribution, record:

- Repository and relevant source location.
- Competency demonstrated.
- Implementation or investigation performed.
- Tests and validation.
- Learner's contribution.
- Assessment criteria satisfied.
- Remaining gaps.

Existing work may count toward programme workload when it directly satisfies curriculum requirements.

Unrelated project maintenance, cosmetic changes, and routine administration do not automatically qualify.

11.2 Independent Exercises

Create a separate exercise when:

- No existing project provides the required experience.
- Existing implementation does not meet the learning objective.
- A focused experiment is needed to isolate a concept.
- Independent assessment requires a controlled implementation.

12. External Assessment and Review

Independent review is required at every curriculum block.

The purpose is to ensure that technical outcomes are evaluated objectively and that progression reflects demonstrated competence.

12.1 Reviewer Responsibilities

The reviewer should evaluate:

- Technical correctness.
- Design decisions.
- Test coverage and quality.
- Failure handling.
- Performance evidence where applicable.
- Documentation.
- Reproducibility.
- Engineering reasoning.

The reviewer must not rely solely on a successful build or passing test suite.

12.2 Review Package

Each review package should include:

- Block objectives.
- Acceptance criteria.
- Source code or project references.
- Test results.
- Documentation.
- Engineering evidence.
- Known limitations.
- Learner's explanation of the implementation.

12.3 Proposed 14-Day Review Rule

The proposed policy is:

1. The reviewer receives a complete assessment package.
2. The reviewer has 14 calendar days to provide a decision.
3. If no decision is received, the learner may provisionally begin the next block.
4. Provisional progression does not mean the previous block passed.
5. The outstanding assessment must be resolved before another subsequent block begins.
6. Programme completion is blocked until all external assessments are closed.
7. A failed assessment requires remediation and reassessment.

This rule is a proposal pending formal approval.

13. Development and Testing Standards

All programme implementations must follow disciplined engineering practices.

13.1 Version Control

- Use Git for source control.
- Maintain meaningful commit history.
- Use descriptive commit messages.
- Document significant design changes.
- Keep project instructions reproducible.

13.2 Code Quality

- Use consistent formatting.
- Apply static analysis where appropriate.
- Address compiler warnings.
- Avoid unexplained unsafe behavior.
- Document non-obvious implementation decisions.
- Keep interfaces and responsibilities clear.

13.3 Testing

Testing must include the relevant categories for each project:

- Unit tests.
- Integration tests.
- Boundary tests.
- Invalid-input tests.
- Failure-path tests.
- Concurrency stress tests.
- Regression tests.
- Performance tests where required.

13.4 Reproducibility

Every project must document:

- Required tools and versions.
- Dependencies.
- Build commands.
- Test commands.
- Execution instructions.
- Known limitations.

A reviewer must be able to reproduce the relevant results using the supplied instructions and environment requirements.

14. Performance and Experimentation Standards

Performance claims must be supported by measurements.

14.1 Benchmarking

A benchmark must document:

- Hardware and software environment.
- Workload and input dimensions.
- Measurement method.
- Warm-up procedure where relevant.
- Number of repetitions.
- Statistical summary.
- Known measurement limitations.

14.2 Correctness Before Optimization

An optimization must preserve the required behavior.

For numerical workloads, define acceptable numerical error before running performance comparisons.

For concurrent systems, validate correctness before interpreting throughput or latency.

14.3 Performance Reports

A performance report must include:

1. Problem statement.
2. Baseline implementation.
3. Measurement methodology.
4. Experimental environment.
5. Results.
6. Analysis.
7. Optimization decisions.
8. Limitations.
9. Reproduction instructions.

Performance improvements must be supported by repeatable measurements rather than isolated timing results.

15. Open-Source Contributions and Portfolio

The programme should produce a public and inspectable engineering portfolio.

Each foundation block must produce a technical artifact suitable for review.

Artifacts may include:

- Implementations.
- Tests.
- Technical documentation.
- Architecture investigations.
- Benchmark reports.
- Reproducible experiments.
- Engineering proposals.
- Open-source contributions.

At least one substantive accepted upstream contribution to a systems-related open-source project is proposed as a programme completion requirement.

A substantive contribution should improve functionality, reliability, correctness, performance, security, testing, or documentation in a technically meaningful way.

The contribution must be accepted by the upstream maintainers. A trivial formatting-only change does not satisfy this requirement.

The precise contribution floor remains subject to Gate 2 approval.

16. Integrated Capstone Acceptance

The capstone is the final demonstration of integrated engineering competence.

16.1 Acceptance Dimensions

The capstone must be evaluated against:

Dimension| Required evidence
Problem definition| Clear problem statement and scope.
Architecture| Documented design and justified decisions.
Implementation| Working, maintainable implementation.
Correctness| Automated tests and validation.
Reliability| Failure handling and operational considerations.
Security| Relevant security analysis and controls.
Performance| Measurable objectives and results where applicable.
Reproducibility| Instructions and environment requirements.
Documentation| Complete technical documentation.
Independent review| External assessment and feedback.

16.2 Acceptance Thresholds

The capstone proposal must define measurable acceptance thresholds before implementation begins.

These thresholds must be specific to the engineering problem.

Examples include:

- Correctness requirements.
- Throughput or latency objectives.
- Resource consumption limits.
- Recovery behavior.
- Availability or reliability objectives.
- Numerical accuracy requirements.

The final rubric and project-specific thresholds must be approved before capstone implementation.

17. Programme Progression and Completion

Progression requires demonstrated competency and sufficient assessment evidence.

A learner may proceed when:

- Required block deliverables are complete.
- Acceptance criteria are satisfied.
- Required evidence is available.
- Assessment results are recorded.
- Outstanding review conditions are handled according to the approved review policy.

17.1 Remediation

When a block does not meet its acceptance criteria:

1. Record the failed criteria.
2. Identify the technical gaps.
3. Define corrective work.
4. Complete remediation.
5. Submit updated evidence.
6. Obtain reassessment.

A failed assessment does not automatically require repeating all work in the block. Reassessment should focus on the demonstrated gaps while preserving the required competency standard.

17.2 Programme Completion

Programme completion requires:

- All nine blocks completed.
- All required competencies demonstrated.
- All mandatory deliverables accepted.
- All external assessments resolved.
- Capstone accepted.
- Required open-source contribution completed, if approved as mandatory.
- Technical portfolio complete.
- Final programme review completed.

The programme is complete when its competency requirements are satisfied, not merely when the target duration has elapsed.

18. Programme Decisions and Decision History

This section consolidates programme-level decisions previously considered for ADR-001. No separate ADR-001 file is required.

18.1 Python as an Assessed Language

Status: Proposed for formal Gate 2 acceptance

Python is an assessed foundation language in Block 4.

Its assessed role includes automation, testing, numerical computing, benchmarking, experiment management, and AI infrastructure workflows.

This supersedes the earlier architecture description of Python as only a supporting language once the curriculum decision is formally accepted.

18.2 Programme Duration

Status: Approved

The programme adopts:

- 24-month target duration.
- 18–30-month expected completion window.
- Extensions beyond 30 months when required to satisfy competency and assessment requirements.

The 24-month target is a planning objective, not a guaranteed completion deadline.

18.3 Workload and Contingency

Status: Core estimate proposed; contingency pending approval

The revised core curriculum estimate is 835–1,120 hours.

A 15% contingency allowance is proposed, resulting in approximately 960–1,290 total planning hours.

The contingency must remain distinguishable from actual curriculum instruction and assessment hours.

18.4 External Review

Status: Independent review required; 14-day progression rule proposed

Every block requires independent external assessment.

The 14-calendar-day provisional progression policy remains subject to approval.

18.5 Hardware Ownership and Cloud Spending

Status: Hardware baseline approved; cloud spending authorization remains separate

The hardware procurement requirements are maintained in the root-level "hardware.md".

The preferred strategy is local GPU development supplemented by cloud GPU resources when technically necessary.

No paid cloud GPU usage is authorized by this curriculum alone. A budget and provider must receive explicit approval before expenditure.

18.6 Document Ownership

The repository maintains the following documentation structure:

README.md
hardware.md
docs/
├── architecture.md
└── curriculum.md

"docs/curriculum.md" is the single source of truth for curriculum structure, workload, assessment requirements, programme progression, and programme-level curriculum decisions.

"hardware.md" remains the source of truth for hardware procurement requirements.

"docs/architecture.md" remains the source of truth for programme architecture.

The README provides the programme overview and navigation.

No separate "ADR-001.md" is required.

19. Gate 2 Decision Register

The following items must be resolved before the curriculum becomes an approved baseline.

ID| Decision| Current position
B1| Baseline assessment instrument| Competency areas defined; formal instrument and scoring criteria require acceptance.
B2| Entry-point procedure| Prior evidence may qualify; formal evidence and exemption rules require acceptance.
B3| Capstone acceptance| Evaluation dimensions defined; measurable project-specific thresholds and final rubric require acceptance.
B4| Project-to-competency mapping| Candidate repositories identified; source and test inspection required before evidence is accepted.
B5| Compiler scope| Bounded signed 64-bit expression compiler defined; arithmetic semantics and acceptance tests require approval.
B6| Concurrency deliverable| Bounded POSIX-thread MPMC queue defined; detailed correctness and stress-test criteria require approval.
B7| Roofline analysis| Matrix multiplication workload defined; arithmetic-intensity assumptions and measurement criteria require approval.
B8| Workload estimate| Revised core estimate of 835–1,120 hours; contingency and total planning baseline require approval.
B9| External assessment| Independent review required for every block; reviewer selection and review process require acceptance.
B10| Open-source contribution| One substantive accepted upstream systems-related contribution proposed as the minimum.
B11| Cloud GPU guardrails| Local-first and cloud-supplementary policy defined; provider, budget, and spending controls require approval.
B12| Decision governance| Programme decisions consolidated in this curriculum; no separate ADR template or ADR-001 file required.

19.1 Gate 2 Acceptance Conditions

Gate 2 is complete only when:

- B1–B12 have explicit dispositions.
- Required assessment criteria are documented.
- Workload and duration are internally consistent.
- Existing project evidence has been inspected where claimed.
- Hardware and GPU resource policies are consistent with "hardware.md".
- External assessment requirements are operationally defined.
- Capstone acceptance requirements are measurable.
- The curriculum has passed documentation and technical review.

19.2 Employment and Industry Alignment

The curriculum must be reviewed against current job postings for relevant roles, including:

- Systems Software Engineer.
- Linux Systems Engineer.
- Systems Infrastructure Engineer.
- Platform Engineer.
- Performance Engineer.
- HPC Engineer.
- GPU Software Engineer.
- AI Infrastructure Engineer.

The review should identify recurring technical requirements, tools, languages, and engineering responsibilities.

Job-posting analysis must inform curriculum prioritization without allowing short-term hiring trends to replace foundational systems knowledge.

Record the review date, source postings, recurring requirements, curriculum coverage, and identified gaps before closing Gate 2.

20. Final Programme Principle

The programme is designed to develop engineers who can understand, build, investigate, optimize, and operate complex systems.

Progression is based on demonstrated competence.

Existing projects are preferred where they provide suitable engineering evidence. Independent exercises fill genuine gaps.

Every major implementation must be testable, documented, and reproducible.

Performance claims must be measured. Technical decisions must be justified. External assessment must verify the quality of the work.

The programme's objective is not simply to complete nine blocks. It is to develop the engineering judgment and practical capability required to build reliable systems and advanced computing infrastructure.

Understand the system. Build the system. Measure the system. Prove the result.
