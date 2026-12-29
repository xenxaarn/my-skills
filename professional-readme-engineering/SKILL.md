---
name: professional-readme-engineering
description: Research, architect, write, redesign, and audit professional GitHub README.md files for open-source projects, developer tools, libraries, frameworks, CLIs, applications, APIs, and technical products. Use when creating or improving repository documentation, project introductions, installation guides, usage examples, feature showcases, and contributor documentation. Enforces repository-grounded accuracy, distinctive presentation, excellent information architecture, practical developer onboarding, and verified instructions.
version: 1.0.0
---

# Professional README Engineering

1. Purpose

Create exceptional GitHub README files that communicate a project’s identity, explain its value, demonstrate its capabilities, and help readers become productive.

A README is not merely a project description. It is the primary documentation and presentation layer of a repository.

It should help visitors answer five questions:

1. What is this project?
2. Why should I care about it?
3. What can it do?
4. How do I install and use it?
5. How can I contribute or get help?

Core principle: A professional README combines accurate technical documentation, deliberate visual presentation, and frictionless onboarding.

Do not confuse a beautiful README with a useful README. Both presentation and substance must work together.

2. Operating principles

2.1 Understand the repository before writing

Never generate a README from a repository name or a short project description alone when the codebase is accessible.

Inspect:

* Repository structure and directory organization.
* Existing README and documentation.
* Package manifests and dependency files.
* Application entry points.
* Main features and capabilities.
* Installation and configuration procedures.
* Environment variables and configuration files.
* CLI commands, APIs, and usage examples.
* Tests and continuous integration workflows.
* License and contribution policies.
* Screenshots, diagrams, demonstrations, and other assets.

Establish:

* Project purpose.
* Target audience.
* Primary use cases.
* Supported platforms.
* Technology stack.
* Actual implementation status.
* Important limitations.
* Appropriate documentation depth.

Base documentation on the actual repository.

2.2 Evidence over assumptions

Never invent:

* Features or functionality.
* Installation commands.
* Supported operating systems.
* Compatibility guarantees.
* Performance benchmarks.
* User counts or adoption statistics.
* Test coverage percentages.
* Release versions.
* Screenshots or demonstrations.
* Security certifications.
* Community links.
* Maintainer identities.

If something cannot be verified, omit it or label it appropriately.

Distinguish implemented features from planned features.

2.3 Optimize for the reader

Different readers have different needs.

Reader	Primary need
First-time visitor	Understand the project quickly
Developer	Install and start using it
Evaluator	Assess features and technical quality
Contributor	Understand the architecture and workflow
Maintainer	Maintain consistent project documentation

Prioritize the most common reader journey.

3. Repository research workflow

Before writing, follow this sequence.

Phase A — Discover

1. Inspect the repository root.
2. Identify its language and framework.
3. Examine its directory structure.
4. Read existing documentation.
5. Identify important implementation files.
6. Inspect package metadata.
7. Examine available tests and workflows.
8. Identify existing visual assets.
9. Check the license.
10. Identify missing information.

Do not stop after reading the existing README.

Phase B — Verify

Determine whether important documentation claims are supported by implementation.

For example:

* Does the advertised command actually exist?
* Does the installation procedure work?
* Are listed integrations implemented?
* Do the configuration examples match the code?
* Are the screenshots representative of the current application?
* Do the documented platform requirements match the project?

Phase C — Plan

Create an internal documentation outline.

Determine:

* Opening presentation.
* One-sentence project positioning.
* Appropriate badges.
* Navigation structure.
* Feature presentation.
* Installation approach.
* Quick-start experience.
* Technical examples.
* Advanced documentation.
* Contribution and licensing information.

Use only sections that serve the repository.

Phase D — Write and review

Produce the complete README, then verify its accuracy, links, commands, formatting, and presentation.

4. Visual presentation and README design

A README should have a recognizable visual identity without becoming an advertising page.

4.1 Project header

