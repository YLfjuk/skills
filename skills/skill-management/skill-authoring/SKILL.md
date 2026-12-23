---
name: skill-authoring
description: Create, revise, restructure, and validate reusable agent skills using principle-first design and a two-pass revision workflow. Use when writing, editing, reorganizing, or validating skills. Use skill-fit instead when evaluating whether to adopt, adapt, or replace an existing external skill.
---

# Skill authoring

Write concise, cohesive skills that guide agent judgment without duplicating repository rules or over-fitting to individual incidents. For evaluating whether to adopt, adapt, or replace an external skill, use `skill-fit` instead.

## Design principles

- **Platform-, agent-, and host-agnostic:** Keep shared skills free of vendor, harness, model, forge, tracker, project, or personal-environment names and machine-local paths. Prefer general terminology such as "code review" and "review request", while keeping universal dev conventions (such as `CI` or `AGENTS.md`) where replacing them would make guidance vaguer. Host-specific adapter files (such as `agents/openai.yaml`) and references to existing sibling skill names are exempt from agnosticism checks. Keep user-specific defaults in personal instructions or extension files.
- **Principle-first, cohesive prose:** State positive guidance and underlying invariants cleanly so additions read naturally within the skill. Avoid incident-driven patches, sprawling do/don't lists, metaphors, or rules better enforced by linters or type checks.
- **Progressive disclosure without two-hop misses:** Keep core invariants, workflow gates, and mandatory triggers directly in `SKILL.md` so an agent reading only `SKILL.md` never misses critical constraints. Place deep domain detail in `references/` with explicit read-before-acting pointers.
- **Single source of truth, fallbacks, and precedence:** Avoid duplicating the same rule across skills or between skills and repository or personal instructions where copies drift. Repeating an explicit-activation gate once in the `SKILL.md` body is acceptable for hosts that strip frontmatter. Keep standalone domain and craft skills self-contained rather than referencing sibling skills by name; reserve cross-skill references for orchestrators and meta-skills (providing a brief fallback marked clearly as a fallback when an optional sibling skill is unavailable). State clearly when a narrower skill, repository rule, or caller override takes precedence.
- **Activation discipline:** Match trigger metadata (`description`, plus explicit-invocation policy when supported) to risk. Reserve explicit-only activation for heavy or stateful workflows (such as orchestration, handoffs, and retrospectives), and write clear proactive triggers for everyday craft and review skills.

## Two-pass revision workflow

When revising existing skills from feedback, audits, or agent critiques, run two distinct passes:

1. **Pass 1 — Critical integration:** Evaluate each suggestion critically against the skill's purpose and invariants. Do not copy suggested wording blindly, and do not rewrite good phrasing merely to make it look changed—keep exact wording when it already fits well. Adapt or decline suggestions that over-fixate on one incident, duplicate existing guidance, or belong in a different layer. Weave accepted changes cohesively into the existing structure.
2. **Pass 2 — Holistic simplification:** Re-read the entire updated skill as a fresh whole. Prune redundancy, resolve tensions between old and new sections, consolidate overlapping bullets, and tighten headings and flow without diluting requirements.

Report what changed and why separately for Pass 1 and Pass 2—including any suggestions intentionally declined or rerouted—so the reviewer can evaluate substantive edits independently of structural cleanup. In a read-only audit, apply the same two-pass lens without editing files—separating substantive design or correctness issues from holistic simplification opportunities and flagging anything worth keeping as-is.

## Validation

Before finishing, verify every touched skill with standard shell and text checks (without assuming optional third-party libraries such as `PyYAML` are installed):

- Frontmatter parses cleanly with no BOM, trailing whitespace, or unquoted YAML colons in scalar values; `name` matches the directory name; and `description` matches the intended activation mode (and any host-adapter policy file when present).
- Every relative Markdown link resolves to an existing file (and anchor, when used).
- Line endings use LF (`\n`).
- No unintended tool, harness, model, host, tracker, project, personal-account, or machine-local path leakage appears in shared skill content (excluding host-adapter files and intentional sibling skill names).

## Optional stress testing

When ambiguity remains on high-stakes skills, a read-only stress-test panel (inlining the skill alongside 2–3 realistic edge cases with no tools, optionally across multiple models) can catch misinterpretations. Run stress tests **only with explicit user approval** to respect quotas and budgets.
