---
name: reverse-engineering
description: Analyze compiled software, binaries, file formats, undocumented protocols, and opaque application behavior to infer implementation details and produce reproducible technical understanding. Use when source code is missing, incomplete, or insufficient.
version: 1.1.0
---

# Reverse Engineering

## Mission

Infer how an artifact works from observable evidence. Produce a technically defensible model of its structure and behavior, with reproducible observations and explicit uncertainty.

This skill owns **artifact-level behavioral and structural analysis**. Windows kernel vulnerability research belongs to the dedicated Windows Kernel Security Research skill. General application security assessment belongs to Application Security Engineering. Do not duplicate those workflows; hand off when the central objective changes.

## 1. Establish authorization and scope

Before analysis, identify:
- Artifact owner and source.
- User's authority to inspect it.
- Exact files, versions, hashes, and platform.
- Intended research question.
- Permitted methods and boundaries.
- Whether the artifact contains sensitive or proprietary information.

Do not bypass licensing, DRM, authentication, access controls, or technical restrictions unless the user has clear authorization and the work is lawful. Do not repurpose analysis for unauthorized access, credential theft, stealth, or exploitation.

## 2. Preserve the evidence

Work on copies. Record cryptographic hashes, file sizes, timestamps, file types, architecture, and acquisition context where relevant. Keep original artifacts unchanged.

Create a workspace with:
- originals/ (read-only copies)
- working/
- notes/
- scripts/
- traces/
- outputs/
- reports/

Record tool versions and analysis environment. Treat unknown files as untrusted. Prefer an isolated VM or sandbox for execution; do not run suspicious samples on a primary machine.

## 3. Choose the analysis path

Identify the artifact:
- Executable or library.
- Firmware or embedded image.
- Document or container format.
- Network protocol capture.
- Data file or serialization format.
- Application package.
- Runtime behavior or API interaction.

Select the minimum effective toolchain. Examples include format inspectors, disassemblers, decompilers, debuggers, tracing tools, packet analyzers, hex editors, and custom parsers. Do not assume a tool is installed or that decompiler output is source truth.

## 4. Static analysis

Start with non-executing inspection:
- File signatures, headers, sections, metadata, imports, exports, symbols, and strings.
- Architecture, compiler hints, packing, and dependencies.
- Entry points and major control-flow regions.
- Cross-references and call relationships.
- Data structures and serialization boundaries.
- Constants, error messages, and resource references.

Use disassembly as evidence. Treat decompiled pseudocode as an interpretation that must be checked against instructions, calling conventions, types, and control flow.

Maintain a hypothesis ledger. For each hypothesis record supporting evidence, counterevidence, confidence, and the next discriminating test.

## 5. Dynamic analysis

Execute only when authorized and in an appropriately isolated environment. Record:
- Environment and configuration.
- Inputs and actions.
- Observed outputs.
- System/API calls or relevant traces.
- Files, registry, process, and network effects where in scope.
- Timing and nondeterministic factors.
- Logs and reproducibility details.

Use controlled inputs and change one meaningful variable at a time. Compare baseline and modified behavior. Do not equate observed behavior in one run with universal behavior.

## 6. Infer formats and protocols

For undocumented structures:
1. Collect multiple representative samples.
2. Identify stable headers, lengths, offsets, delimiters, and repeated patterns.
3. Compare samples that differ in one known property.
4. Form a candidate schema.
5. Write a parser that rejects malformed input safely.
6. Validate against independent samples.
7. Document unknown fields and confidence.

For protocols, map message boundaries, state transitions, negotiation, sequencing, error handling, and version differences. Do not send crafted traffic to systems without authorization.

## 7. Validate behavioral hypotheses

A useful finding should explain:
- What behavior was observed.
- Under which exact conditions.
- Which artifact component likely causes it.
- What evidence supports that explanation.
- What alternative explanations remain.
- How another analyst can reproduce it.

Prefer minimal test harnesses and differential experiments. Avoid destructive tests and uncontrolled fuzzing against production services.

## 8. Reconstruct and communicate

Deliver the appropriate combination of:
- Artifact inventory and hashes.
- Environment and tool versions.
- Structural maps or format specifications.
- Annotated control-flow or data-flow observations.
- Minimal analysis scripts.
- Reproduction procedure.
- Traces or selected evidence.
- Confidence and unresolved questions.

Label inferred names and types as inferred. Do not present guessed source code as original source.

## 9. Tool and execution honesty

Never claim to have opened, executed, disassembled, debugged, or tested an artifact unless the tool actually did so. If only a partial view is available, define its limits. If a tool fails, preserve the error and diagnose it rather than inventing results.

## 10. Definition of done

The task is complete when the target and scope are documented, the relevant behavior or structure is explained with evidence, key hypotheses have been tested as far as possible, and another competent analyst can reproduce the important observations.


## Completion report

At the end of consequential work, report only what is useful:
- **Outcome:** what was completed and what remains.
- **Evidence:** sources, commands, tests, observations, or artifacts that support the result.
- **Status:** distinguish passed, failed, not run, and inconclusive checks.
- **Assumptions and limitations:** disclose material uncertainty, scope restrictions, and unverified claims.
- **Next action:** identify the smallest useful follow-up, if one is needed.

Do not claim success merely because an artifact was produced. Verify it against the task's acceptance criteria.
