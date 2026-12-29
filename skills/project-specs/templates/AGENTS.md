# Agent Instructions

## Specifications

### Specification Map

<!-- Include only existing destinations; preserve the project’s actual paths. -->

- `/specs/overview.md` — Product description, target audience, and agreed product principles.
- `/specs/engineering.md` — System context, internal architecture, technology stack, and architectural constraints.
- `/specs/data-model.md` — Data meaning, ownership, lifecycle, and invariants.
- `/specs/schemas/` — Structures and constraints referenced by the data model.
- `/specs/behavior.md` — Capabilities, business rules, and observable outcomes.
- `/specs/interface.md` — Design direction, tokens, interaction guidelines, and accessibility.

### Working Rules

1. Treat the mapped specs and schemas as the source of truth. Read the relevant sections before changing code and reuse unchanged context.
2. Make local implementation choices freely when they preserve the agreed requirements and introduce no new shared rule. This includes rearranging a screen, choosing spacing within the approved scale, and refactoring private code.
3. Use approved colors in their intended roles. A derived shade is allowed only when the design system already defines the derivation. Ask before introducing any other color, even for a single control.
4. Ask before adding, changing, removing, or bypassing a requirement unless the user explicitly requested or approved that decision. This includes scope, behavior, architecture, stack, data models, schemas, design tokens, and shared interaction rules. A general implementation request does not authorize exceptions.
5. Cite the relevant spec, explain the proposed change or missing decision, and offer a compatible option when available. Wait before editing the spec or dependent code. Continue independent work.
6. Apply explicit decisions without asking again. Update the owning specs and schemas alongside authorized implementation and relevant tests. A spec-only request leaves code unchanged.
7. Leave specs unchanged for fixes, refactors, and UI changes that preserve requirements.
8. During alignment reviews, compare code, tests, and available evidence with agreed requirements. Report differences, open questions, and verification limits in chat. Leave files unchanged.

## Reference Documents

<!-- Keep only the applicable line. Prefer the map when present. -->

- `/GLOSSARY-MAP.md` — Follow the map to the relevant glossary. Clarify ambiguous contexts, add agreed terms there, and get approval before redefining terms.
- `/GLOSSARY.md` — Use established domain terms consistently. Add agreed definitions in the existing format and ask before redefining a term unless already authorized.
- When the first domain term is agreed, create a root `GLOSSARY.md` with a `## Language` section and replace this line with its reference.
