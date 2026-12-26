---
name: camporee-sdc-authoring
description: Create, complete, or revise a Camporee Screen Design Contract (SDC) from approved product decisions, user journeys, and Figma references. Use when preparing a screen for design review or implementation.
metadata:
  version: "0.1.0"
  project: "Camporee"
---

# Author a Camporee Screen Design Contract

## When to use

Use this skill when creating, completing, reviewing, or revising an SDC for any Camporee screen or meaningful composite screen state.

## Instructions

1. Read `AGENTS.md`, `docs/design/DESIGN_WORKFLOW.md`, `docs/design/SDC_TEMPLATE.md`, and the relevant approved functional specification.
2. Read the applicable sections of the Constitution and `docs/product/mvp_scope.md`. The Constitution has the highest authority.
3. Confirm the screen belongs to an agreed user journey and functional capability. Do not invent a new capability or expand MVP scope.
4. Copy `docs/design/SDC_TEMPLATE.md` and assign a stable SDC identifier. Check the screen inventory to avoid duplicate or conflicting IDs.
5. Populate the contract with only approved facts and explicit design decisions. Link the exact Figma file and frame/node where available.
6. For every state in the state matrix, mark it Designed, Not applicable (with a reason), or Pending. Do not silently omit loading, empty, failure, success, disabled, permission, pending, or domain-specific states where relevant.
7. Specify interactions as trigger → immediate feedback → result → failure/cancellation behavior. Include back navigation and preservation of user input/context.
8. Include accessibility, responsive behavior, motion preferences, privacy, permissions, minors' protection, and edge cases.
9. Define observable acceptance criteria and evidence needed to verify them.
10. Separate decisions into approved, provisional, hypothesis, and pending. A critical unresolved decision blocks approval.
11. Do not mark the SDC Approved yourself unless the authorized product/design reviewer has explicitly approved it. Record reviewer and date.
12. If source documents conflict or are silent on a business rule, stop and present the conflict/question. Do not guess.

## Quality gate

An SDC is ready for review only when its purpose, journey, visual reference, interactions, applicable states, accessibility, privacy/security, and acceptance criteria are complete. A mockup alone is not a complete SDC.
