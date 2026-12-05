# Code documentation

Use this reference for doc comments, regular implementation comments, configuration comments, and module documentation.

## Choose the comment form

Choose by what the comment describes, not whether the symbol is exported:

* A doc comment describes a symbol's non-obvious behavior, guarantees, or contract for code that uses it.
* A regular comment explains the reason or constraint behind a particular line or block.

**Default to no comment.** A symbol whose name, type, and visible implementation already communicate its behavior needs no explanatory doc comment, exported or not; keep only required metadata tags such as `@since`. Regular comments must likewise add information beyond the code.

Internal functions, types, components, props, hooks, and constants *may* carry doc comments only when they have a non-obvious contract that callers elsewhere in the repository would otherwise miss—being imported by another file inside a private app does not justify summary doc comments on self-explanatory symbols.

## Document symbols

Describe the caller-visible contract—behavior, guarantees, defaults, preconditions, errors, side effects, and usage constraints—where the signature leaves them unclear. Explain implementation details only when they affect that contract, and do not narrate the function body, walk through logic branches step by step, or restate parameter, union, or return types in prose. Do not mechanically fill out every possible field.

Start directly with the non-obvious contract, default, unit, or edge case—a single short phrase is fine *only* when that phrase carries genuinely non-obvious information. Do not open with a definition or topic sentence that paraphrases the symbol's name, parameters, rendered output, or fields, and never compress a tautology into a punchy one-liner instead of deleting it. Short and well-written does not make a redundant comment worth keeping.

For each sentence or tag description, ask what a reader learns beyond the symbol's name, signature, enclosing type, and nearby documentation. "The user ID" adds nothing to `userId: string`, and "Returns null when not found, otherwise returns the record" adds nothing to `findUser(id: string): User | null`. Generated API reference already displays names, signatures, and types, so being exported does not justify summary prose. Document only missing semantics that matter to the reader. If nothing non-obvious remains, delete the prose completely—leave no comment, or retain only required metadata such as `/** @since @next */`.

Apply the same test to reasoning. "Uses a map for efficient lookups" merely explains a familiar data structure. State the local constraint or consequence directly rather than lecturing on general language, type-system, or library mechanics. Keep rationale when it explains a non-obvious choice or a concrete constraint that a maintainer needs to preserve. Do not invent a justification to give a comment something to say.

A non-exported helper can still need a behavioral guarantee:

```ts
/** Preserves the first occurrence of each ID and its input order. */
function uniqueIds(ids: readonly string[]): string[] {
  return [...new Set(ids)];
}
```

Keep implementation rationale beside the implementation. Exporting a symbol does not make its internal details part of the supported contract.

Follow established doc-comment formatting and tag usage. For public API boundaries, generated reference, and the required `@since` tag, read [API documentation](api.md).

## Explain implementation constraints

Comment workarounds, ordering requirements, compatibility constraints, unusual values, or redundant-looking guards when a reader could otherwise change them and break behavior. State the local failure and enough of its cause to make the constraint understandable—in the fewest words that preserve the warning, rather than two sentences when a brief phrase suffices. Do not write inline comments that merely narrate what the next branch, loop, pass, assignment, JSX block, stylesheet rule, or short wrapper already shows; comment only an invariant the code does not make visible, such as why one step must finish before the next starts.

```ts
// Keep these requests sequential; the upstream service only guarantees
// ordering within a connection.
```

```ts
// Wait for the resize to settle; the observer's first tick reports
// the pre-layout box and would give us stale measurements.
```

Explain the current constraint, rather than development history such as "deferred to a later pass" or "revised from the earlier approach".

### Declarative and configuration files

Leave self-describing configuration and declarative entries bare. Explaining a flag's general meaning or restating what a rule directly declares does not explain a local decision.

Comment locally surprising choices or entries whose modification would break something. For example, if a tool replaces its default plugin set when any plugin is listed:

```ts
// Listing plugins replaces the defaults; keep `react` listed so its rules still run.
```

## Place comments where they help

Attach a doc comment directly to the public or internal symbol it describes. Put implementation rationale beside the line or block someone might change. Avoid distant comments that require searching to find their subject.

Doc comments must not reference repository notes or internal documentation, whether the symbol is public or internal (doc comments can surface in IDE hovers, declaration files, or generated reference, and working notes may be pruned). Regular implementation comments may do so only when the reference cannot reach consumers. Keep the essential local constraint beside the code so it remains understandable without the link. Do not add requirement IDs merely to label implementing code.

Default to no module header. A synopsis, ownership declaration, export inventory, or requirement pointer does not earn a header merely by being short.

A header is justified when a non-obvious constraint governs the whole module and cannot be attached more usefully to a symbol or block. One workaround belongs beside that workaround, even if it motivated the file's creation.

Required license notices and tooling directives are exempt from this default. Consumer-visible module documentation follows the same audience rules as other comments.

## Review

Evaluate every comment beside the declaration and code it annotates, not in isolation. During a revision pass, apply a deletion test to every comment you added or kept: *if I delete this comment, what hidden bug, invariant, or non-obvious contract becomes harder to know?* If nothing, delete it completely rather than shortening it into a crisp one-liner. Never expand unnecessary prose to satisfy style preferences.

Apply the shared review in [SKILL.md](../SKILL.md), then check:

* Does every remaining comment pass the deletion test rather than merely sounding concise?
* Does the comment form match its subject rather than the symbol's visibility?
* Does each sentence and tag description add information beyond the name, types, control flow, surrounding context, and other prose, without opening with a redundant topic sentence?
* Does each workaround retain the warning needed to prevent a harmful change?
* Are comments close to their subjects and still accurate?
* Are note links confined to regular comments that cannot reach consumers?
* For public APIs, have the API reference's boundary and `@since` rules been applied?
