# Engineering Spec

## System Context

[Describe who uses the system and what crosses its boundary.]

<!-- Show the system as one node. Include only meaningful actors and external systems. -->

```mermaid
flowchart LR
    Actor["Actor"] -->|Interaction| System["System"]
    System -->|Integration| External["External system"]
```

### External Systems

| System | Purpose | Integration |
| --- | --- | --- |
| [system] | [responsibility] | [contract or protocol] |

## Internal Architecture

[Summarize the architecture and how the main components collaborate.]

<!-- Show only meaningful internal boundaries. Omit either diagram when it adds no information. -->

```mermaid
flowchart LR
    A["Component A"] -->|Interaction| B["Component B"]
```

### Components

| Component | Responsibility |
| --- | --- |
| [component] | [what it owns] |

## Technology Stack

| Area | Technology | Purpose |
| --- | --- | --- |
| [area] | [technology and relevant version] | [why it is used] |

## Architectural Constraints

- [decision that limits implementation choices and its reason]

## Open Questions

- [unresolved architectural decision and its impact]
