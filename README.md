# Documentation Blueprint

An agent-agnostic skill for useful, discoverable, accurate living documentation. It helps choose the right document form, explain systems at a proportionate level, record decisions, keep docs synchronized with code, and validate both examples and reader success.

## Install

### `npx skills`

```bash
npx skills add happycloudwtf/documentation-blueprint
```

### Manual

Copy `SKILL.md` into the skills directory supported by your agent, such as `.claude/skills/documentation-blueprint/`, `.agents/skills/documentation-blueprint/`, or `.github/skills/documentation-blueprint/`.

Browse the full collection in the [Blueprint catalog](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md). Nearby skills include [Codebase Blueprint](https://github.com/happycloudwtf/codebase-blueprint), [Feature Blueprint](https://github.com/happycloudwtf/feature-blueprint), [UI Consistency Blueprint](https://github.com/happycloudwtf/ui-consistency-blueprint), [API Contract Blueprint](https://github.com/happycloudwtf/api-contract-blueprint), and [Observability Blueprint](https://github.com/happycloudwtf/observability-blueprint).

## Activation example

> Use Documentation Blueprint after this API change. Find the source of truth, update the task guide and reference only where needed, test every changed example, and report stale links or claims.

## Research and adaptations

- [Context Engineering Kit Docs](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/docs): adapted living documentation, documentation debt reduction, user-task prioritization, automation where it adds value, and link/example validation.
- [Diátaxis](https://diataxis.fr/): adapted tutorial, how-to, reference, and explanation as reader-intent modes without treating them as rigid templates.
- [C4 model](https://c4model.com/diagrams): adapted proportionate context/container/component/code views; most projects need fewer views than the full model.
- [arc42](https://docs.arc42.org/home/): adapted architecture concern prompts, including context, solution ideas, patterns, and deployment, as a checklist rather than a mandatory form.
- [MADR](https://adr.github.io/madr/) and [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions): adapted focused ADRs that preserve context, alternatives, consequences, and status.

## Manual smoke check

Start from the README in a clean checkout, follow one changed task end to end, run every changed command/example, check links and anchors, then search for old names or claims. Record the environment and observed result.

## License

MIT. See [LICENSE](./LICENSE).
