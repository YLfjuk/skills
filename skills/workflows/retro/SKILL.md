---
name: retro
description: Run a read-only retrospective audit over a period of work to surface recurring mistakes, skill effectiveness, hygiene issues, and improvement actions. Use only when the user explicitly invokes retro or asks to run a retrospective audit over a period of work.
---

# Retrospective audit

- **Explicit activation only:** Run this workflow only when the user explicitly invokes `retro` or asks for a retrospective audit over a period of work.
- **Read-only until approved:** Gather evidence and propose prioritized action items first. Do not edit repositories, shared skills, or global configuration until the user approves the proposed changes.

## Scope the window

State the audit window (defaulting to the period since the previous retrospective or audit checkpoint) and the target projects, repositories, workstreams, or conversations—asking only if the scope or window is ambiguous. Record the exact starting refs and timestamps so findings stay anchored to observable history.

## Gather evidence efficiently

Fan out read-only evidence collection across target repositories, review histories, conversations, and local setup, preferring faster, lower-cost models for bulk log reading when available while honoring any explicit user model constraints. Verify actual non-secret files—instruction docs, installed skill copies, repository state, and project or agent configuration—rather than relying solely on claims made inside conversations. Skip environment, key, and credential files so raw secrets never enter model context; rely on redacting automated scanners instead of inspecting files for secret values directly.

## Analyze across four lenses

1. **Recurring mistakes and regressions:** Group repeated failures by root cause (contradictory instructions, missing checks, role or scope confusion, workflow drift) instead of listing isolated slips.
2. **Skill effectiveness (timeline-correlated):** Correlate incidents against when relevant skills were created, revised, or synced, distinguishing:
   - Skill was not loaded or invoked, or a stale copy shadowed it
   - Skill was contradicted by another active instruction
   - Genuine gap or ambiguity in the skill
   - Model-specific non-compliance despite clear instructions
3. **Hygiene and health:** Look for drifted or duplicate skill copies, broken instruction links, conflicting repository and personal rules, long-standing ignored check or lint errors, stale pending release notes, version entries, or scratch files, noisy automated checks, missing secret-scanning safeguards, and exposed private links or personal metadata.
4. **Repeated manual workflows:** Identify recurring multi-step tasks that suffer repeated friction and warrant a script, check, or reusable skill. Filter out workflows that already run smoothly without one.

## Route and report

Apply `shift-left` when available to route each justified finding to its earliest durable layer (falling back to automated enforcement, repository structure/script/template, repository docs, shared skill, or personal instructions if `shift-left` is unavailable). If an automated check or diff surfaces a sensitive string incidentally, cite only its location and kind—never the raw value. Present a concise report containing:

- Audited window, sources inspected, and verification limits
- Key findings with concrete evidence links and root causes
- Prioritized action items grouped by destination (repository-specific changes, shared skills, and personal setup), ready for selective human approval before any edits are made