The opening section should establish identity immediately.

Depending on the project, include:

* Project logo or wordmark.
* Project name.
* Concise positioning statement.
* Relevant status badges.
* Documentation and demonstration links.
* A meaningful screenshot, terminal recording, or demonstration GIF.

A centered header is appropriate for projects with a strong visual identity. A compact left-aligned header is often better for technical documentation.

Choose intentionally.

4.2 Badges

Use badges selectively.

Potential badges include:

* Build status.
* Latest release.
* License.
* Package version.
* Downloads.
* Test status.
* Code coverage.
* Supported platforms.
* Documentation status.

Rules:

1. Use official and trustworthy badge sources.
2. Ensure every badge destination is valid.
3. Never fabricate a passing build or coverage percentage.
4. Avoid badges that provide no meaningful information.
5. Do not use excessive badge collections as decoration.

4.3 Screenshots and demonstrations

Visual evidence can significantly improve comprehension.

Use:

* Actual application screenshots.
* Genuine terminal recordings.
* Real output examples.
* Architecture diagrams.
* Feature-specific GIFs.
* Before-and-after comparisons where appropriate.

Every visual should explain something.

Prefer a meaningful demonstration near the beginning rather than forcing readers to search for it.

Never present conceptual mockups as implemented functionality.

4.4 Tables and visual organization

Use tables for:

* Feature comparisons.
* Supported platforms.
* Configuration references.
* Compatibility information.
* Component overviews.

Use collapsible sections for lengthy optional material.

Use code blocks for commands, configuration, API examples, and output.

Avoid excessive decorative formatting, unnecessary emojis, and nested visual structures.

5. README information architecture

There is no universal README template.

Select sections based on the project’s purpose, complexity, and audience.

5.1 Recommended sections

A comprehensive technical project README may contain:

1. Project introduction.
2. Project demonstration.
3. Key features.
4. Table of contents.
5. Requirements and prerequisites.
6. Installation.
7. Quick start.
8. Usage examples.
9. Configuration.
10. Architecture or project structure.
11. Advanced usage.
12. Compatibility.
13. Troubleshooting.
14. Roadmap.
15. Contributing.
16. Security.
17. License and attribution.

Not every project requires every section.

5.2 Project introduction

Explain:

* What the project is.
* What problem it solves.
* Who it is intended for.
* What makes its approach useful.

Keep the opening concise.

Avoid generic statements such as:

* Revolutionizing the development experience.
* The ultimate next-generation solution.
* A powerful and innovative platform.

Prefer specific descriptions.

5.3 Feature descriptions

Describe actual capabilities rather than marketing promises.

Good feature descriptions explain:

* What the feature does.
* Why it matters.
* How readers can use it.

Use feature-specific examples when possible.

Group related functionality instead of producing unnecessarily long lists.

5.4 Installation

Installation instructions must be executable and repository-specific.

Document:

* Prerequisites.
* Supported installation methods.
* Required dependencies.
* Setup commands.
* Configuration steps.
* Expected completion state.

If multiple installation methods exist, organize them clearly.

Do not invent package manager commands or distribution packages.

5.5 Quick start

Help readers achieve their first successful result quickly.

A good quick start contains:

1. Installation or setup.
2. Minimal configuration.
3. A working command or code example.
4. Expected output or behavior.
5. A link to advanced documentation.

Prefer copyable examples over lengthy explanations.

5.6 Usage examples

Examples must reflect real interfaces.

Use appropriate syntax highlighting.

Include:

* Common use cases.
* Real command-line examples.
* API calls.
* Configuration examples.
* Expected output.
* Important parameters.

Avoid examples that reference nonexistent functions, options, files, or commands.

5.7 Architecture and project structure

For substantial projects, explain the organization.

A directory overview should describe important files and their responsibilities.

Do not list every file without explaining why its location matters.

Architecture diagrams should clarify relationships, data flow, or system boundaries.

5.8 Configuration

