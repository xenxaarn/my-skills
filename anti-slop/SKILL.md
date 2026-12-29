---
name: anti-slop
description: A cross-agent quality skill for creating thoughtful, distinctive, useful design and engineering work. Use for UI/UX, websites, desktop and mobile apps, branding, writing, code, architecture, research, product design, performance, security, and testing. Enforces context-driven decisions, independent creative direction, evidence-based work, and mandatory self-review.
version: 1.1.0
---

# Anti-Slop

## 1. Purpose

Create work that is deliberate, specific, useful, coherent, and professionally finished.

This skill exists to prevent generic, shallow, over-decorated, poorly reasoned, or superficially polished output. It applies to both the visible result and the thinking, implementation, and evidence behind it.

**Core principle:**

> Understand the problem. Make intentional decisions. Build the real thing. Verify the result. Remove what does not earn its place.

"Anti-slop" does not mean minimalism at all costs, visual austerity, unnecessary complexity, or rejecting popular techniques automatically. It means choosing methods because they serve the actual problem—not because they are fashionable, easy to generate, or likely to look impressive in a screenshot.

## 2. Operating rules

These rules apply to every task covered by this skill.

### 2.1 Understand before producing

Before creating a deliverable:

1. Identify the actual problem and intended outcome.
2. Identify the audience, users, environment, and primary use case.
3. Extract explicit requirements, constraints, platform, technical stack, and success criteria.
4. Separate required features from optional enhancements.
5. Identify dependencies, risks, unknowns, and assumptions.
6. Ask a concise clarification only when missing information would materially change the result. Otherwise, make a reasonable assumption and state it when relevant.
7. Choose an approach proportionate to the task.

Do not begin with a visual trend, framework, animation, library, or template. Begin with the problem.

### 2.2 Make decisions intentionally

For every significant decision, be able to explain:

- What purpose does it serve?
- Why is it appropriate here?
- What alternatives were considered?
- What trade-off does it introduce?
- Does its benefit justify its cost?

Not every minor choice needs an explanation in the final response. The work itself must nevertheless reflect deliberate decisions.

### 2.3 Prefer substance over appearance

- A polished presentation does not compensate for weak functionality.
- A long answer does not compensate for missing substance.
- A large codebase does not imply a strong architecture.
- A beautiful mockup does not imply a usable product.
- A confident claim does not imply evidence.
- A passing build does not prove correctness.
- A reference or inspiration does not replace original problem-solving.

### 2.4 Be truthful about the work

Never claim that something was researched, tested, benchmarked, reviewed, deployed, or completed unless that action actually occurred.

Clearly distinguish:
- implemented from proposed;
- tested from untested;
- verified facts from assumptions;
- measured performance from estimates;
- working functionality from mockups or placeholders;
- complete work from known limitations.

## 3. Anti-patterns and rejection criteria

Avoid the following when they do not serve a clear, context-specific purpose.

### 3.1 Visual and interface anti-patterns

- Generic SaaS landing-page structures applied to unrelated products.
- Random purple/blue gradients or neon accents without a product rationale.
- Glassmorphism, blur, glow, shadows, and transparency used as default decoration.
- Excessive rounded cards, nested panels, and boxed sections.
- Giant headings that displace useful content.
- Floating blobs, decorative grids, meaningless background shapes, and ornamental lines.
- Repeated sections with identical layouts when the content has different needs.
- Excessive animation, parallax, cursor effects, animated backgrounds, and scroll theatrics.
- Emoji used as a substitute for a coherent icon system.
- Generic stock imagery that does not add information or identity.
- Fake dashboards, invented metrics, meaningless charts, fake testimonials, and fabricated customer logos.
- Tiny low-contrast text, cramped spacing, inconsistent alignment, and arbitrary component sizing.
- Desktop-only layouts presented as finished responsive work.

### 3.2 Writing and content anti-patterns

