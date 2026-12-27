# SYSTEM — safe lifecycle for AI project files

AI production jobs can share source files, references and generated intermediates. A simple age-based cleanup can remove something an active task still needs.

SYSTEM is a local workflow experiment in keeping project dependencies intact while marking reproducible scratch files as eligible for cleanup. It records tasks and resources, checks active consumers and verifies replacements before cleanup. Interrupted work has a recovery path.

## Approach

```mermaid
flowchart LR
    A["Task declares resource"] --> B[("Lifecycle registry")]
    B --> C{"Active consumer or missing replacement?"}
    C -->|Yes| D["Keep resource"]
    C -->|No| E{"Expected file identity verified?"}
    E -->|No| D
    E -->|Yes| F["Eligible for cleanup"]
    B --> G["Restore active work group"]
```

## Evidence and acceptance

The local implementation's guard and recovery logic was reviewed, along with the registry schema and test scenarios for interrupted work and native media jobs. The acceptance question is whether an action remains safe when dependencies change or a process stops unexpectedly — not simply whether a cleanup script reports success.

**Stack:** Python, SQLite, macOS launchd.

This is a design and QA case study based on the existing implementation. It does not distribute the storage manager or claim a fresh production-runtime test.
