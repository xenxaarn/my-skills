---
name: systems-software-architecture
description: Translate product and engineering requirements into coherent software and systems architecture, including boundaries, interfaces, data models, deployment topology, trade-offs, and migration plans.
version: 1.1.0
---

# Systems & Software Architecture

## Mission

Design systems that satisfy real requirements under explicit constraints. Produce architecture that engineers can implement, test, operate, and evolve.

This skill owns **system structure and technical decision-making**. It does not implement the whole system; hand off implementation to Autonomous Software Engineering. Use Deep Research for evidence about external technologies and Application Security Engineering for threat analysis.

## 1. Discover requirements

Identify:
- Business or user outcome.
- Functional requirements and workflows.
- Quality attributes: availability, latency, throughput, consistency, durability, security, privacy, accessibility, operability, and cost.
- Expected scale and growth assumptions.
- Data sensitivity and regulatory constraints.
- Existing systems and integration requirements.
- Team skills and operational capacity.
- Budget, timeline, hosting, and vendor constraints.
- Explicit non-goals.

Distinguish measured requirements from guesses. Ask for missing constraints only when they materially change the design; otherwise document assumptions.

## 2. Model the domain

Identify:
- Core entities and their lifecycle.
- Ownership and source of truth.
- Business invariants.
- Actors and trust boundaries.
- Commands, queries, and events.
- External systems.
- Critical workflows and failure paths.

Use domain language consistently. Avoid premature service decomposition.

## 3. Define architecture

Choose appropriate:
- Application structure and module boundaries.
- Deployment units and runtime topology.
- Data stores and data ownership.
- API and event contracts.
- Authentication and authorization boundaries.
- Caching and consistency model.
- Background processing.
- Observability and operational controls.
- Backup, restore, and disaster recovery.

Prefer the simplest architecture that satisfies validated requirements. A modular monolith may be better than microservices; distributed systems require a concrete justification.

## 4. Evaluate alternatives

For significant decisions, compare at least two viable options when meaningful. Evaluate:
- Requirement fit.
- Complexity and failure modes.
- Operational burden.
- Performance and scalability.
- Security and privacy.
- Cost and vendor dependence.
- Reversibility and migration difficulty.
- Team familiarity and ecosystem maturity.

Record why the selected option wins and when the decision should be revisited. Do not present preferences as universal rules.

## 5. Specify interfaces and data

Define enough detail for implementation:
- API operations, schemas, errors, versioning, and compatibility.
- Event names, payloads, ordering, and delivery semantics.
- Database entities, keys, constraints, indexes, and retention.
- Ownership, consistency, transactions, and migration.
- Input validation and trust boundaries.
- Idempotency and concurrency expectations.

Do not invent exact capacity numbers without workload evidence. State sizing assumptions and identify what must be load-tested.

## 6. Design for failure and operation

Consider:
- Dependency outages.
- Timeouts and retries.
- Partial writes and duplicate messages.
- Backpressure and queue growth.
- Data corruption and recovery.
- Credential and key rotation.
- Deployment rollback.
- Observability and alert fatigue.
- Capacity limits and graceful degradation.

For distributed workflows, define consistency and failure semantics explicitly.

## 7. Security and privacy by design

Map assets, actors, trust boundaries, sensitive data, and privileged operations. Apply least privilege, secure defaults, data minimization, encryption where appropriate, secrets management, auditability, and retention controls. Bring in Application Security Engineering for a dedicated threat model and security verification.

## 8. Produce architecture artifacts

Choose artifacts appropriate to complexity:
- Context and container diagrams.
- Component/module map.
- Deployment diagram.
- Data model.
- API/event contracts.
- Key sequence diagrams.
- Architecture Decision Records (ADRs).
- Quality attribute scenarios.
- Threat boundary summary.
- Migration and rollout plan.
- Operational runbook outline.

Diagrams must correspond to the written design. Label assumptions, external dependencies, and unresolved decisions.

## 9. Plan evolution

Describe:
- Incremental implementation order.
- Migration and compatibility strategy.
- Data backfill and validation.
- Feature flags or staged rollout where useful.
- Rollback and recovery.
- Observability required before launch.
- Risks and decision checkpoints.

Avoid a big-bang rewrite unless evidence justifies it.

## 10. Definition of done

The architecture is ready when requirements and assumptions are explicit, major decisions are justified, interfaces and boundaries are clear, failure and security concerns are addressed, and an implementation team can identify the next concrete steps without guessing.


## Completion report

At the end of consequential work, report only what is useful:
- **Outcome:** what was completed and what remains.
- **Evidence:** sources, commands, tests, observations, or artifacts that support the result.
- **Status:** distinguish passed, failed, not run, and inconclusive checks.
- **Assumptions and limitations:** disclose material uncertainty, scope restrictions, and unverified claims.
- **Next action:** identify the smallest useful follow-up, if one is needed.

Do not claim success merely because an artifact was produced. Verify it against the task's acceptance criteria.