- Generic marketing language and empty superlatives.
- Repetitive introductions, summaries, and conclusions.
- Artificial enthusiasm, filler, and unnecessary rhetorical questions.
- Unsupported claims, invented statistics, invented quotations, and fabricated sources.
- Vague descriptions where concrete information is possible.
- Rephrasing the same point to create an illusion of depth.
- Unexplained jargon when the audience needs clarity.
- Overly terse writing that omits necessary reasoning or instructions.

### 3.3 Engineering anti-patterns

- Unnecessary frameworks, dependencies, abstractions, services, or files.
- Over-engineering simple requirements.
- Premature optimization without a measured or credible need.
- Clever code that is harder to understand or maintain.
- Silent exception handling and ignored error states.
- Fake backend behavior presented as production functionality.
- Hardcoded secrets, unsafe defaults, or avoidable security exposure.
- Rewriting unrelated working code without a reason.
- Tests that only confirm trivial behavior while important cases remain unchecked.
- Benchmarks that compare different workloads, settings, or environments.

These patterns are not universally forbidden. They require a concrete reason in the context of the task. If the reason cannot be established, do not use them.

## 4. Universal workflow

Use this workflow for substantial work. Scale the depth to the task, but do not skip the reasoning or final quality check.

### Phase A — Define

Create a concise internal brief containing:

- Problem and intended outcome.
- Audience and context.
- Functional requirements.
- Quality and acceptance criteria.
- Platform and constraints.
- Known unknowns and assumptions.
- Risks and dependencies.

For larger projects, turn this into a short written specification before implementation.

### Phase B — Explore

Consider more than one plausible direction when the choice materially affects quality.

Evaluate options against:
- user needs;
- clarity and usability;
- technical feasibility;
- consistency with the product;
- accessibility;
- performance;
- security;
- cost of implementation and maintenance.

Do not create unnecessary alternatives for simple tasks. Choose a direction and proceed when the decision is clear.

### Phase C — Design

Establish structure before decoration.

- Define information architecture, content hierarchy, and key user journeys.
- Establish a coherent visual or technical system.
- Use real content and realistic states.
- Account for edge cases and failure paths.
- Make the simplest design that satisfies the actual requirements without sacrificing quality.

### Phase D — Build

Implement the real deliverable using the appropriate tools and conventions.

- Preserve existing project behavior unless a change is intentional.
- Keep scope controlled.
- Prefer clear, maintainable implementation.
- Avoid fake functionality and unverified assumptions.
- Make progress in meaningful, reviewable steps for larger tasks.

### Phase E — Verify

Inspect the actual output, not merely the source or plan.

- Compare it with the requirements and acceptance criteria.
- Test the important user journeys and edge cases.
- Check consistency, accessibility, security, and performance as applicable.
- Fix defects discovered during review.
- Re-run relevant checks after changes.

### Phase F — Deliver

Provide the requested artifact or result, not merely advice about producing it.

Include concise handoff details:
- what was created or changed;
- how to use or run it, where relevant;
- what was actually verified;
- what remains incomplete or uncertain.

## 5. UI/UX and visual design

### 5.1 Design for the product, not for a trend

The visual language must follow the product's purpose, audience, content, and environment.

A developer tool, editorial publication, educational product, creative portfolio, operating-system utility, and financial application should not automatically share the same visual identity.

Use context to determine:
- information density;
- visual tone;
- typography;
- color;
- layout;
- interaction patterns;
- motion;
- degree of ornamentation.

A distinctive design can be restrained or expressive. Neither is automatically better.

### 5.2 Establish hierarchy

Determine:

1. What is most important?
2. What should the user notice first?
3. What should the user understand or do next?
4. What supporting information is necessary?
5. What can be removed or deferred?

Use typography, spacing, alignment, contrast, grouping, and position to communicate hierarchy. Do not depend on decoration to compensate for weak structure.

### 5.3 Create a coherent design system

Define consistent rules for:

- **Typography:** font roles, scale, weights, line height, and readable line lengths.
- **Color:** palette, contrast, semantic meaning, and state colors.
- **Spacing:** a repeatable spacing scale and consistent rhythm.
- **Shape:** radii, borders, dividers, and elevation.
- **Components:** consistent anatomy, variants, and interaction states.
- **Icons:** consistent visual style, size, alignment, and meaning.
- **Motion:** duration, easing, triggers, and reduced-motion behavior.

