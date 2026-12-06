# CI-project

# Night Shift – AI Infrastructure & Security

This repository contains the two phases of the individual Infrastructure Project.

## Phase 1 – Infrastructure design

The Phase 1 design is documented in [`phase-1/design.md`](phase-1/design.md).

It includes:

1. Objective, scope and assumptions.
2. Actions, roles and communication.
3. Architecture design and diagrams.
4. Infrastructure under different workloads.
5. Acceptance plan.

The synthetic datasets used for the design and acceptance cases are stored in `phase-1/synthetic-data/`.

## Phase 2 – Practical infrastructure lab

The practical lab is located in [`starter/`](starter/).

It contains the starter infrastructure files, configuration templates and the completed evidence worksheet.

The main evidence and results are documented in [`starter/EVIDENCE.md`](starter/EVIDENCE.md).

The worksheet covers:

- Starting Floci and connecting the local clients.
- Connecting Nginx to an internal Kubernetes Service.
- Configuring researcher access with Cognito.
- Publishing a new catalogue edition and restoring the previous version.
- Cleaning up the local environment.

## Repository structure

```text
night-shift/
├── README.md
├── phase-1/
│   ├── design.md
│   └── synthetic-data/
│       ├── 04-multi-5.json
│       └── 08-multi-100000.json
└── starter/
    ├── EVIDENCE.md
    ├── auth/
    ├── catalogue/
    ├── platform/
    ├── tasks/
    └── compose.yaml
```

## AI use
AI assistance and the student's review of AI-generated suggestions are documented in the relevant project documents.
