# OS Virtualization and Hypervisors

Virtualization lets multiple isolated environments run on the same physical machine. It is a foundation for cloud servers, local development environments, container platforms, and infrastructure operations.

## Main Models

| Model | Isolation level | Typical use |
|---|---|---|
| Bare metal | No virtualization layer. | Maximum performance, dedicated workloads. |
| Virtual machine | Full guest operating system on a hypervisor. | Strong isolation, cloud instances, mixed OS workloads. |
| Container | Process-level isolation using the host kernel. | Fast deployment, app packaging, repeatable environments. |

## Hypervisor Types

| Type | Description | Examples |
|---|---|---|
| Type 1 | Runs directly on hardware. | KVM, ESXi, Hyper-V in server mode. |
| Type 2 | Runs on top of a host operating system. | VirtualBox, VMware Workstation, desktop hypervisors. |

## Virtual Machines vs Containers

Virtual machines provide stronger isolation because each VM has its own guest OS. Containers are lighter because they share the host kernel and isolate processes with namespaces, cgroups, filesystems, and networking rules.

| Question | VM leaning | Container leaning |
|---|---|---|
| Need different kernels? | Yes | No |
| Need fast startup? | No | Yes |
| Need strong tenant isolation? | Yes | Sometimes |
| Need simple app packaging? | Sometimes | Yes |
| Need full OS control? | Yes | No |

## Practical Engineering Concerns

- CPU and memory allocation.
- Disk image size and snapshot strategy.
- Network mode, exposed ports, DNS, and firewall rules.
- Host kernel compatibility for containers.
- Backup and recovery.
- Observability across host and guest layers.

## Why It Matters

Virtualization knowledge helps when deploying applications, debugging container networking, choosing hosting models, setting up local development environments, and explaining the operational tradeoffs behind cloud infrastructure.