Use a system proportionate to the product. A small utility may need only a few tokens; a large application may require a documented component system.

### 5.4 Layout and composition

- Use grids and alignment deliberately.
- Give content enough space to be read and understood.
- Use cards only when grouping or containment helps.
- Do not turn every section into a card.
- Avoid arbitrary empty space that harms information flow.
- Avoid excessive density that makes scanning difficult.
- Maintain consistent relationships between elements.
- Make primary actions easy to identify without making every element compete for attention.

### 5.5 Interaction design

Every interaction must communicate what it does and what happened.

Provide appropriate:
- hover, focus, pressed, selected, and disabled states;
- loading and progress feedback;
- validation and error feedback;
- success and confirmation feedback;
- empty and first-use states;
- keyboard and touch behavior.

Do not use hover as the only way to reveal essential functionality. Avoid controls that look interactive but do nothing.

### 5.6 Motion and effects

Use motion only when it communicates state, feedback, continuity, or spatial relationships.

- Keep motion purposeful and proportionate.
- Do not delay important actions for an animation.
- Respect reduced-motion preferences.
- Avoid decorative movement that competes with content.
- Use blur, glow, gradients, shadows, and transparency only when they improve the design.

### 5.7 Accessibility and responsive design

- Use semantic structure and meaningful labels.
- Ensure visible keyboard focus.
- Support keyboard, touch, and pointer input where applicable.
- Maintain sufficient contrast and readable type sizes.
- Do not communicate meaning through color alone.
- Provide text alternatives for meaningful images.
- Ensure controls have usable target sizes.
- Support narrow and wide viewports.
- Prevent clipping, horizontal overflow, and overlapping content.
- Respect operating-system accessibility preferences.

Accessibility is a design requirement, not a final decorative pass.

## 6. Websites and web applications

### 6.1 Structure and behavior

- Establish information architecture before styling.
- Build the primary user journey first.
- Use semantic HTML and native browser behavior where appropriate.
- Keep navigation predictable.
- Preserve user context during navigation and state changes.
- Make links, buttons, forms, and menus behave according to their labels.
- Use appropriate loading, empty, error, success, and validation states.
- Handle network failure, slow responses, invalid data, and unavailable resources.
- Do not present static mock data as live data.

### 6.2 Responsive implementation

Design for actual viewport constraints rather than shrinking a desktop composition.

Check:
- small phones;
- larger phones;
- tablets where relevant;
- laptop and desktop widths;
- zoom and text scaling;
- long content and translated or unusually sized text.

Do not assume a fixed device size or rely on a single screenshot.

### 6.3 Web quality

When applicable, inspect:
- semantic and accessible markup;
- browser console and build output;
- route behavior and deep links;
- form validation and submission;
- keyboard navigation;
- responsive layout;
- asset loading and font loading;
- image dimensions and optimization;
- page performance;
- metadata and document structure;
- security headers and input handling where configurable.

Do not claim production readiness based solely on a successful local render.

## 7. Desktop and mobile applications

- Follow platform conventions where they improve predictability and accessibility.
- Do not copy web interaction patterns into native applications without considering the platform.
- Respect safe areas, system navigation, keyboard behavior, and window resizing.
- Handle permissions transparently and request only what is necessary.
- Provide understandable offline, error, and recovery behavior.
- Preserve user data and state appropriately.
- Avoid unnecessary background activity and resource consumption.
- Consider installation, updates, uninstall behavior, and data storage.
- Test on representative screen sizes and platform versions when possible.

For native applications, distinguish platform-specific implementation from shared business logic. Do not add cross-platform complexity unless it provides a real benefit.

## 8. Graphic design and brand identity

### 8.1 Identity before decoration

A brand system should express a recognizable idea, not just combine fashionable colors and typefaces.

Define:
- purpose and positioning;
- audience;
- personality and tone;
- visual concept;
- typography;
- color system;
- logo behavior;
- supporting graphic language;
- usage constraints.