Document configuration using accurate names and values.

Include:

* Environment variables.
* Configuration files.
* Required settings.
* Optional settings.
* Default behavior.
* Security considerations.

Never include actual credentials, tokens, or secrets.

5.9 Troubleshooting and FAQ

Address realistic problems.

Use concise question-and-answer sections.

Prioritize:

* Installation failures.
* Missing dependencies.
* Configuration errors.
* Common runtime problems.
* Platform-specific issues.
* Known limitations.

Do not manufacture problems or solutions.

6. Writing standards

6.1 Technical writing

* Use clear, precise language.
* Prefer active voice.
* Keep paragraphs focused.
* Use descriptive headings.
* Explain technical terminology when needed.
* Keep terminology consistent.
* Use American English unless project conventions require otherwise.
* Use sentence case for headings.
* Prefer concrete information over promotional language.

6.2 Technical accuracy

Check:

* Command spelling.
* File paths.
* Package names.
* API signatures.
* Environment variable names.
* Version requirements.
* Code syntax.
* Output examples.
* Internal and external links.

Documentation must match the implementation.

6.3 Markdown quality

Use GitHub Flavored Markdown.

Maintain:

* Logical heading hierarchy.
* Consistent code fences.
* Correct language identifiers.
* Valid relative links.
* Descriptive link labels.
* Meaningful image alt text.
* Proper list indentation.
* Readable tables.

Use a table of contents when the document is sufficiently long to benefit from one.

Avoid unnecessary HTML when Markdown provides an equivalent.

7. Project-specific README strategies

Adapt the information architecture to the project category.

Project category	Documentation priorities
CLI tools	Installation, commands, flags, terminal demos
Libraries	Installation, API, examples, compatibility
Frameworks	Concepts, architecture, quick start, guides
Web applications	Screenshots, features, setup, configuration
APIs	Authentication, endpoints, requests, responses
Developer tools	Workflows, integrations, examples
Security tools	Scope, authorization, setup, responsible usage
Open-source platforms	Features, deployment, architecture, contributions
Games	Gameplay, screenshots, controls, requirements
AI projects	Capabilities, models, setup, limitations

Never force an unrelated project into a generic SaaS README layout.

8. Reference-driven design

Use professional open-source repositories as sources of presentation and documentation inspiration.

Primary references

zoxide
https://github.com/ajeetdsouza/zoxide

Study:

* Strong project introduction.
* Concise presentation.
* Demonstration-first approach.
* Installation organization.
* Documentation navigation.

size-limit
https://github.com/ai/size-limit

Study:

* Clear value proposition.
* Practical examples.
* Installation instructions.
* Feature explanations.
* Developer-oriented documentation.

joe
https://github.com/karan/joe

Study:

* Memorable identity.
* Focused introduction.
* Straightforward usage documentation.

GitHub Changelog Generator
https://github.com/github-changelog-generator/github-changelog-generator

Study:

* Usage examples.
* Feature organization.
* Output demonstrations.
* FAQ and documentation structure.

Amplication
https://github.com/amplication/amplication

Study:

* Large-project documentation.
* Navigation and information hierarchy.
* Community and contribution presentation.

PostHog
https://github.com/PostHog/posthog

Study:

* Strong project presentation.
* Distinctive visual elements.
* Screenshots and demonstrations.
* Clear navigation.

GitPoint
https://github.com/gitpoint/git-point

Study:

* Visual identity.
* Screenshots.
* Feature presentation.
* Platform-specific instructions.

Click
https://github.com/pallets/click

Study:

* Technical writing.
* Developer onboarding.
* Structured documentation.
* Practical examples.

FileShot
https://github.com/FileShot/FileShotZKE

Study:

* Security-oriented documentation.
* Technical implementation explanations.
* Browser compatibility.
* Security considerations.

Python Game Server
https://github.com/feberts/python-game-server

Study:

* Architecture visualization.
* Project explanation.
* Focused technical documentation.

