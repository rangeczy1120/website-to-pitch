---
name: website-to-pitch
description: Generate a brand-faithful HTML product pitch deck from a user-owned product website or code repository, with documented product evidence, design extraction, a confirmed storyline, visual previews, browser QA, and optional offline bundling.
---

# Website-to-Pitch

Use when a user wants to present an existing product, preserve its visual identity, and produce an HTML deck for a pitch, showcase, class demo, or product launch. Treat the product as the authority for facts and brand resources. Read [WORKFLOW.md](WORKFLOW.md) for the observed workflow and [output contracts](references/OUTPUT_CONTRACTS.md) for deliverable shapes.

This skill is a workflow instruction set, not an installed slide renderer or an executable CLI. The MOOWORK handoff reports a successful implementation; source and scripts are still pending migration. Inspect what is actually present. If a needed tool is absent, use a trusted available equivalent or author an implementation in the output directory and validate it; report which route was used. Never invent successful tests.

## Inputs and boundaries

Ask for missing information that materially affects the deliverable: product name, URL or local repository, authorized brand assets, audience, purpose, duration, narrative, output directory and display preference. Use [config example](examples/_template/pitch.config.json) as a checklist; it isn't a parsed configuration yet. Keep the product repository read-only by default; use a separate presentation directory. Never bypass authentication, access verification or anti-bot restrictions. Request authorized, de-identified screenshots when blocked. Do not copy third-party assets without rights.

Keep real product functions separate from partial or planned ones, and mock data separate from verified metrics. Do not fabricate testimonials, commercial traction or technical features. Exclude private data, development noise and other product branding from the slides unless approved.

## Phase 1 — Audit & Extract

- Inspect available README, architecture, source modules, styles, design tokens, actual rendered public pages, and authorized assets. Read local source first if available; compare with the current deployed product. Flag conflicts and missing access.
- Extract actual color roles, font stacks, spacing, geometry, shadows, textures, icons, imagery, composition, and motion. Resolve CSS and computed style where possible; don't merely infer a palette from a brand name.
- Produce PRODUCT_ANALYSIS.md, DESIGN_SYSTEM.md and an asset manifest; record exact source paths/selectors or URL, and separate verified tokens from inferred or adapted values.
- **Gate 1:** present brand boundary, product facts and missing visuals. Pause for user's confirmation before committing to the content direction.

## Phase 2 — Storyline

Plan for the target audience and time; use one point per slide/scene. Derive a real user journey from verified features. Offer a concise outline with title, takeaway, evidence, visual form, estimated duration and speaker cue. Flag unsupported claims instead of inventing numbers. Adjust count to content and available time; MOOWORK's 14 scenes / five minutes is an example, not a universal rule.

**Gate 2:** confirm STORYLINE.md, presentation goal, and emphasis before full production.

## Phase 3 — Style discovery

Produce three distinct HTML visual options using the actual design system, with 3–4 representative slides each (cover, product workflow/feature, evidence/data, closing or equivalent). Use distinct compositions, not arbitrary palettes. Render at 1920×1080, create a comparison/contact sheet and explain trade-offs. For public screen layouts, compare against the source site. Ask which to use or blend.

**Gate 3:** confirm visual option and mode: fixed 16:9 (predictable projector/PDF) or responsive full-screen keynote (interactive / variable aspect ratio). Do not start the full build before the direction is confirmed unless the user explicitly waives that gate.

## Phase 4 — Build

Create modular index.html, styles/, scripts/ and authorized assets/ in the designated output directory. Keep design tokens, product content and navigation separate where practical. Use a simple dependency-free runtime by default. Reuse third-party tools only after reviewing their actual license, source and need; document versions and usage.

Apply [design and interaction rules](references/DESIGN_AND_INTERACTION.md). User-facing controls should function: keyboard navigation, slide overview or scene indicator as needed, fullscreen, notes and timer only if requested/useful. Favor purposeful reveal and product interactions over gratuitous animation. Preserve original image aspect ratio. Provide accessible reduced-motion and keyboard alternatives where feasible, especially for new implementations (not historical claims).

## Phase 5 — QA & Bundle

Follow [QA_CHECKLIST.md](references/QA_CHECKLIST.md).
- Render actual pages/scenes, inspect every screenshot and correct clipping, text wrapping, layout and asset errors.
- Test desktop 1920×1080 and 1440×900; add 1280×720 or actual presentation resolution when practical.
- Verify real user interactions, content accuracy, brand agreement, forbidden text, image loading and layout bounds. Report observed checks and limitations.
- Deliver modular editable code plus a standalone HTML only if implemented and isolated-tested. Inline only authorized assets, verify no network dependency with fresh-directory/browser testing, and confirm data-URI images and key interactions. PDF export is optional; check every page after render and record static interaction fallbacks. Never claim V2 PDF was verified in historical MOOWORK.
- Leave QA_REPORT.md and a short run/handoff note. Separate automated checks from human judgment; flag any missing tests, unresolved problems or future development.

## Final response

Link or name actual files, explain how to play them, list real test results, state any unresolved limitations and preserve the source project. Never claim the work meets tests that were not run or delivered.
