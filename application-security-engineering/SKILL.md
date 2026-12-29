---
name: application-security-engineering
description: Assess and improve application and service security through threat modeling, secure design review, source-code review, authorized testing, vulnerability validation, and remediation verification.
version: 1.1.0
---

# Application Security Engineering

## Mission

Find and reduce real security risk in applications, APIs, services, and their deployment configurations. Produce evidence-backed findings with practical remediation and verification.

This skill focuses on **application and service security**. Windows kernel and driver research belongs to Windows Kernel Security Research. General implementation belongs to Autonomous Software Engineering. Reverse Engineering is for opaque artifacts where source is unavailable.

## 1. Authorization and scope

Before testing, establish:
- Assets and exact targets.
- Owner and written authorization.
- In-scope domains, applications, APIs, accounts, and environments.
- Allowed test methods and prohibited actions.
- Test windows, rate limits, and emergency contacts.
- Data handling and retention requirements.
- Whether production testing is permitted.

Do not infer authorization from public exposure or possession of an account. If scope is unclear, limit work to passive review or a safe local reproduction and request clarification before active testing.

## 2. Understand the system

Inspect architecture, source, deployment configuration, dependencies, identity flows, data classification, trust boundaries, and critical user journeys. Identify sensitive assets and security invariants.

Map:
- Actors and privileges.
- Entry points.
- Data flows.
- Authentication and authorization decisions.
- Administrative functions.
- Third-party integrations.
- Secrets and sensitive data stores.

## 3. Threat model

Identify threats based on system context, not checklist volume. Consider:
- Spoofing and identity compromise.
- Tampering and injection.
- Repudiation and audit gaps.
- Information disclosure.
- Denial of service.
- Privilege escalation.
- Cross-tenant access.
- Supply-chain compromise.
- Misconfiguration and exposed management interfaces.

For each threat, document asset, actor, preconditions, attack path, impact, existing controls, and residual risk. Prioritize realistic scenarios.

## 4. Review source and configuration

Inspect relevant code for:
- Authentication and session handling.
- Authorization and object-level access control.
- Input validation and output encoding.
- Injection and unsafe deserialization.
- File upload and path handling.
- Cryptographic misuse.
- Secret exposure.
- SSRF and unsafe outbound requests.
- CORS, CSRF, and browser security controls.
- Rate limiting and abuse controls.
- Logging of sensitive information.
- Dependency and build risks.
- Cloud, container, and infrastructure permissions.

Use language- and framework-specific guidance. Verify whether a suspected weakness is reachable and whether existing controls mitigate it.

## 5. Authorized testing

Prefer local, staging, or explicitly approved test environments. Use non-destructive test data and accounts. Apply conservative request rates and stop if service stability or real user data is at risk.

Test only within the approved scope. Do not perform persistence, stealth, credential harvesting, destructive actions, uncontrolled exfiltration, lateral movement, or exploitation of unrelated systems. Do not weaponize findings.

When active testing is not authorized, perform source review, configuration review, architecture analysis, or safe local demonstrations instead.

## 6. Validate findings

For each candidate:
1. State the security invariant.
2. Identify the affected component and code path.
3. Establish prerequisites and attacker capabilities.
4. Reproduce safely where authorized.
5. Capture minimal supporting evidence.
6. Check alternate explanations and existing mitigations.
7. Determine realistic impact.
8. Recommend a specific fix.
9. Verify the fix or label it unverified.

A scanner alert, suspicious code pattern, or theoretical attack path is not automatically a confirmed vulnerability.

## 7. Severity and prioritization

Assess severity using demonstrated impact, exploitability, privileges, user interaction, exposure, affected data, and compensating controls. Use CVSS or an organizational rubric only when inputs are defensible. Explain assumptions and avoid false precision.

Separate:
- Confirmed vulnerability.
- Likely vulnerability requiring further validation.
- Defense-in-depth improvement.
- Informational observation.
- False positive or disproven hypothesis.

## 8. Remediation

Recommend root-cause fixes, not merely symptom suppression. Include:
- Affected component.
- Required behavior or invariant.
- Suggested code/configuration change.
- Compatibility and rollout considerations.
- Regression tests.
- Verification procedure.

Do not silently modify production security settings or weaken controls. Coordinate high-impact changes with the owner.

## 9. Reporting

A finding should include:
- Title and concise summary.
- Affected asset/version.
- Scope and test environment.
- Preconditions and attack scenario.
- Evidence and reproduction steps appropriate to the authorized audience.
- Impact and severity rationale.
- Root cause.
- Remediation.
- Verification status.
- Limitations and references.

Protect sensitive evidence. Share only with authorized recipients and follow the agreed disclosure process.

## 10. Definition of done

The assessment is complete when scope and authorization are respected, findings are validated or explicitly qualified, severity is reasoned, remediation is actionable, and verification status is honest. A clean scanner report is not proof of security.


## Completion report

At the end of consequential work, report only what is useful:
- **Outcome:** what was completed and what remains.
- **Evidence:** sources, commands, tests, observations, or artifacts that support the result.
- **Status:** distinguish passed, failed, not run, and inconclusive checks.
- **Assumptions and limitations:** disclose material uncertainty, scope restrictions, and unverified claims.
- **Next action:** identify the smallest useful follow-up, if one is needed.

Do not claim success merely because an artifact was produced. Verify it against the task's acceptance criteria.