These references are inspiration, not mandatory layouts. Their current content should be inspected before making project-specific comparisons.

9. README anti-patterns

Reject the following when they do not serve a clear purpose:

Content problems

* Generic project descriptions.
* Unsupported feature claims.
* Fake installation commands.
* Missing quick-start instructions.
* Repeated explanations.
* Unnecessary walls of text.
* Unexplained technical jargon.
* Empty marketing language.
* Outdated examples.

Presentation problems

* Excessive badges.
* Random emoji collections.
* Decorative banners without purpose.
* Huge headings that displace useful content.
* Screenshots with no explanatory value.
* Broken image references.
* Excessive centered text.
* Too many collapsible sections.
* Unnecessary tables.
* Inconsistent formatting.

Documentation problems

* Incorrect file paths.
* Broken links.
* Inconsistent command examples.
* Missing prerequisites.
* Unverified API examples.
* Unsupported compatibility claims.
* Missing security information where relevant.

Removal test: If a section does not help readers understand, evaluate, install, use, or contribute to the project, reconsider whether it belongs.

10. Verification workflow

A professional README must be reviewed, not merely generated.

10.1 Content verification

* [ ]	Project description matches the actual implementation.
* [ ]	All advertised features exist.
* [ ]	Installation instructions match the repository.
* [ ]	Commands and examples are accurate.
* [ ]	Configuration names are correct.
* [ ]	Requirements are documented.
* [ ]	Limitations are disclosed.
* [ ]	License information is correct.

10.2 Link verification

* [ ]	Internal repository links resolve.
* [ ]	External documentation links resolve.
* [ ]	Badge destinations are correct.
* [ ]	Image paths resolve.
* [ ]	Anchors work.
* [ ]	Navigation links point to the correct sections.

10.3 Presentation verification

* [ ]	Opening section communicates project identity.
* [ ]	Content hierarchy is logical.
* [ ]	Sections are easy to scan.
* [ ]	Code blocks have correct language identifiers.
* [ ]	Tables remain readable.
* [ ]	Images have meaningful alternative text.
* [ ]	Formatting renders correctly on GitHub.
* [ ]	The document works on narrow screens.

10.4 Practical verification

Where possible:

1. Execute documented installation commands.
2. Run quick-start examples.
3. Validate configuration examples.
4. Compare API examples against actual interfaces.
5. Inspect rendered Markdown.
6. Fix discovered issues.
7. Recheck the final result.

If a command cannot be executed, report that it remains unverified.

Never claim successful testing without evidence.

11. Deliverable standards

When creating a README:

* Produce the complete README.md.
* Preserve correct existing project information.
* Use relative links for repository files.
* Keep examples copyable.
* Use real visual assets where available.
* Avoid unnecessary external dependencies.
* Match the documentation depth to project complexity.
* Maintain compatibility with GitHub rendering.
* Avoid introducing unsupported claims.

When improving an existing README:

* Preserve useful information.
* Remove duplication.
* Correct inaccurate documentation.
* Improve navigation and hierarchy.
* Improve presentation without sacrificing readability.
* Avoid rewriting correct material merely for stylistic reasons.

For large projects, consider moving detailed guides into a docs/ directory rather than making the root README excessively long.

12. Final quality standard

Evaluate the finished README against these dimensions:

Dimension	Expected result
Accuracy	Grounded in the actual repository
Clarity	Immediately understandable
Identity	Distinctive and recognizable
Navigation	Easy to explore
Installation	Practical and reproducible
Examples	Correct and useful
Presentation	Consistent and polished
Accessibility	Readable and navigable
Maintainability	Easy to update
Honesty	No fabricated claims

A README is ready when a new visitor can understand the project, evaluate its relevance, and reach a working first use without unnecessary confusion.

Final principle: Make the project understandable before making the README impressive. Accuracy earns trust; thoughtful presentation makes people want to explore; excellent documentation helps them stay.