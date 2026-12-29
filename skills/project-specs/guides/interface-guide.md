# Interface guide

Use the [interface template](../templates/interface.md) to record shared design decisions, interaction conventions, and accessibility requirements. Follow the [shared writing guide](spec-writing-guide.md#follow-the-template-structure) for scope and existing documents.

During authorized UI work, choose and refine layouts, screens, components, navigation, labels, and local states directly within the agreed requirements. Leave those details in the implementation. Preserve explicitly agreed exceptions, including existing screen-specific requirements. Ask before changing them.

## Settle visual direction

When establishing or revising shared visual decisions, inspect supplied references, established design decisions, and relevant existing styles. Present the existing palette and typography for review, or recommend concrete defaults when none are established. Show semantic color roles with actual values and a typography scale with font families, sizes, weights, and line heights; use a compact table, swatches, or a preview when useful. Describe the intended appearance, not just token names or a CSS path.

Ask one focused question about accepting or changing the presented visual proposal, then refine only the parts the user wants to change. Related values can form one coherent proposal; do not turn it into a questionnaire requiring a separate answer for every token. Approval of interactions, layouts, or a broadly described dashboard experience does not approve unseen colors and typography. A direction such as “warm and calm” guides a proposal but does not settle its concrete values.

Obtain approval of the presented values or explicit delegation to choose them. With delegation, choose and record values within the delegated scope without requiring another approval round. Preserve already approved visual choices without reconfirming them. Record the selected direction and its basis: user-supplied requirements, approval, or delegation. Keep unaccepted proposals and missing values in Open Questions; silence does not settle them.

Adoption records observed styling and its evidence without requiring design approval or a redesign interview. Targeted updates revisit only affected decisions. Skip this checkpoint for nonvisual products and explicit blank-template requests.

## Define the design system

Capture the visual direction and any explicit constraints. Link an approved design system when it supplies concrete values. Record only local decisions and overrides. A stylesheet alone establishes current implementation, not approval.

Use one color table with semantic roles, token names, and a Value column or one column per theme. Include only roles in use. Describe how themes are selected and changed. Record the applicable type scale, spacing, shape, responsive thresholds, and motion rules.

Use approved tokens for their intended roles. Reuse a documented hover shade or apply an approved opacity rule directly. A new hex value, tint, blend, or opacity outside those rules needs permission even for one control. Never infer permission from how close two colors look.

For other visual details, ask whether the change fits existing rules and stays local. Moving a label or choosing a different spacing step from the scale is routine. Changing the scale, adding a shared token, or overriding an agreed requirement needs approval. Follow the [project approval rules](../templates/AGENTS.md#working-rules) before changing the design system or implementing an exception. Offer an existing token only if it fits the role, contrast, and supported themes.

## Describe shared interactions and accessibility

Capture conventions that apply across tasks, such as validation, pending feedback, recovery, destructive confirmations, localization, keyboard access, focus, and announcements. Record an agreed accessibility target when available. For a nonvisual interface, omit visual sections and describe shared input, output, and error conventions where relevant.

Keep capabilities, permissions, and observable outcomes in behavior. Refer to them by name when useful. Avoid catalogs of routes, screens, components, and action sequences.

## Review coverage

Check that approved visual choices resolve to concrete values or an authoritative reference. Preserve the distinction between observed, proposed, and approved values. Record material gaps using the [open-question rules](spec-writing-guide.md#manage-unresolved-decisions) during authorized drafting. During reviews, report gaps in chat. The absence of a screen inventory is expected.
