# Repository Structure

> **Document control**
> - Document: `repository.md`
> - Status: `Gate 2 draft — not approved`
> - Version: `1.1-draft`
> - Owner: `Programme Lead`
> - Review date: `2026-12-22`
> - Approval record: `Gate 1 architecture approved; Gate 2 curriculum pending`

## 1. Purpose

This document is the map of the repository. It defines:

- what each directory and file is for;
- who owns each artifact;
- where to start depending on your role (learner, reviewer, maintainer);
- naming conventions for new files.

It does not replace `README.md` (programme entry point) or `docs/architecture.md` (technical baseline). Read `README.md` first; read this document second.

## 2. Repository tree

```text
systems-enginneering/
├── README.md                        Programme entry point and status
├── repository.md                    This document — repository map
├── CONTRIBUTING.md                  How to propose changes and open PRs
├── CHANGELOG.md                     Programme-level change history
├── LICENSE
├── .gitignore                       Excludes learners/ and build artefacts
├── .markdownlint.json               Markdown lint rules
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md     Required fields for doc changes
├── docs/
│   ├── architecture.md              Technical baseline (Gate 1 approved)
│   ├── curriculum.md                Programme map and block index
│   ├── hardware.md                  Capability baseline and procurement target
│   ├── adr/                         Architecture Decision Records
│   │   ├── README.md                ADR index and template guide
│   │   ├── 0001-record-architecture-decisions.md
│   │   ├── 0002-hardware-capability-baseline.md
│   │   └── 0003-assessment-independence.md
│   ├── gates/                       Stage-gate definitions and exit criteria
│   │   ├── README.md                Gate index and decision rules
│   │   ├── gate-0-readiness.md
│   │   ├── gate-2-exit-criteria.md
│   │   └── gate-9-capstone.md
│   ├── blocks/                      Per-block specifications
│   │   ├── README.md                Block index and prerequisite graph
│   │   ├── b0-readiness.md
│   │   ├── b1-computer-systems.md
│   │   ├── b2-memory-runtime.md
│   │   ├── b3-concurrency.md
│   │   ├── b4-multi-language.md
│   │   ├── b5-linux-networking.md
│   │   ├── b6-gpu-foundations.md
│   │   ├── b7a-distributed-systems.md
│   │   ├── b7b-observability-performance.md
│   │   ├── b8-ml-systems.md
│   │   └── b9-capstone.md
│   ├── assessment/                  Assessment templates and rules
│   │   ├── README.md                Assessment architecture overview
│   │   ├── rubric-template.md       Pass/fail rubric template
│   │   ├── criteria-matrix-template.md
│   │   └── review-decision-template.md
│   └── resources/                   Shared reference material
│       ├── README.md
│       ├── primary-reading.md       Pinned primary resources per block
│       └── toolchain-pins.md        Pinned toolchain versions
├── templates/                       Copyable templates
│   ├── block-template.md            New block scaffold
│   ├── gate-record-template.md      Gate decision record
│   └── capstone-proposal-template.md
└── learners/                        Private learner records (gitignored)
    └── .gitkeep