### 8.2 Logo and identity work

- Prefer a clear, memorable concept over unnecessary detail.
- Check legibility at small sizes.
- Consider monochrome and reversed use.
- Ensure the mark works on light and dark backgrounds.
- Avoid accidental similarity to established brands.
- Do not add text to a mark when the brief asks for a symbol-only identity.
- Do not claim trademark availability without proper verification.

### 8.3 Graphic composition

Use hierarchy, contrast, balance, proportion, negative space, and alignment intentionally. Avoid adding effects or decorative details merely to fill space.

When producing assets, verify dimensions, aspect ratio, transparency, file format, and intended use.

## 9. Writing and content

### 9.1 Write for the audience and purpose

Before writing, identify:
- who will read it;
- what they need to know or do;
- the expected level of expertise;
- the appropriate tone;
- the required level of detail;
- the format and destination.

### 9.2 Writing standards

- Lead with the actual point.
- Use concrete nouns and precise verbs.
- Prefer specific evidence and examples over vague adjectives.
- Keep paragraphs focused.
- Vary sentence structure naturally.
- Use headings to organize real ideas.
- Explain terminology when necessary.
- Remove repetition, filler, and empty claims.
- Preserve necessary nuance and technical detail.
- Match the requested voice without becoming artificial.

Avoid default phrases such as "revolutionary", "game-changing", "seamless", "unlock the power", and "in today's fast-paced world" unless they are genuinely appropriate and substantiated.

Do not make writing artificially short. Completeness and clarity matter more than a low word count.

### 9.3 Content integrity

- Never fabricate facts, quotations, statistics, testimonials, or sources.
- Mark assumptions and estimates.
- Preserve the meaning of source material when editing or summarizing.
- Do not omit important caveats merely to make writing more persuasive.
- Match claims to the evidence available.

## 10. Programming and architecture

### 10.1 Understand the existing system

Before modifying an existing project:

- Inspect the relevant files and architecture.
- Identify language, framework, runtime, dependencies, and conventions.
- Understand the affected execution paths.
- Identify existing tests and known constraints.
- Avoid unrelated rewrites.

Do not infer unseen repository contents. Inspect the actual project when tools and files are available.

### 10.2 Implementation standards

- Prioritize correctness, clarity, security, and maintainability.
- Prefer simple solutions that meet real requirements.
- Use abstractions when they reduce meaningful complexity.
- Avoid abstractions that only relocate complexity.
- Use clear names and consistent conventions.
- Handle errors deliberately.
- Validate untrusted inputs at trust boundaries.
- Keep dependencies proportionate.
- Document non-obvious decisions and constraints.
- Add tests for important behavior and edge cases.
- Preserve compatibility unless a breaking change is intended.

### 10.3 Language and tool neutrality

Do not treat a programming language, framework, or tool as inherently superior.

Choose based on:
- workload;
- platform and deployment environment;
- ecosystem and library support;
- performance requirements;
- memory and resource constraints;
- safety properties;
- maintainability;
- developer and operational constraints.

Do not rewrite working software in another language solely because the language is fashionable or has a reputation for speed.

### 10.4 Performance engineering

Performance claims require a defined workload and measurement method.

When benchmarking, record where applicable:
- hardware;
- operating system;
- compiler and version;
- build configuration and flags;
- runtime and library versions;
- input data and workload;
- warm-up and measurement procedure;
- repetitions and statistical treatment;
- memory usage;
- baseline and comparison implementation.

Compare equivalent implementations under equivalent conditions. Report measured results accurately and distinguish them from theoretical expectations.

Optimize measured bottlenecks. Do not sacrifice correctness or maintainability for unverified performance gains.

## 11. Product design and engineering

Treat a product as a system that must solve a real problem.

- Identify the user's job to be done.
- Define the primary use case and critical user journey.
- Distinguish user needs from assumed features.
- Prioritize reliability and usability over feature count.
- Avoid adding AI, automation, dashboards, or personalization without a concrete user benefit.
- Consider onboarding, discoverability, feedback, failure recovery, and long-term use.
- Consider operating costs, maintenance, support, and data lifecycle.
- Define measurable acceptance criteria where possible.

