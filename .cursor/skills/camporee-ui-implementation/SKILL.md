---
name: camporee-ui-implementation
description: Implement a Camporee screen or UI change strictly from an approved SDC and Figma reference, reusing the existing design system. Use only after the screen contract is approved.
metadata:
  version: "0.1.0"
  project: "Camporee"
---

# Implement a Camporee UI screen

## When to use

Use when implementing or modifying a Camporee screen, component, interaction, or UI state from approved design artifacts.

## Preconditions

Do not begin implementation when the SDC is missing, Draft, In review, or blocked by critical pending decisions. Report the blocker instead.

## Instructions

1. Read root `AGENTS.md`, `docs/design/DESIGN_WORKFLOW.md`, the relevant functional specification, the approved SDC, and the linked Figma frame.
2. Inspect the existing codebase, design tokens, components, navigation patterns, and tests before creating or changing code.
3. Use the Figma MCP context when available. Treat it as structured design context, not as permission to infer unspecified business behavior.
4. Reuse approved tokens, components, variants, and patterns. Do not hard-code one-off visual values where a design token exists.
5. Implement all interactions, states, validations, transition behavior, accessibility requirements, responsive rules, and privacy constraints defined by the SDC.
6. Do not create new UX patterns, business rules, status labels, content, permissions, or domain states without approval. If a required detail is missing, stop that portion and report the exact decision needed.
7. Do not expose protected data or rely on client-side UI hiding as the only authorization control. Backend authorization remains authoritative.
8. Keep changes scoped. Avoid unrelated refactors and new dependencies unless approved and justified.
9. Run the checks available in the repository. Select browser or native mobile testing according to the actual application surface and approved stack; do not claim tests that were not run.
10. Compare the implementation with the approved design and inspect the relevant states, not just the default screenshot.
11. Report files changed, implemented SDC criteria, commands/tests and results, visual evidence, deviations, and pending issues.

## Completion rule

Do not declare the screen complete merely because it builds or resembles one screenshot. All applicable SDC acceptance criteria must be verified or explicitly reported as blocked.
