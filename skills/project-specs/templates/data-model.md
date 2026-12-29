# Data Model Spec

## Global Data Rules

- [rule shared across stores, such as ownership, identifiers, time or privacy]

## Storage

### [Storage Name]

- Technology: [store or provider]
- Data stored: [purpose and data categories]
- Source of truth: [Yes or No, including any limits]
- Ownership: [owner]
- Retention: [deletion or expiry rule]
- Data representation: [store-specific encoding, naming or time conventions]
- Rules: [constraints shared by stored units]

#### Schema

<!-- Link app-owned structures under schemas/ and reference provider-owned contracts directly. -->

- Format: [format and schema link]
- Version: [version]
- Implementation mapping: [runtime enforcement, evidence and consistency checks or gaps]

#### Structures

<!-- Repeat for each stored unit. Link to fields, indexes and constraints already defined in the schema. -->

##### [Structure Name]

- Purpose: [role and schema reference]
- Ownership: [exceptions to store ownership]
- Address: [key, path or resource identifier]
- Constraints: [rules the schema cannot express]
- Enforcement: [where rules are enforced]
- Access paths: [lookups outside the schema]
- Lifecycle: [creation, changes, expiry and deletion]

#### Value Schemas

- [shared value schema link and consumers]

## Cross-Structure Invariants

- [rule spanning stored units]

## Open Questions

- [unresolved decision and its impact]
