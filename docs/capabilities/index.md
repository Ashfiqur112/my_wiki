# Capability Map

This page summarizes the engineering capabilities demonstrated across the wiki. Each capability should eventually link to one or more projects, notes, diagrams, or production lessons.

## Product Engineering

| Capability | What it means in practice | Evidence |
|---|---|---|
| Full-stack delivery | Turning a product idea into a usable web application with frontend, backend, database, deployment, and iteration loops. | [Poysha](../architecture/project-poysha.md) |
| Workflow design | Modeling user journeys such as transaction entry, budgeting, reports, and SMS-assisted imports. | [Poysha feature model](../architecture/project-poysha.md#key-features) |
| Offline-first UX | Designing core flows to keep working under weak or unstable connectivity. | [Poysha architecture](../architecture/project-poysha.md#engineering-decisions) |

## Backend and Data

| Capability | What it means in practice | Evidence |
|---|---|---|
| API design | Creating request boundaries for authentication, persistence, reporting, and synchronization. | [Poysha server layer](../architecture/project-poysha.md#server-layer) |
| Relational modeling | Structuring accounts, transactions, categories, budgets, and reports in MariaDB. | [Poysha technical highlights](../architecture/project-poysha.md#technical-highlights) |
| Business rules | Keeping finance operations consistent across client-side forms and backend persistence. | [Poysha role and contributions](../architecture/project-poysha.md#role-and-contributions) |

## Frontend and Mobile

| Capability | What it means in practice | Evidence |
|---|---|---|
| Responsive web UI | Building interfaces that work across desktop and mobile layouts. | [Poysha client layer](../architecture/project-poysha.md#client-layer) |
| Progressive Web Apps | Using service workers, installability, and local persistence to create app-like web experiences. | [Poysha PWA foundation](../architecture/project-poysha.md#engineering-decisions) |
| Android web distribution | Packaging a web product for Android through Trusted Web Activity. | [Poysha platform notes](../architecture/project-poysha.md#technical-highlights) |

## Systems and Infrastructure

| Capability | What it means in practice | Evidence |
|---|---|---|
| Linux networking | Understanding packet flow, sockets, ports, DNS, routing, firewalling, and service exposure. | [Linux networking stack](../cloud/linux-networking.md) |
| Virtualization | Choosing between virtual machines, containers, and bare-metal deployment based on isolation and operational needs. | [Virtualization notes](../cloud/virtualization.md) |
| Runtime behavior | Reasoning about memory leaks, resource lifetimes, and long-running process health. | [Memory management](../architecture/memory-management.md) |

## Architecture and Communication

| Capability | What it means in practice | Evidence |
|---|---|---|
| Clean boundaries | Separating domain logic, application workflows, infrastructure, and presentation concerns. | [Clean architecture boundaries](../architecture/clean-architecture.md) |
| Async systems | Understanding event loops, queues, backpressure, and non-blocking I/O. | [Async I/O](../concurrency/async-io.md) |
| Realtime communication | Designing WebSocket flows for connection lifecycle, authentication, broadcast, and recovery. | [WebSocket architecture](../concurrency/websockets.md) |

## How To Extend This Page

For every new project, add three kinds of evidence:

1. **Problem:** what the project was trying to solve.
2. **Technical decisions:** what architecture, stack, and tradeoffs were chosen.
3. **Outcome:** what worked, what changed, and what the project demonstrates.
