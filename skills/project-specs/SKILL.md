---
name: project-specs
description: Create project specs from user intent, document an existing application from evidence, revise specific requirements, or review code against agreed specs.
---

# Project Specs

This skill works on its own. Use project files and available checks directly. Other skills and verification reports are optional.

Read the [shared writing guide](guides/spec-writing-guide.md) for evidence, document ownership, structure, and project routing. Use the project’s existing paths and instructions. Follow the request to choose the workflow, including when code and settled specs already exist. Ask which baseline to use only when it would change the result and the request does not resolve it.

Treat agreed specs and schemas as authoritative. Follow the [approval rules](templates/AGENTS.md#working-rules) for additions, exceptions, and changes. A request to implement a feature leaves unrelated decisions intact.

Use the [shared glossary](guides/spec-writing-guide.md#use-and-maintain-domain-terminology) in every workflow. Follow `GLOSSARY-MAP.md` when present. Capture settled terms during creation, adoption, and revision. Report terminology conflicts without edits during review. No companion skill is required.

## Define intended behavior

If the user has not described the product, ask what they want it to do. Otherwise, start with the next material gap. Establish purpose, users, scope, and constraints in decision order. Ask one focused question at a time, follow the [question flow](guides/spec-writing-guide.md#ask-and-save-decisions), and record settled decisions as you go. For a visual UI, use the [visual-direction checkpoint](guides/interface-guide.md#settle-visual-direction).

Use existing code to understand feasibility and compatibility. Once intended requirements for the requested scope are settled, compare any existing implementation against them. Surface gaps and existing behavior omitted from the scope so the user can decide what belongs.

## Document current behavior

Inspect the relevant entry points, code, tests, schemas, and configuration before asking about intent. Start with a manageable scope and record what you inspected. Draft supported behavior and cite useful source paths. Ask about material intent the evidence leaves unclear. Record contradictions and suspected defects as open questions. When a defect is confirmed, record the intended behavior and the implementation gap.

## Revise or review existing specs

For a requested revision, read the relevant sections and linked files. Apply supplied decisions to their owning specs and schemas. Preserve unrelated requirements and the existing document structure. Ask only about material unresolved decisions, including any compatibility or migration implications. When the user requests a clearly scoped spec edit without established documents, write the matching spec using their stated intent.

For an alignment review, compare the agreed requirements to the implementation and report matches, deviations, missing behavior, and verification limits in chat. Use the templates only as comparison targets for a requested structural review. Review requests leave project files as they are. A request for spec edits authorizes documentation changes. Application changes belong to an implementation request.

## Save the relevant files

Create only the files and sections needed for the requested scope. Use the [overview](templates/overview.md) for the required product description and target audience. Include agreed product principles when available. Follow the [overview guide](guides/overview-guide.md) and raise unresolved product questions in chat. Reserve Open Questions sections for the four detailed specs.

Use `specs/` by default for the overview and four detailed documents. Use [behavior](templates/behavior.md) for observable outcomes [grouped by feature](guides/behavior-guide.md#group-capabilities-by-feature), [data model](templates/data-model.md) for data semantics and schema links, [engineering](templates/engineering.md) for system context, internal architecture, technology choices, and architectural constraints, and [interface](templates/interface.md) for design direction, tokens, shared interactions, and accessibility. Refer to their focused guides through the shared writing guide. Follow the [engineering guide](guides/engineering-guide.md) to choose context and internal Mermaid diagrams independently. Resume existing drafts where they are.

For an explicit request for blank templates, copy the missing overview and detailed templates into the specs directory, preserve existing files, and add the routing map without a discovery interview. For a complete blank scaffold only, include the root [glossary template](templates/GLOSSARY.md) if there is no existing glossary or map. Add [schema files](guides/data-model-guide.md#keep-schema-ownership-unambiguous) when a real application-owned data structure needs documenting.

Follow the [shared-file merge rules](guides/spec-writing-guide.md#merge-shared-project-files) for `AGENTS.md`. Leave `README.md` untouched unless the user requests a README edit. Use the [agent instructions template](templates/AGENTS.md) for new files. For existing files, reuse equivalent content, add only missing guidance, and surface unresolved conflicts before editing disputed text. Map only existing destinations. This makes direct requests such as “update `behavior.md` to allow guest checkout” work in later chats without a required skill invocation. Review the changed files, affected links, and unresolved decisions before reporting the result.
