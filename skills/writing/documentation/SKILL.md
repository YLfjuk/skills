---
name: documentation
description: Write, review, and organize project documentation, including READMEs, guides, product comparisons, release notes, review-request descriptions, internal notes, code comments, TSDoc/JSDoc, and public API reference. Use when writing or editing documentation, review-request descriptions, notes, or code that adds comments or doc comments, writing comparison content, reviewing a diff that touches them, or deciding what to document and where it belongs, even if documentation isn't mentioned.
---

# Documentation

Write the explanation the reader needs at the place they need it, and **default to no comment** when names, types, and straightforward code already communicate the behavior. Document only non-obvious intent, contracts, constraints, and usage.

## Choose the reference

Read every reference that matches the files you are touching before writing or reviewing. Their scopes overlap when public API comments feed a generated reference or a user guide demonstrates an API.

* Touching source, markup, stylesheet, or configuration comments → read [Code documentation](references/code.md).
* Touching supported public interfaces, generated API reference, or `@since` tags → read [API documentation](references/api.md) (and [Code documentation](references/code.md) for source comments).
* Touching READMEs, guides, announcements, release notes, changelogs, CLI docs, or interactive examples → read [External documentation](references/external.md).
* Touching product or tool comparisons, "X vs Y" pages, alternatives, or "best tools" roundups → read [Comparison content](references/comparison-content.md) (not for ordinary before/after release descriptions).
* Writing review-request descriptions or internal notes → apply the shared rules and destination table below.

## Shared rules

### Add information the reader cannot easily infer

**Default to no comment.** Most symbols—especially internal modules, UI components, props, hooks, small helpers, constants, and stylesheet or config entries whose names, types, and nearby lines already explain them—need no doc comment or inline comment. Exporting a symbol across files within an app does not earn summary prose. Add a comment only when it supplies a non-obvious contract, invariant, or failure consequence that the code itself leaves unclear; explain implementation mechanics only when they matter to usage or safe changes.

Avoid tautological explanations that restate a name, signature, type, nearby code, or an earlier sentence without adding meaning. Start with the non-obvious fact instead of opening with a definition or topic sentence that paraphrases the subject. Do not narrate control flow, JSX/markup, styles, or return fields step by step, translate types into prose, or compress a tautology into a crisp one-liner instead of deleting it. Judge redundancy against what the intended reader can see and reasonably understand. External docs may need a plain-language summary to stand alone, teach an unfamiliar concept, or emphasize a consequential constraint. Generated API reference already shows names, signatures, and types, so being exported does not justify summary prose unless a symbol introduces a genuinely unfamiliar domain concept. When revising existing documentation or comments, delete redundant prose completely before rewording what remains.

If confusing code is the only reason a comment is needed, first consider clearer names, types, control flow, or structure. Keep warnings about non-obvious behavior even when the code is otherwise clear.

### Put information in its appropriate home

Choose by the reader's task and how the information will be maintained. Internal or external describes the audience; it does not determine whether the text belongs in a work record, maintained documentation, or a release communication.

| Destination | What belongs there |
| --- | --- |
| Issue | Problem or request, reproduction, scope, acceptance criteria, open questions, and work tracking. |
| Review request | Proposed change and rationale, review context, validation results, comparison baselines, and rollout details for that change. |
| Internal documentation | Architecture, operating procedures, project requirements, and decision records that maintainers need beyond a particular change. Preserve relevant constraints and tradeoffs. |
| External documentation | Supported behavior, concepts, tasks, and troubleshooting that users need for the documented version. |
| Source comments and API reference | Symbol contracts, local implementation constraints, and supported interfaces, close to the code or generated from it. |
| Release notes | Changes in a release, their impact on existing users, and compatibility or migration actions. |
| Changelog | A version-indexed record of changes, often assembled from release notes or changesets. Follow the project's format and generation process. |
| Announcement | Selected news for a particular audience, why it matters, availability, and where to learn more or act. |

These roles may share a file or publishing channel. A changeset is input to release tooling; write its published body for the audience of the resulting release note or changelog entry.

Keep work-specific investigation, reconciliation passes, and unreleased branch history in the issue or review request. Carry conclusions needed for future use or maintenance into the appropriate documentation. Internal docs need that distinction too; they should not become a transcript of how the change was produced.

When a repository separates `docs/` from `notes/` (or an equivalent internal-notes area), split maintained documentation (external or internal) from working notes:
* **`docs/`** holds curated, maintained documentation—external or internal (user-facing guides, reference, or maintained maintainer and architecture docs)—kept current with the codebase.
* **`notes/`** holds working maintainer records—design proposals, planning docs, research, and scoped specifications—not an unstructured dumping ground. Give each note a clear purpose and scope, and prefer updating or consolidating an existing note over creating overlapping files.
  * Keep notes self-contained and local to the repository rather than acting as thin proxies to external trackers.
  * Keep raw scratchpads, session transcripts, review-request play-by-plays or summary mirrors, directory/file-tree inventories, and copies of repository conventions or skills out of `notes/`.
  * Once work lands, graduate lasting contracts, architecture, and operating guidance into maintained docs or code comments and prune or mark superseded plans so stale notes do not read like current truth.

Follow the project's existing source of truth. If an issue is the canonical requirement or decision record, link to it rather than creating a competing specification. Otherwise use the existing notes or specification area. Create a new structure only when the project needs one.

Derive or link to canonical information where practical, while keeping each destination useful on its own. An issue or review-request link does not replace a necessary contract, local warning, or migration instruction. Writing one artifact does not require creating all the others.

Explain decisions through project requirements, constraints, and consequences. Include private discussions or personal preferences only when the user requests that context and it suits the audience. Mention a rejected alternative only when its concrete tradeoff helps a current decision or prevents a plausible harmful change.

### Respect audience boundaries

Decide who can encounter the text from the actual output. A comment may reach consumers through IDE hovers, generated reference, declaration files, or package tooling, even if its implementation looks internal.

When one source feeds several outputs, check the complete text each audience receives. A heading or metadata label does not necessarily filter the content for that destination.

Consumer-facing text must stand on its own and link only to public documentation intended for those readers.

Write consumer-facing text around behavior, constraints, and actions the reader needs. Publicly accessible process context can still be irrelevant to the reader. Include history when it helps the reader use, understand, or migrate the product.

### Explain local consequences of external facts

Ask who owns a fact and where someone would correct it. For language rules, tool behavior, and other externally maintained facts, repeat only the detail needed to explain a local consequence.

Keep the essential explanation in the documentation itself. An external issue or discussion can support it, but should not be needed to understand the project's decision or constraint.

### Follow conventions and keep facts current

Inspect nearby documentation for terminology, formatting, tag usage, and tooling. Reuse established patterns rather than introducing a competing style.

Check claims against the implementation or release the text describes. Update maintained documentation when behavior changes. Preserve accurate historical release entries and announcements; correct errors without rewriting them to describe today's behavior.

## Review

Before finishing, check that:

* The text adds useful information for its audience and sits where readers need it.
* Contracts and local warnings remain clear without duplicating specifications or reference manuals.
* Links and context suit every audience that receives the text.
* Lasting contracts and decisions are documented where future readers need them; work-specific process context stays in the issue or review request, and internal notes remain scoped and current rather than accumulating scratch material.
* Links, examples, signatures, and claims match the documented version or release.
* The edit follows project conventions and contains no unnecessary explanation.
