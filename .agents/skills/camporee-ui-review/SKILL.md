---
name: camporee-ui-review
description: Audit an implemented Camporee screen against its approved SDC, Figma reference, interaction states, accessibility, privacy, and test evidence. Use before accepting UI work or reviewing a UI pull request.
metadata:
  version: "0.1.0"
  project: "Camporee"
---

# Review a Camporee UI implementation

## When to use

Use before accepting a Camporee UI change, during pull-request review, or when auditing an existing screen for design-system and interaction consistency.

## Instructions

1. Read root `AGENTS.md`, `docs/design/DESIGN_WORKFLOW.md`, the applicable functional specification, the approved SDC, and its exact Figma reference.
2. Inspect the diff and identify the screen/components affected. Confirm the implementation has not expanded product scope.
3. Compare layout, hierarchy, typography, color, spacing, assets, components, and variants with the approved Figma design and tokens.
4. Check every applicable SDC state: default, loading, success, empty, no results, errors, disabled, permission, expired session, offline/timeout, pending, partial data, and domain-specific states.
5. Exercise every documented interaction, including back/cancel, form validation, repeat submission, focus/keyboard behavior, and context preservation.
6. Check accessibility: accessible names/roles/states, screen-reader order, focus, contrast, text scaling, target sizes, reduced motion, and alternatives to gesture-only actions.
7. Check privacy and security: no exposure of minors or medical data, no misleading membership/authority status, no presentation of unverified data as official, and no reliance on visual hiding as authorization.
8. Inspect responsive behavior on the device sizes/orientations defined in the SDC.
9. Review automated test output and evidence. Use Playwright for browser surfaces and evaluate Maestro for native mobile end-to-end flows when supported by the actual stack. Use Storybook only if it has been adopted and configured for the project's real component environment.
10. Classify findings as Blocker, Critical, Major, Minor, or Suggestion. Each finding must identify the SDC criterion, evidence, user impact, and recommended correction.
11. Do not approve based only on a green build or a single screenshot. Report untested states honestly.

## Review output

Provide:
- Overall result: Accept / Changes required / Blocked.
- Findings by severity.
- SDC criteria checked and not checked.
- Devices, tools, and tests actually used.
- Screenshots or other evidence.
- Any product/design decision that needs human approval.

Never invent test results or mark an unresolved security, authorization, or minors' privacy issue as acceptable.
