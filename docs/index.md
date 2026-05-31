# Ashfiqur's Engineering Wiki

This wiki is a public technical notebook for project case studies, architecture decisions, and engineering capability notes. It is written to show not only what was built, but also how tradeoffs were made across product, backend, frontend, mobile, database, cloud, and operations work.

<div class="grid cards" markdown>

-   :material-rocket-launch-outline:{ .lg .middle } **Project Case Studies**

    ---

    End-to-end writeups for shipped and in-progress products, including architecture, constraints, implementation choices, and outcomes.

    [Read the Poysha case study](architecture/project-poysha.md)

-   :material-tools:{ .lg .middle } **Capability Map**

    ---

    A compact overview of the technical areas this wiki demonstrates, from full-stack delivery to infrastructure and reliability.

    [View capabilities](capabilities/index.md)

-   :material-file-document-edit-outline:{ .lg .middle } **Engineering Notes**

    ---

    Focused notes on architecture, concurrency, networking, virtualization, and memory behavior.

    [Browse architecture notes](architecture/clean-architecture.md)

</div>

## What This Wiki Is For

- Document real projects with enough technical detail for another engineer to understand the system.
- Capture reusable explanations of concepts that show practical engineering judgment.
- Make technical capabilities easy to scan for collaborators, clients, recruiters, and future maintainers.
- Keep project notes searchable and versionable instead of scattered across chats, docs, and private notes.

## Current Highlights

| Area | Evidence in this wiki |
|---|---|
| Full-stack product delivery | [Poysha offline-first finance platform](architecture/project-poysha.md) |
| Frontend and mobile distribution | PWA architecture, responsive UI, Android TWA packaging |
| Backend and data modeling | PHP API design, MariaDB schema, finance workflow persistence |
| Infrastructure fundamentals | Linux networking, virtualization, deployment tradeoffs |
| Architecture fundamentals | Clean boundaries, async systems, WebSocket flows, memory behavior |

## Reading Path

1. Start with the [Capability Map](capabilities/index.md) for a quick technical overview.
2. Read the [Poysha case study](architecture/project-poysha.md) for a full project example.
3. Use the topic notes when you want deeper explanations of specific engineering areas.
