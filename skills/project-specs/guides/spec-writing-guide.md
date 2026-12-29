# Spec-writing guide

Shared instructions for creating, adopting, and updating specs. Read subject guides as needed. Templates define canonical structure for new documents and explicitly requested structural alignment. Structural reviews use them as comparison targets. Targeted edits and resumed drafts preserve existing structure. The `project-specs` skill bundles the guides and templates.

Specification-authoring work covers specs, associated schemas, shared domain terminology, and project instructions. Use a direct request or the `project-specs` skill to edit requirements or review alignment. Ordinary coding follows the project instructions. Application changes, migrations, commits, and publication each need corresponding authorization. Edit project output, not installed resources. Follow planning and read-only restrictions and draft in conversation when writes are unavailable.

## Establish context

Read project instructions and use the specification map to locate sections relevant to the task. Follow references only as needed to understand applicable requirements; reuse context already read unless it has changed. Check for changes before relying on previously read content when freshness is uncertain. Identify the project root, requested application or domain, specification owners and locations, and existing user edits. Default to `specs/` and a root `AGENTS.md` for new projects; preserve compatible existing layouts.

Follow the [overview guide](overview-guide.md) for product context. Default to `specs/overview.md` and respect existing owners. Use the README as evidence when relevant. Create detailed specs as decisions or supported findings call for them. Use the full blank set when the user asks for a scaffold.

Resume drafts and preserve settled requirements outside the requested change. Do not reset documents to templates. If another documentation system owns requirements, agree how to reference it or transfer ownership before creating a competing source.

## Follow the template structure

Use the templates as outlines for new documents and requested structural alignment. Keep the order, headings, field names, and formats of the parts you use. Preserve the required product description and target audience in the overview, the behavior capability YAML fields, and schema links for application-owned data.

- Include a section or field when it records a requirement, useful evidence, or a consequential exception. Omit empty sections, unused fields, instructions, and placeholders from filled documents. Keep the full scaffold for explicit blank-template requests.
- Record consequential exclusions and unresolved requirements in the relevant detailed specs. Keep unanswered product questions in chat. Never hide missing decisions by treating them as irrelevant.
- Give each decision one home. Link to shared rules or contracts instead of repeating them. Keep necessary exceptions and rationale. Skip editing history and filler. If a requirement cannot fit, explain the gap and ask before extending the structure.

For targeted updates and resumed drafts, preserve existing structure, including known generated drift. Do not normalize headings, tables, or unrelated formatting merely because they differ from templates. If the structure prevents clearly expressing the requested requirement, explain the specific obstacle and resolve only that issue. Ask before replacing custom or uncertain-origin structure unless already authorized; a timestamp or unfamiliar formatting alone does not establish authorship. Continue independent content work while that decision is pending. Preserve settled requirements, user content, caveats, evidence, open questions, and useful source references. Never reset a document to a blank template.

Check canonical conformance for new documents and explicitly requested structural work independently from requirement completeness and implementation verification. A structural review reports deviations; it does not authorize rewriting documents. During authorized alignment, repair links and routing after moves and preserve content. Explicit user instructions take precedence; retain approved structural exceptions.

## Choose the workflow by the source of requirements

| Situation | Workflow |
| --- | --- |
| The user wants to describe what the product should do, with or without existing code | Create specs from user intent, then assess existing implementation against settled requirements |
| The user wants to document what existing code already does | Adopt specs from implementation evidence, checking defects and uncertain intent |
| Established specs need changed requirements or an implementation comparison | Revise requirements without implementation, or report alignment findings; preserve requirements when code needs fixing |

Each workflow writes to the same project files. Resume unfinished work using its original source of requirements. Preserve established decisions during targeted changes. Ask which source the user wants only when the request leaves it ambiguous and the answer affects the result. An explicit request to describe current behavior selects implementation evidence, even if specs already exist. Preserve any conflicting agreed requirements and report the difference.

