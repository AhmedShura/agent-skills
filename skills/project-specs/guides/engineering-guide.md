# Engineering guide

Use the [engineering template](../templates/engineering.md) to explain the system boundary, internal design, chosen technologies, and decisions that constrain implementation. Follow the [shared writing guide](spec-writing-guide.md#follow-the-template-structure) for scope and existing documents.

## System context

Describe the application as a single system. Show people, clients, hosts, and external services that exchange information with it. Label arrows with the interaction and use the direction of the request or data flow consistently. Leave internal components for the next view.

Use External Systems for integrations. Explain what each system provides and how the application connects to it. A library that runs inside the application belongs in the stack. A separately operated service it calls belongs here. Describe an established integration by role when no vendor has been selected.

## Internal architecture

Explain how the major parts collaborate. Show meaningful modules, processes, stores, queues, or layers and their communication. Group related parts to distinguish in-process calls from network boundaries. For each component, state its responsibility once. Avoid inventories of classes, endpoints, or directories.

Choose each Mermaid diagram independently. Include a context diagram when actors or integrations clarify the boundary. Include an internal diagram when several parts interact. A single-purpose tool may need neither. Omit empty tables and sections. Replace sample nodes and arrows with project-specific names and relationships. Keep names consistent between views and tables.

## Technology stack

Group technologies by the job they perform. Include agreed runtimes, frameworks, libraries, storage, infrastructure, external providers, and testing tools where relevant. Record versions when they affect compatibility. Explain the purpose of each choice without copying the dependency list. Link existing contracts where useful.

For intended designs, record agreed choices only. When documenting an existing system, cite evidence for observed choices and flag any uncertainty about intent. Never infer a vendor from an example or treat an installed package alone as an architectural decision.

## Architectural constraints

Keep decisions that affect boundaries, compatibility, trust, resilience, or dependency direction. State the consequence for implementers. Keep product permissions in behavior, data semantics in the data model, and presentation in the interface.

Hosting and testing choices belong in the stack when settled. Capture deployment or test isolation requirements here only when they constrain architecture. Leave setup steps, commands, test cases, and release procedures in their existing project resources. Preserve existing requirements during edits and link to their owners when available.

## Review

Trace a representative interaction through both views where present. Check that arrows, component responsibilities, external contracts, technology choices, and constraints agree. Check Mermaid syntax when tooling is available. Record consequential unknowns using the [shared open-question rules](spec-writing-guide.md#manage-unresolved-decisions).
