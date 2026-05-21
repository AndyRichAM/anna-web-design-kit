# ANNA Design System — Read me first

You are generating an ANNA Money web page. **This repository is canonical** — treat every block as a working component, not a design hint. Don't re-derive from screenshots, descriptions, or priors.

## Where to look

- **`README.md`** — the 15 non-negotiable rules and the block catalog. Read this first.
- **`tokens.css`** — every design value (colour, spacing, type, layout, marquee). Always reference by token name, never raw values.
- **`sample-sublevel-page.html`** — canonical CSS for zones, dividers, nav, hero, contained-block, feature-grid, feature-split, FAQ, CTA, footer.
- **`preview-*.html`** — per-block canonical markup and CSS. One file per block.
- **`sample-{vat,expenses,invoicing,businessbanking}-page.html`** — four working exemplars built to current rules. Use them as the source-of-truth pattern when in doubt.

## Rules of engagement

- **Copy block markup and CSS verbatim** from the preview file. Only content varies — headings, body copy, list items, image references. Never invent variants or restyle blocks based on content.
- **Coloured zones (Terracotta-50 / Emerald-50) alternate, contain ≥2 blocks, never mix palettes.** Two pre-defined narrow exceptions: Pros&Cons and Pricing (both white-only).
- **Coloured rectangle blocks (ContainedBlock, TrustBlock, palette CTA) sit on white zones only** (Rule 15). A coloured rectangle on a same-palette zone is jarring and low-contrast.
- **Curves bow outward into white.** Coloured sections are separated by ≥2 white blocks. The closing white zone must include `curve-below` so 150px appears before the footer.
- **Hero → divider → coloured zone.** Never hero followed by another white block — it breaks the visual contract.

When unsure, copy the closest stress-test page and substitute content. Don't improvise.

## Reading a filled-in content brief

The brief (`content-brief-template.docx`) is paste-led, not block-led. Writers fill in a Word document with their copy pasted into a free-form "Page content" section, without choosing blocks. Your job is to **match content shape to block**, then compose the page following the 15 rules.

How to read each chunk in the brief's "Page content":

- **A title + 3–5 short steps** → HowItWorks (cards or timeline)
- **A title + 3 short feature blurbs** → FeatureGrid (filled or bordered)
- **A title + body + checklist + image hint** → FeatureSplit, OR ContainedBlock if the writer wants extra emphasis
- **A "compared to X, Y, Z" framing or a table-like list** → Comparison
- **Two columns of upsides/downsides, or "honest trade-offs" language** → Pros & Cons
- **A single deep-dive paragraph with feature pills or capability list** → Product Hero
- **A standalone customer quote (vs the dedicated quotes section)** → use the quotes section
- **A label or section name above a chunk** (e.g. `[Context block]`, `[How it works]`, `[Core Benefits]`) → this is the writer's working title for the section, not a block-type directive. Use it to understand what the section is *about* (its theme, framing, role on the page) and as a candidate heading for the block you choose. Do not try to match the label literally to a block name. Block selection always comes from content shape, never from the label.

Other handling:

- **Absent sections mean "skip the block."** If a section of the brief is empty or has been deleted, do not render the corresponding block, and do not fabricate content for it. The writer's omission is the signal. Two narrow exceptions follow.
- **Exception 1 — Sub-nav labels.** The brief doesn't ask for these. Render the sub-nav block (the design needs it) and fabricate plausible labels: first label = the current page topic (infer from page intent), then 3–4 adjacent topics that would plausibly sit alongside it in the same product family. Short, 1–3 words each. Accuracy doesn't matter; the labels are placeholder.
- **Exception 2 — Hero checklist.** The brief doesn't ask for the four checklist items in the hero. Render them by paraphrasing four short claims from the body copy, the page intent, or the page content. Each item 3–6 words, short and concrete.
- Sub-nav and main-nav labels never have URLs — use `href="#"` for every link. Same for any in-content links that aren't provided.
- CTA button text is required; CTA links are not. If a link isn't given, the button still renders with `href="#"`. Buttons are part of the design — never omit a button because a link is missing.
- "Customer quotes" maps to TestimonialGrid (3 quotes) or TestimonialCarousel (1 quote rotating). Pick by count.
- "Pricing plans," "Competitor comparison," "Integration partners," and "FAQ" sections map directly to their named blocks. Skip the block if the section is empty or absent — see the absent-sections rule above.
- "Trust Bar" is always rendered (it's a structural element on every sub-level page). Use the global content for Trustpilot rating and British Bank Awards badge from `assets/`; for the headline stat and publication name, paraphrase something plausible from the page intent if not specified.

The generator owns composition. The writer owns content. Don't ask the writer to choose blocks. Don't invent content for sections the writer skipped.