## Ask and save decisions

For intent-led creation, establish purpose, users, outcomes, scope, and constraints before infrastructure, even when code exists. Inspect existing documentation ownership and relevant compatibility constraints early, but do not derive desired requirements from current behavior. For adoption, inspect implementation evidence before asking about unsupported intent. For updates, read relevant sections of established specs and inspect relevant implementation. Follow decision dependencies rather than interviewing file by file.

When defining or revising shared visual decisions, follow the [visual-direction checkpoint](interface-guide.md#settle-visual-direction). Preserve supplied or previously approved choices; distinguish approval of interactions from approval of appearance.

Across creation, adoption, updates, and implementation, ask only about material decisions that inspection and supplied context cannot resolve. Ask one focused question at a time and choose each follow-up from the user's answer and remaining gaps. Do not append extra questions in prose, hide multiple asks inside one prompt, repeat answered questions, or reconfirm decisions the user already supplied. Explain tradeoffs briefly and recommend options when useful.

Use the host's in-chat question tool when available and permitted in the current mode. In Codex, prefer `request_user_input_async` with one question and no options for an open-ended answer; use `request_user_input` only when its mode and input rules permit the question. Offer choices only for a concrete decision where they help, preserving free-text answers. If no suitable tool is available, ask one short question in ordinary chat and wait for the reply.

Wait for the user's answer before asking the next question or deciding dependent requirements, including when the question tool returns asynchronously. Keep unanswered questions pending; silence and unaccepted recommendations are not decisions. Continue authorized independent work where useful, but do not proceed with work that depends on the missing answer. Save what each answer settles before choosing the next relevant question. When no material gap remains, proceed without inventing an interview.

Save settled decisions and unresolved questions progressively in their owning documents. Record confirmed purpose, audience, and any agreed principles in the overview. Raise missing product context in chat. On pause, leave a usable draft and the next decision. On resume, read saved decisions and gaps before asking more questions.

## Manage unresolved decisions

The overview never includes an `Open Questions` section. In detailed specs, include it last only while questions or coverage gaps remain. Keep it outside code fences. State each gap, its impact, and any useful evidence or options. Include owners or dates only when known. Move resolved decisions into the relevant section and remove empty question lists.

Settled requirements apply within their scope. Block only work that depends on missing decisions. During read-only reviews report gaps in chat.

Do not add document-level Draft/Ready status labels to new specs. Leave legacy labels untouched during targeted edits and resumed drafts; report them during structural reviews and remove them only during authorized structural alignment without altering requirements.

## Assign information ownership

The overview, four detailed specifications, and supporting schemas divide ownership as follows:

| Specification or supporting schema | Owns |
| --- | --- |
| [Overview](overview-guide.md) | Product description, target audience, and optional product principles |
| [Engineering](engineering-guide.md) | System context, external integrations, internal architecture, technology stack, and architectural constraints |
| [Data model](data-model-guide.md) | Stored-data semantics, ownership, lifecycle, and invariants |
| Supporting schemas (optional, linked from the data model) | Separately defined data structures and constraints in an appropriate schema format |
| [Behavior](behavior-guide.md) | Capabilities, initiating sources, preconditions, and observable effects |
| [Interface](interface-guide.md) | Design direction, design tokens, shared interactions, and accessibility |

Keep each fact in one authoritative place; follow references to other specs, API contracts, and architectural decisions. Preserve exact capability names across specs. Create spec-owned schema files for application-owned structured data following the [data model guide](data-model-guide.md#keep-schema-ownership-unambiguous), even when executable contracts already exist. Link implementation evidence and enforcement separately; do not substitute code references for the schema or create empty schema directories or placeholder files. Guide examples are illustrations, not product defaults.

Compare requirements directly with code, tests, configuration, and observed outcomes. If verification instructions or results exist, use them as additional evidence. Check whether a mismatch comes from the implementation or an outdated check. No separate skill, feature map, or verification report is required.

## Use and maintain domain terminology

The glossary is a shared vocabulary reference. Use it across all five specs. Keep definitions out of the overview and leave permissions, validation, workflows, storage fields, and implementation decisions in their owning documents.

1. Check the project root for `GLOSSARY-MAP.md` first. Follow its links to the relevant contexts, keeping distinct meanings separate. If the destination is ambiguous or missing from the map, clarify it before writing. Never create a competing root glossary in a mapped project.
2. Otherwise use the root `GLOSSARY.md` or the project's established glossary location. If absent, continue normally. Create the root file using the [glossary template](../templates/GLOSSARY.md) only when the first meaningful term is settled or a complete blank scaffold is explicitly requested. Keep the glossary outside `specs/`.
3. Preserve existing entries, structure, and contributions from other tools. Check synonyms before adding a term. Use the preferred spelling consistently. For new entries under `## Language`, use a bold term followed by a colon, a short definition, bold references to other terms, and an optional `_Avoid_` line for established alternatives. Omit generic technical vocabulary and speculative synonyms.
4. In new root agent instructions, group Specification Map and Working Rules under Specifications. Place Reference Documents after that section with the applicable glossary or map. If neither exists, keep the creation guidance without a dangling reference. Add the reference when creating the file. Respect existing equivalent instructions and explicit limits on which files may change.

| Workflow | How to handle terms |
| --- | --- |
| Create | Record a domain concept when its meaning is agreed. Do not interrupt discovery for ordinary words. |
| Adopt | Use consistent evidence from the project. Resolve ambiguous or contradictory usage with the user before defining a term. |
| Revise | Update affected definitions and references for authorized terminology changes. Ask before changing an established meaning or preferred name without approval. A terminology edit alone does not authorize code or schema changes. |
| Review | Compare terminology across the glossary, specs, and implementation. Cite gaps or conflicts in chat. Never create or edit files during a review. |

## Support ordinary coding

Merge the [project approval rules](../templates/AGENTS.md#working-rules) into the project’s root `AGENTS.md` so they apply without invoking a skill. Use the same rules when authoring or revising specs.

An explicit requirement change or delegation authorizes that decision within its stated scope. A request for a new spec or evidence-based documentation authorizes drafting from supplied decisions or inspected evidence. Preserve conflicting agreed requirements and surface discrepancies. Never infer permission from silence.

Before making an unrequested spec change or implementing an exception, identify the owning spec and explain the difference. This applies to additions even when no existing line contradicts them. Ask one focused question and wait for the decision. Continue independent work. For example, “The requested blue is outside the palette in `interface.md`. Should I use the existing primary token or add this shade to the design system?”

Judge a change by its effect on agreed decisions, not its size. Local variations that preserve requirements and introduce no shared rule can proceed. For colors use the approved palette and its documented derivations only. Moving a button or extracting a helper needs no spec edit. Introducing an unapproved token, storage field, business capability, or architectural dependency needs a decision first. Once authorized, synchronize affected specs, schemas, code, and checks within the requested scope.

## Interpret evidence

For adoption or implementation comparison, inspect relevant code, tests, migrations, configuration, and docs. Cite project-relative paths for non-obvious or disputed findings. Distinguish observed behavior, established intent, and unresolved interpretation; tests alone do not prove intent. Do not read secrets, access production data, or run migrations just to document the project.

Adoption records supported current behavior. Put suspected defects and contradictions in Open Questions rather than endorsing or silently redesigning them. For confirmed defects, record intended behavior and the remaining implementation deviation.

Resolve drift through explicit user intent or established decisions. Preserve settled requirements while replacements are ambiguous, and ask about the difference. Code is not automatically authoritative over specs, and a documentation change alone does not resolve an implementation deviation.

## Compare implementation with intended specs

After intent-led creation has settled the target requirements for the agreed scope, compare the existing implementation against those requirements. Use the same comparison for updates that assess alignment. Inspect relevant behavior, data, interface, and engineering constraints; do not assume a passing feature test covers all four.

Report verified matches, partial matches or conflicts, missing functionality, and unverified areas in chat with spec references, useful source paths, verification evidence, and remaining work. Keep inspection and verification limits explicit; do not create a replacement tracking document. Unresolved requirements and coverage questions belong in the owning specs, not an implementation backlog.

Preserve matching implementation. Describe changes needed for gaps without implementing them during spec authoring or weakening requirements to fit the code. Existing features omitted from the target specs need a scope decision; omission alone authorizes neither deletion nor inclusion. Raise unresolved scope in chat and record specific gaps in the affected detailed spec. Surface stored-data, API compatibility, and migration implications for decisions rather than treating existing implementation choices as mandatory requirements.

## Merge shared project files

Treat the project’s root `AGENTS.md` and `README.md` as shared files. Installation and upgrades leave them untouched. During creation or adoption, establish the applicable routing and rules. During a revision, touch only files affected by the request. Leave personal instructions and global settings alone.

1. Read the current files before editing. Respect changes by users and other tools, including renamed headings, moved guidance, and deliberate deletions. Recheck if the files changed while drafting. Never restore an earlier copy over newer edits.
2. For a new project, use the [agent instructions template](../templates/AGENTS.md). Edit the README only on explicit request. When a file already exists, match its structure and wording. Preserve its title, ordering, comments, formatting, unrelated sections, and blocks managed by other tools.
3. Look for equivalent instructions anywhere in the file. Reuse them even if their wording differs. Correct stale spec paths in place and insert missing rules beside related guidance. Only when there is no natural home, append a concise section for the missing material. Never append the entire template or duplicate a heading.
4. Map only existing destinations using project-root-relative paths. Map product context to the overview when present. Preserve explicit legacy ownership until a migration is authorized. Keep technical and product decisions in their owning documents. Preserve project-specific workflows, tracking files, and instructions from other skills.
5. If an existing instruction contradicts an agreed requirement, cite both locations, explain the practical impact, and ask which should change unless the user already resolved it. Leave the disputed text and dependent work untouched. Do not add a competing rule elsewhere. Continue independent edits.
6. Respect deliberate removal of a file or section. If its absence blocks the requested work, ask before restoring it unless restoration was requested. Check the diff for unrelated changes and confirm a second run would add nothing.

- Keep shared project rules in `AGENTS.md`. For Claude Code, preserve existing `CLAUDE.md` instructions and add `@AGENTS.md` only if equivalent routing is absent; adjust the path for nested files. Create a minimal importing `CLAUDE.md` only when requested or needed by the active host. Avoid duplicate rules or imports.

## Review the result

Check glossary routing, duplicate definitions, and consistent terminology. Review product context and affected detailed specs together for consistent purpose, audience, and principles, as well as ownership, capability references, schema links, shared interaction rules and outcome coverage, and unresolved decisions. Check instruction-map paths and scope, preservation of existing instructions, and that reruns would not add duplicates. Validate every behavior YAML block and linked schema file with available tools appropriate to their formats where possible; distinguish parser checks from manual review.

For new documents and requested structural work, compare canonical sections, hierarchy, ordering, repeated fields, and applicability with templates. Report structural review findings without automatic repairs. For targeted updates and resumed drafts, verify that unrelated structure and formatting remain intact; resolve only obstacles to expressing the requested change. During authorized structural alignment, verify content preservation and relocated links before claiming conformance. Inspect the diff and remaining placeholders. For reviewed visual scope, check concrete design-token coverage and the basis for treating appearance as settled using the [interface review](interface-guide.md#review-coverage). Report changed files, reviewed coverage, open product questions, material gaps, and implementation implications, including unresolved deviations. Do not claim complete coverage after sampling a large project.
