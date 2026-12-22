---
name: shift-left
description: Prevent recurring mistakes, review findings, or repeated manual corrections by moving the fix to the earliest reliable layer. Use when the user says "shift left" or asks to prevent a recurring issue from happening again.
---

# Shift left

Move the fix earlier in the workflow so recurring mistakes are prevented at the source rather than caught late in review or repeated by hand.

## Diagnose before changing anything

Confirm the issue is structural or recurring—skip one-off slips, temporary outages, and workflows that already succeed reliably. Identify the actual root cause before choosing a remedy:

- Missing or weak automated check
- Unsafe default, duplicated source of truth, or awkward repository structure
- Undocumented or hidden repository convention
- Contradictory instructions or stale guidance across files
- Gap or ambiguity in a shared skill or workflow boundary

## Choose the earliest reliable layer

Place each fix at the earliest reliable layer in this ladder that prevents the failure; if repository rules or constraints bar changing that layer, fall back to the next reliable layer:

1. **Automated enforcement:** Types, compile or schema checks, linter rules, dead-code checks, preflight scripts, or tests when the failure is mechanically checkable.
2. **Repository structure, scripts, or templates:** Safe defaults, single sources of truth, or scaffolded configs that make the wrong path hard or impossible.
3. **Repository conventions and docs:** `AGENTS.md`, contributor guides, or package docs for project-specific architecture, release, or domain rules.
4. **Shared skills:** Reusable cross-project workflows, review standards, or writing conventions kept general, cohesive, and agnostic to any specific tool or host.
5. **Personal instructions or memory:** User-specific environment defaults, tool habits, or identity preferences only.

## Avoid over-correction

- Fix the underlying rule rather than adding a blanket ban that swings too far (for example, banning useful comments because redundant prose slipped through).
- Keep one canonical home for each rule; remove or trim duplicate wording in lower layers that would otherwise drift out of sync.
- Leave working workflows alone rather than piling on precautionary instructions.

## Scope and verification

- Apply changes directly only within the currently authorized scope (such as the active repository). For out-of-scope destinations—shared skills, global instructions, or other repositories—propose a concrete patch or action item for approval.
- Verify automated checks fail on the motivating mistake and pass on clean code. Verify structural, script, or template changes against a realistic task, and check nearby docs, configs, and skills for conflicting wording after instruction edits.
