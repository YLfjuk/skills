---
name: brand-assets
description: Develop, iterate, and finalize project brand assets—icons, logos, wordmarks, banners, favicons, and social previews—through grounded concept exploration and vector production. Use when brainstorming visual identity, designing or simplifying project icons, creating banners or link previews, or assembling a repository brand kit.
---

# Brand assets

Explore grounded visual directions in scratch before building or committing a final asset kit. Defer to explicit repository rules or caller preferences when they narrow scope, asset paths, or styling.

## Ground and gate the workflow

1. **Read the project first:** Inspect the repository README, specs, notes, and any existing UI styles before pitching concepts so every direction connects to what the project actually does.
2. **Explore before finalizing:** Stage drafts, visual boards, and experiments in a scratch or temporary location. Do not modify repository files, replace project icons, or generate a full export bundle until the user selects a direction (or asks to live-test a specific candidate locally).
3. **Respect brand text:** Use only the requested project name and casing as brand text. Do not invent taglines, version badges, or unstable copy unless asked.

## Explore and iterate in numbered rounds

1. **Assign deterministic IDs across rounds:**
   - New directions: `{round}{letter}` (`1A`, `1B`, `1C`, `2A`, ...).
   - Revisions of an earlier direction: `{original round}{letter}.{revision}` (`1A.2`, `3B.2`, ...).
2. **Present 3–5 distinct directions per round** in one side-by-side visual comparison board, rendered and visually inspected in both light and dark modes before sharing. Keep comparable anatomy across every option:
   - Standalone icon
   - Wordmark in the exact requested casing
   - Banner mockup (a real composition—not a zoomed copy of the icon or two framed badges side by side)
   - Short note connecting the concept to the project
   - Solid 1-bit monochrome version
   - Actual-size small renders (`16px`, `20px`, `24px`, `32px`) on both light and dark surfaces, including realistic sidebar or browser-tab rows alongside the project name
3. **Apply the same gate to icon adaptations and variants:** When simplifying an existing mark or proposing environment-specific favicons, compare candidates side by side at `16–32px` on light and dark strips before editing any asset.
4. **Self-critique before sharing:** Call out anything that feels generic, derivative, visually clipped, or illegible at `16–24px`, and fix rendering defects before presenting the board.
5. **Synthesize feedback in follow-up rounds:** Combine requested `{id}.{rev}` revisions, fresh contrasting directions, and at least one hybrid option that merges the traits the user liked most.

## Visual and craft standards

- **Grounded, distinctive geometry:** Aim for approachable marks with personality anchored in the project's domain or mechanics. Avoid generic developer-tool clichés (code brackets, node graphs, document cards, arbitrary cubes, stock origami birds) and decorative clutter.
- **Monochrome-first silhouette:** Color strengthens the identity rather than carrying it. Keep identical silhouettes across color and monochrome versions, using clean negative-space separation so adjacent shapes neither fuse into a blob nor drift apart in 1-bit monochrome at `16px`.
- **Separate small marks from rich artwork:** Small icons and favicons need a flat, front-facing silhouette (roughly 5–7 bold shapes, tight transparent margin around 5%, no micro-detail or extraneous secondary symbols). When a project uses detailed illustration or scene art, keep that art for README heroes, banners, and social cards and pair it with a dedicated simplified mark for `16–32px` surfaces.
- **Vector-first, disciplined raster exploration:** Start with editable SVG for geometric marks and small icons. When a sculptural or illustrative mark needs richer form, explore with square `1:1` raster generation under strict flat-vector constraints (no text or letters, tight solid palette, low shape budget), then trace the approved winner at full resolution into clean SVG. Stop regenerating once a direction is locked so silhouettes and spelling do not drift, and reuse full-resolution vector paths when compositing banners instead of redrawing approximations.
- **Evergreen asset copy:** Keep banners, social cards, and link previews free of unstable API names, version-specific claims, or feature pills that go stale on updates.

## Finalize the asset bundle

Only after the user picks a direction, produce clean editable vector geometry (never embedded rasters) in `assets/` unless another location is requested:

- **Consistent geometry:** Preserve the exact mark geometry and proportions across every asset, with appropriate transparent backgrounds and padding.
- **Explicit light, dark, and monochrome files:** Ship dedicated light-surface and dark-surface variants—including explicit monochrome pairs (`icon-mono-dark.svg` in light ink for dark backgrounds and `icon-mono-light.svg` in dark ink for light backgrounds) rather than relying solely on `currentColor`, which renders black when opened standalone.
- **Font-independent wordmarks:** Convert wordmark lettering to SVG `<path>` outlines so rendering never depends on system fonts, and record the typeface and license (or note custom lettering).
- **Surface-appropriate exports:** Include standalone icons, horizontal icon + wordmark lockups (`dark` and `light`), README banners (`1200×360` or `1280×360`, structured in clean depth layers when scene-based), and social-preview / Open Graph exports (`1280×640` or `1200×630` PNG/WebP) as needed. When a repository host requires a raster avatar (such as a root `logo.png`), export it directly from the finalized SVG.
- **Clean README integration:** Prefer pure Markdown theme-switching syntax supported by the repository host over raw HTML `<picture>` tags when embedding light and dark banners, noting any fallback trade-off in local previewers.
- **Repository hygiene:** Keep unrelated project names, personal context, and machine-local paths out of checked-in assets and design notes. Keep local-only icon experiments untracked until approved.
