# My Skills — Professional Agent Skill Library

**Release:** 1.1.0  
**Skills:** 9  
**Format:** Agent Skills-compatible (`SKILL.md` per skill directory)

A curated set of specialist instructions for research, design, software engineering, architecture, automation, reverse engineering, and security. The collection emphasizes deliberate problem-solving, evidence, implementation quality, and honest verification.

## Skill catalog

| Skill | Use it for |
|---|---|
| `anti-slop/` | Cross-disciplinary quality standards and critical self-review |
| `intentional-web-design/` | Website strategy, visual direction, UX, accessibility, and implementation |
| `autonomous-software-engineering/` | Building, debugging, testing, and delivering software |
| `systems-software-architecture/` | Architecture decisions, boundaries, interfaces, and migrations |
| `autonomous-automation-engineering/` | Reliable scripts, integrations, and multi-step workflows |
| `deep-research-intelligence/` | Multi-source research, verification, and evidence-backed reporting |
| `reverse-engineering/` | Analysis of binaries, formats, protocols, and opaque software |
| `windows-kernel-security-research/` | Windows kernel, driver, debugging, and security research |
| `application-security-engineering/` | Threat modeling, secure code review, authorized testing, and remediation |

## Installation and use

Each skill is self-contained in its own directory and has a discoverable `SKILL.md` entry point.

1. Copy the skill directory (or the whole library) into the skills directory supported by your agent or coding environment.
2. Ensure the agent is configured to discover `SKILL.md` files in nested skill directories.
3. Start with the skill whose description best matches the task.
4. Combine skills only when the task genuinely crosses domains. Use the routing guide below.

Agent platforms differ in how they discover and activate skills. Follow the platform's current installation instructions; this archive does not claim universal automatic compatibility.

## Routing guide

- **New feature or bug fix:** Autonomous Software Engineering.
- **Major system design or migration:** Systems & Software Architecture, then Autonomous Software Engineering.
- **Recurring workflow or integration:** Autonomous Automation Engineering.
- **Evidence-heavy investigation:** Deep Research & Intelligence.
- **Opaque binary, protocol, or file format:** Reverse Engineering.
- **Windows driver or kernel internals:** Windows Kernel Security Research.
- **Application/API security:** Application Security Engineering.
- **Website or web product:** Intentional Web Design, with Autonomous Software Engineering for implementation.
- **Quality review across any deliverable:** Anti-Slop.

Avoid activating every skill by default. Extra instructions can create conflicts, consume context, and slow work. Prefer the smallest useful combination.

## Shared quality contract

All skills should follow these principles:

1. **Ground work in context.** Inspect the actual project, evidence, constraints, and user goal before acting.
2. **Define success.** Translate the request into observable acceptance criteria.
3. **Respect scope and authorization.** Do not assume permission for security testing, data access, or destructive changes.
4. **Prefer evidence over confidence.** Cite sources, capture test output, and label assumptions.
5. **Make proportionate decisions.** Avoid unnecessary dependencies, rewrites, abstractions, and decorative complexity.
6. **Verify consequential work.** Run relevant tests and checks; report what passed, failed, or could not be run.
7. **Preserve user control.** Explain material risks and ask before irreversible or externally consequential actions.
8. **Close the loop.** State changes, verification, remaining limitations, and next steps.

## Quality gates

Before delivery, assess:

- **Correctness:** Does it satisfy the stated requirements?
- **Evidence:** Are factual claims, research conclusions, and test claims supported?
- **Safety:** Are authorization, privacy, security, and destructive-operation risks handled?
- **Usability:** Can the intended user understand and use the result?
- **Maintainability:** Is the solution understandable and proportionate?
- **Accessibility:** Where relevant, does it work across devices, input methods, and assistive technologies?
- **Honesty:** Are placeholders, assumptions, limitations, and unverified claims explicit?

Do not convert this checklist into ceremonial paperwork. Apply the checks that matter to the task and record concrete evidence.

## Versioning

- Patch: wording corrections and non-behavioral metadata changes.
- Minor: new workflows, examples, or backward-compatible improvements.
- Major: changed skill boundaries, activation behavior, or incompatible structure.

## License and attribution

This library is licensed under the [MIT License](LICENSE). Copyright (c) 2026 xenxaarn.

| `professional-readme-engineering/` | Researching, writing, designing, and auditing professional GitHub README files |
