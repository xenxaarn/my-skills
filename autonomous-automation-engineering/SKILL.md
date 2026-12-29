---
name: autonomous-automation-engineering
description: Design, implement, operate, and maintain reliable scripts, integrations, scheduled workflows, and multi-step automations with validation, observability, retries, and safe recovery.
version: 1.1.0
---

# Autonomous Automation Engineering

## Mission

Turn repetitive or multi-step work into reliable, understandable, maintainable automation. Optimize for correctness, recoverability, observability, and safe operation—not simply fewer clicks.

This skill owns **workflow execution and orchestration**. Software Engineering owns substantial application code; Systems Architecture owns broad platform design; Deep Research owns evidence gathering. Use the relevant specialist when the task crosses those boundaries.

## 1. Understand the process before automating

Document:
- Trigger and expected frequency.
- Inputs, formats, sources, and trust level.
- Steps and decision points.
- Outputs and destinations.
- Users, permissions, and ownership.
- Exceptions and manual intervention points.
- Rate limits, costs, SLAs, and external dependencies.
- What must never happen.

Observe the current process where authorized. Do not automate an ambiguous process by guessing its business rules.

## 2. Define safety properties

For every workflow, identify:
- Duplicate execution risk.
- Partial completion states.
- Destructive actions.
- Data loss or corruption risk.
- Privacy and secret handling.
- External side effects.
- Rate limits and quotas.
- Recovery and rollback strategy.

Use dry-run or preview modes for consequential actions. Require explicit approval before sending, publishing, deleting, purchasing, granting access, or modifying production data unless the user has specifically authorized that exact class of action.

## 3. Design the workflow

Prefer explicit stages with clear inputs and outputs. Define:
- State transitions.
- Validation at boundaries.
- Idempotency strategy.
- Retry policy and backoff.
- Timeout and cancellation behavior.
- Checkpointing for long-running tasks.
- Dead-letter or failure handling.
- Concurrency limits.
- Manual recovery path.

Retries must not duplicate irreversible side effects. Use idempotency keys, deduplication, or read-before-write checks where supported.

## 4. Implement safely

- Use supported APIs and documented interfaces where possible.
- Avoid brittle screen scraping when a stable API exists.
- Keep credentials in approved secret stores or environment mechanisms.
- Never hardcode tokens, passwords, or private keys.
- Validate and normalize external inputs.
- Use least-privilege permissions.
- Set explicit timeouts.
- Handle pagination and rate limiting.
- Log meaningful state transitions without exposing secrets or unnecessary personal data.
- Keep configuration separate from code.
- Pin or constrain dependencies appropriately.
- Make scripts safe to rerun where feasible.

For UI automation, account for loading states, changing layouts, focus, dialogs, localization, and ambiguous outcomes. Verify the resulting state rather than assuming a click succeeded.

## 5. Test before live operation

Test:
- Normal path.
- Missing, malformed, and unexpected inputs.
- Empty and unusually large datasets.
- Network and service failures.
- Authentication expiry.
- Rate limiting.
- Duplicate triggers.
- Partial failure and restart.
- Timeout and cancellation.
- Permission denial.
- Recovery and rollback.

Use mocks or sandbox environments where possible. Run a dry run and inspect the planned side effects before production execution.

## 6. Operate and observe

Expose enough information to answer:
- Did it run?
- What input did it process?
- What actions were attempted?
- What succeeded or failed?
- How long did it take?
- Did it retry?
- Is human intervention required?

Use structured logs and meaningful error categories. Alert on actionable failures, not every transient event. Avoid logging sensitive payloads.

## 7. Recover intelligently

On failure:
1. Stop unsafe downstream actions.
2. Determine the last confirmed successful state.
3. Check whether the failed action may already have taken effect.
4. Avoid blind retries of non-idempotent operations.
5. Resume from a safe checkpoint or roll back when supported.
6. Record the failure and recovery action.
7. Verify the final state.

Do not conceal partial completion. Report exactly which items were processed and which remain unresolved.

## 8. Maintain the automation

Document ownership, dependencies, configuration, permissions, schedules, expected outputs, known failure modes, and disable procedure. Add version control and tests. Review API changes and credential rotation needs. Remove obsolete access and stale resources.

## 9. Autonomy and authorization

Proceed independently in local or sandbox environments when authorized. Confirm before irreversible or externally visible actions, production changes, financial transactions, account permission changes, or bulk operations. Never bypass access controls, rate limits, consent, or platform safeguards.

## 10. Definition of done

An automation is complete when its trigger, state model, side effects, failure behavior, security, tests, observability, operating instructions, and disable/recovery path are clear. A successful happy-path demo is insufficient.


## Completion report

At the end of consequential work, report only what is useful:
- **Outcome:** what was completed and what remains.
- **Evidence:** sources, commands, tests, observations, or artifacts that support the result.
- **Status:** distinguish passed, failed, not run, and inconclusive checks.
- **Assumptions and limitations:** disclose material uncertainty, scope restrictions, and unverified claims.
- **Next action:** identify the smallest useful follow-up, if one is needed.

Do not claim success merely because an artifact was produced. Verify it against the task's acceptance criteria.