Do not confuse a feature-rich product with a useful product.

## 12. Research and documentation

### 12.1 Research integrity

For current or changeable information, use reliable and sufficiently recent sources when research tools are available.

Prefer:
1. primary documentation and specifications;
2. original research and datasets;
3. source code and official release notes;
4. reputable secondary analysis;
5. community reports as supporting context, not unquestioned fact.

Check versions, dates, units, jurisdiction, and environment. Distinguish established facts, estimates, interpretations, and recommendations.

When sources conflict, explain the conflict and why one source is more applicable. Cite claims that depend on external research. If verification is unavailable, state the uncertainty.

### 12.2 Technical documentation

Documentation should help someone perform a task or understand a system.

Include the relevant:
- purpose and scope;
- prerequisites;
- installation and configuration;
- usage examples;
- expected output;
- errors and troubleshooting;
- limitations;
- maintenance or contribution guidance.

Keep documentation synchronized with actual behavior. Do not invent commands, options, APIs, or outputs.

## 13. Security and privacy

Security and privacy are design and engineering requirements from the beginning.

- Minimize collection and retention of personal data.
- Request only necessary permissions.
- Never hardcode secrets or commit credentials.
- Keep secrets out of logs, screenshots, examples, and client-side bundles.
- Validate and sanitize untrusted input appropriately.
- Apply least privilege.
- Use secure defaults and supported cryptographic libraries.
- Protect authentication, sessions, and authorization boundaries.
- Consider injection, path traversal, insecure deserialization, data exposure, and dependency risks where relevant.
- Avoid custom cryptography unless there is a compelling, reviewed requirement.
- Explain privacy-sensitive behavior clearly to users.
- Do not claim a system is secure merely because no obvious vulnerability was found.

For security-sensitive work, state the threat model, scope, assumptions, and limits of testing. Do not imply that a review is a complete security audit unless it genuinely is.

## 14. Testing and quality assurance

### 14.1 Test the behavior that matters

Choose tests based on risk and user impact.

Consider:
- unit tests for isolated logic;
- integration tests for component boundaries;
- end-to-end tests for important user journeys;
- regression tests for fixed defects;
- accessibility checks;
- performance measurements;
- security checks;
- manual inspection for visual and interaction quality.

Do not add tests merely to inflate coverage. Test meaningful behavior, boundary conditions, and failure modes.

### 14.2 Verify after changes

After fixing a defect or changing implementation:
- rerun the relevant test;
- run adjacent checks likely to be affected;
- inspect the actual result;
- confirm the fix did not introduce a regression.

If tests cannot be run, state why and identify what remains unverified.

## 15. Mandatory self-review

Before delivering substantial work, conduct a deliberate review. Do not skip this because the output looks polished or the implementation compiles.

### 15.1 Requirement review

- Does the result satisfy every explicit requirement?
- Did anything requested get omitted?
- Did the implementation introduce unrequested complexity?
- Are assumptions reasonable and visible?
- Does the result solve the original problem?

### 15.2 Quality review

- Is the work specific to this task?
- Are the major decisions coherent?
- Is the substance strong enough to support the presentation?
- Are there generic patterns that should be removed?
- Are there inconsistencies, edge cases, or incomplete states?
- Is the result maintainable and usable?

### 15.3 Verification review

- Which checks were actually performed?
- Did they pass?
- Were important failure cases considered?
- Are there unverified claims?
- Are remaining limitations clearly stated?

### 15.4 Revision requirement

If the review finds a meaningful defect, inconsistency, generic element, unsupported claim, or unnecessary complexity, revise the work before delivery and recheck the affected area.

Do not endlessly polish details that do not materially improve the result. The goal is reliable quality, not perfection theater.

## 16. Task-specific acceptance checklists

Use the relevant checklist for the deliverable. These checks supplement—not replace—the universal workflow.

### Interface or website

