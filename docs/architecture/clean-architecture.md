# Clean Architecture Boundaries

Clean architecture is a way to keep business rules independent from frameworks, databases, user interfaces, and deployment details. The main goal is not to create more folders; the goal is to make the most important rules easy to test, reuse, and change.

## Boundary Model

```text
UI / Delivery
    -> Application Use Cases
        -> Domain Model and Rules
    -> Infrastructure Adapters
```

The dependency direction should point inward. Outer layers can know about inner layers, but domain rules should not depend on controllers, databases, HTTP clients, or UI code.

## Layer Responsibilities

| Layer | Responsibility | Should avoid |
|---|---|---|
| Domain | Core entities, invariants, calculations, and business rules. | HTTP requests, SQL queries, framework state. |
| Application | Use cases, orchestration, transactions, authorization checks, and workflow steps. | Rendering UI or embedding storage-specific details. |
| Infrastructure | Databases, files, queues, third-party APIs, email, caching, and logging adapters. | Owning business policy. |
| Delivery | Web routes, API controllers, CLI commands, background workers, and UI event handlers. | Complex domain decisions. |

## Practical Signals

- A business rule can be tested without booting the web framework.
- Replacing the database changes adapters, not the domain model.
- API controllers are thin and mostly translate input/output.
- Use cases have names that match user or system actions.
- Data validation is split between input shape validation and business invariant validation.

## Example

```text
CreateTransactionRequest
    -> CreateTransactionUseCase
        -> Transaction rules
        -> Account balance policy
        -> TransactionRepository interface
    -> MariaDBTransactionRepository
```

In this shape, the use case coordinates the workflow, the domain protects the rules, and the repository implementation handles persistence.

## Tradeoffs

Clean boundaries help most when a project has meaningful business rules, multiple interfaces, or a long maintenance horizon. For tiny scripts or throwaway prototypes, strict layering can slow delivery without adding enough value.

The pragmatic approach is to protect the rules that are hardest to recover from if they become tangled: money movement, account state, permissions, lifecycle transitions, and external integration behavior.
