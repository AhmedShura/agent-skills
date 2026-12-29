# Overview guide

Use the [overview template](../templates/overview.md) for product context in `specs/overview.md`. Write for someone encountering the product for the first time.

- **Product description (required).** Under the product name, explain in a few sentences what the product does, the problem it solves, and why it matters.
- **Target Audience (required).** Describe the people the product serves and their needs. Leave roles and permissions in the behavior spec.
- **Product Principles (recommended).** Include agreed principles that guide tradeoffs. Prefer specific guidance such as “Keep the original post visible while people read replies” over “Make it intuitive.” Omit the section when no principles are established. Never invent principles to fill the template.

Keep the overview short. Feature inventories duplicate behavior. Leave detailed rules and agreed exclusions with the relevant detailed specs. Omit scope, non-goals, glossary, and open-question sections.

During adoption, use evidence from existing documentation and code. Ask about missing purpose or audience in chat before treating the overview as complete. Record confirmed information as it becomes available. Keep unresolved product questions in chat and route concrete requirement gaps to the relevant detailed spec.

Leave the project README unchanged unless the user requests a README edit. Respect existing documentation ownership. When moving context from a legacy source, preserve unrelated content and agreed requirements and follow the [shared writing guide](spec-writing-guide.md#merge-shared-project-files).