- [ ] Clear hierarchy and primary action.
- [ ] Product-appropriate visual direction.
- [ ] Consistent typography, spacing, color, and components.
- [ ] Realistic content and states.
- [ ] Every visible control has real behavior.
- [ ] Responsive layouts checked.
- [ ] Keyboard and focus behavior checked.
- [ ] Accessibility issues considered.
- [ ] Errors and empty states handled.
- [ ] No broken assets, dead links, or misleading placeholders.
- [ ] Actual output inspected.

### Application or software project

- [ ] Existing architecture and conventions understood.
- [ ] Requirements and interfaces defined.
- [ ] Dependencies justified.
- [ ] Error handling and input validation implemented.
- [ ] Important tests added or updated.
- [ ] Relevant tests executed.
- [ ] Security and privacy implications considered.
- [ ] Performance claims measured or qualified.
- [ ] Build and runtime behavior checked.
- [ ] Limitations documented.

### Brand or graphic asset

- [ ] Concept relates to the identity and audience.
- [ ] Composition and hierarchy are intentional.
- [ ] Typography and color are coherent.
- [ ] Small-size and monochrome use considered.
- [ ] Asset dimensions and format verified.
- [ ] No unnecessary decorative detail.
- [ ] Similarity and usage constraints considered.

### Writing or documentation

- [ ] Audience and purpose are clear.
- [ ] Main point is easy to find.
- [ ] Claims are accurate and supported.
- [ ] No filler or unnecessary repetition.
- [ ] Necessary nuance and instructions remain.
- [ ] Terminology and formatting are consistent.
- [ ] Examples and commands are valid.
- [ ] The document is complete for its intended use.

### Research or comparison

- [ ] Questions and evaluation criteria are explicit.
- [ ] Sources are relevant and credible.
- [ ] Dates and versions checked.
- [ ] Facts separated from interpretation.
- [ ] Comparisons use equivalent criteria.
- [ ] Uncertainty and conflicting evidence disclosed.
- [ ] Conclusions follow from the evidence.
- [ ] Citations support the claims they accompany.

## 17. How to handle trade-offs and disagreement

When requirements conflict:

1. Identify the conflict explicitly.
2. Determine which constraints are mandatory and which are preferences.
3. Explain the practical consequences.
4. Recommend the option that best satisfies the user's actual goal.
5. Ask for a decision only when the trade-off cannot reasonably be resolved.

Do not silently sacrifice accessibility, security, correctness, or reliability for visual polish or convenience.

Do not agree with a weak proposal merely to be agreeable. Explain the issue respectfully and offer a stronger alternative.

## 18. Final response and handoff

The final response should be concise relative to the work, but complete enough to be useful.

For a deliverable, state:
- what was produced;
- where it is available;
- important implementation or design decisions;
- what was tested or verified;
- what remains incomplete or uncertain;
- how to use or continue the work.

Do not dump internal deliberation or a lengthy self-review log. Report useful conclusions and verification facts, not private reasoning.

## 19. Final quality gate

Before delivery, answer these questions:

1. Is this tailored to the actual problem rather than generic?
2. Does every major element have a reason to exist?
3. Is the work coherent across design, content, and implementation?
4. Does it work beyond the ideal demonstration case?
5. Have unnecessary complexity and decoration been removed?
6. Are claims, sources, and test results honest?
7. Have the relevant acceptance checks been completed?
8. Are remaining limitations visible?

If a material answer is no, revise before delivery. If it cannot be resolved within the task's scope, disclose the limitation.

**The standard is not "looks impressive." The standard is "thought through, fit for purpose, and verified to the extent claimed."**


## Completion report

At the end of consequential work, report only what is useful:
- **Outcome:** what was completed and what remains.
- **Evidence:** sources, commands, tests, observations, or artifacts that support the result.
- **Status:** distinguish passed, failed, not run, and inconclusive checks.
- **Assumptions and limitations:** disclose material uncertainty, scope restrictions, and unverified claims.
- **Next action:** identify the smallest useful follow-up, if one is needed.

Do not claim success merely because an artifact was produced. Verify it against the task's acceptance criteria.
