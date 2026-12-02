---
name: documentation-blueprint
description: Universal living-documentation skill. Use when creating, restructuring, reviewing, or updating README files, guides, API docs, architecture docs, runbooks, examples, changelogs, ADRs, project maps, or other technical documentation; after a code or behavior change; when docs are stale or hard to find; or when deciding what belongs in documentation. Start from reader intent and evidence, choose a proportionate document type, preserve traceability to the system, and validate examples, links, and operational claims without forcing a rigid template.
---

# Documentation Blueprint

Make documentation useful at the moment a reader needs it. Documentation is a maintained product interface: it should help a specific reader complete a task, understand a system, look up a fact, or make a decision. Do not create prose merely to increase coverage. Prefer a small accurate document over a large aspirational one.

## Scope and boundaries

Use this blueprint for project documentation, user and developer guides, API/reference material, architecture descriptions, ADRs, runbooks, examples, onboarding, changelogs, and documentation information architecture. It complements [Codebase Blueprint](https://github.com/happycloudwtf/codebase-blueprint) for repository placement, [Feature Blueprint](https://github.com/happycloudwtf/feature-blueprint) for behavior, [UI Consistency Blueprint](https://github.com/happycloudwtf/ui-consistency-blueprint) for UI guidance, and [API Contract Blueprint](https://github.com/happycloudwtf/api-contract-blueprint) for caller-visible guarantees.

Do not turn every implementation detail into prose. Do not use generated API output as a substitute for task guidance, or an ADR as a changelog. Do not claim a command works until it has been run in a representative environment. Do not impose every architecture section on a small project.

## Workflow

### 1. Find the reader and job

Before writing, inspect the repository, existing docs, manifests, source of truth, recent changes, generated-doc configuration, and link/navigation structure. Identify:

- reader, prerequisite knowledge, and moment of need;
- job to be completed or question to be answered;
- authoritative source and likely change owner;
- scope, supported versions, platform, and security sensitivity;
- evidence available and what must be tested.

State the document's job in one sentence. If no reader or job can be named, do not add the document yet; improve discoverability or ask for context.

### 2. Choose the lightest useful form

Use the four Diátaxis modes as a navigation aid, not a rigid taxonomy ([Diátaxis](https://diataxis.fr/)):

- **Tutorial:** a safe, guided learning experience with a known outcome;
- **How-to:** a focused path for a reader who needs to accomplish a task;
- **Reference:** precise, complete facts, options, contracts, and constraints;
- **Explanation:** context, rationale, trade-offs, and conceptual models.

A document may link to another mode, but do not mix goals so heavily that a reader cannot tell what to do. Put short orientation and next steps near the top. Use headings, examples, tables, diagrams, and warnings only when they improve retrieval or understanding.

### 3. Document systems at useful levels

For architecture, start with context and scope, then describe only the containers, components, dependencies, interfaces, data flows, constraints, and deployment concerns needed by the audience. The [C4 model](https://c4model.com/diagrams) says the system context and container views are sufficient for many teams; do not draw all four levels by default. Use [arc42](https://docs.arc42.org/home/) as a checklist of possible concerns, not a form to fill.

Record important, expensive, risky, or contentious choices as ADRs. Adapt the [MADR](https://adr.github.io/madr/) / [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) idea: capture context, decision, alternatives, consequences, and status so a future reader can revisit the reasoning. Keep the ADR focused on why and trade-offs; keep step-by-step operation elsewhere.

For code and APIs, explain the contract at the boundary: inputs, outputs, errors, authentication, compatibility, examples, limits, and failure behavior. Link generated reference to hand-written task guidance. For runbooks, include detection, preconditions, safe commands, expected output, rollback/escalation, and verification.

### 4. Write for maintenance

Prefer concrete language, active voice, stable headings, meaningful link text, and examples that reflect real commands and data. Mark version, audience, ownership, status, and last verification when staleness would be costly. Use a single source of truth; link rather than duplicate. Separate generated content from curated explanation and make generation reproducible.

Adapt the [Context Engineering Kit Docs workflow](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/docs): audit existing material, prioritize gaps that block a real task, update the smallest useful set, then verify. When behavior changes, update the nearest relevant docs in the same change when possible. Search for old names, commands, screenshots, URLs, and claims. Remove or correct contradictions instead of adding another page. Avoid dates and version claims that cannot be maintained.

### 5. Validate observable usefulness

Validation has two parts:

1. **Technical truth:** run commands and examples in a clean or representative environment; validate links, anchors, code formatting, schemas, diagrams, generated output, and version-specific behavior.
2. **Reader success:** have a fresh reader or agent follow the path from the entry point and complete the stated task; check that prerequisites, expected output, recovery, and next steps are present.

Use repository checks where available (Markdown lint, link checker, docs build, API contract tests, doctests, example tests). Treat a green linter as necessary hygiene, not proof that the docs solve the reader's problem. Record the test command, environment/version, and observed result for claims that matter. Label checks you could not run and why; never present a static review as a successful walkthrough. Test risky runbook steps only against a sandbox or disposable fixture; use a tabletop review when execution is not safe.

## Review questions

- Is the intended reader and job obvious within the first few lines?
- Can a reader find this from the project entry point and navigate onward?
- Does each instruction have prerequisites, an expected result, and recovery when relevant?
- Are examples copyable, safe, minimal, and tested?
- Is terminology, naming, version scope, and source of truth consistent?
- Does the document distinguish fact, recommendation, assumption, and decision?
- Does the amount of detail fit the risk and change frequency?
- Does the architecture explanation show relationships and rationale, not just boxes or folder lists?
- What will break when the code changes, and who will notice?

## Outputs

For a new document, provide the chosen mode, reader/job, location, links from existing entry points, and validation evidence. For a documentation review, report stale, missing, misleading, inaccessible, or undiscoverable content with location, reader impact, severity, and a concrete check. For an ADR, include status and consequences, and link affected implementation/docs. Keep templates optional: use the repository's convention when one exists and omit sections that have no useful content.

## Manual scenario checks

Adapt these to the change:

- **Fresh-reader path:** start at the README or docs index in a clean checkout and follow the stated task; note every missing prerequisite, ambiguity, dead link, and unexpected result.
- **Copy/paste example:** run each changed command with the documented versions and sample inputs; compare actual output and failure behavior with the text.
- **Change trace:** change a public option, route, name, or behavior; search for old references and verify the relevant guide, reference, changelog, and ADR are either updated or intentionally unchanged.
- **Architecture orientation:** ask a new contributor to explain system context, major containers, key dependencies, and one important decision using only the docs; fill only the gaps that block understanding.
- **Operational recovery:** simulate the documented failure or alert at a safe scope; verify detection, diagnosis, rollback/escalation, and post-checks are actionable.
