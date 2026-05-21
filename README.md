# ANNA Money — Otter 1.0 Web Design System

This repository encodes the visual and structural rules of the ANNA Money website. It exists to be ingested by AI design tools (specifically Anthropic's Claude Design) as the canonical reference for generating new web pages from copy briefs.

The repo is the source of truth. If anything in a generated page conflicts with the rules here, the rules win.

---

## How to use this repo

A page is built by composing **block components** (in `/components` and `preview-*.html`) onto a page canvas. Each block has a strict construction. Blocks are arranged according to the **page-level rules** below. All values come from **tokens** (`tokens.css`).

Tokens are the only legal source of colour, spacing, type, and radius values. Components reference tokens by name; pages reference components by name. Raw hex codes, off-grid spacing, or one-off font sizes are violations.

### Block designs are canonical — do not redesign them

This is the single most important rule in this repo. Every block in `preview-*.html` has been designed, iterated, and signed off. Its DOM structure, class names, and CSS are the canonical specification.

When generating a page:

- **Take the block's markup and CSS verbatim from its preview file.** Class names, nesting, and styling are fixed.
- **Only the content inside varies.** Heading text, paragraph copy, list items, image references, link destinations — these are the only things that should change between one use of a block and another.
- **Do NOT re-derive a block's design from the screenshots or rules.** Even if your re-derivation seems consistent with the rules, it will drift from the signed-off version. The preview files are the source of truth; the rules describe them, they do not replace them.
- **Do NOT invent new variants.** If a block doesn't have an eyebrow, don't add one. If a CTA is contained, don't make it full-width. If a footer has a curve, the curve must be present. If a sub-nav selected state is a white pill, don't change it to an underline.

A generated page should be reproducible: hand the same copy brief to the system twice and the resulting two pages should be visually identical, because the block designs are fixed and only the copy slots into them.

---

## Non-negotiable rules

These are the rules most often violated by AI page generation. They take precedence over any default "what makes a good landing page" instinct.

1. **Two palettes never mix.** Terracotta sits with Terracotta and Neutral-900 (Dark Terracotta). Emerald sits with Emerald and Neutral-900. A green button on a Terracotta-50 section is wrong. A coral highlight inside an Emerald-50 section is wrong.

    **Two narrow exceptions.** The **Pros and Cons** and **Pricing** blocks deliberately mix the two palettes inside their own bounds — green-for-good versus red-for-bad in Pros/Cons, terracotta-plan versus emerald-add-on in Pricing. In both cases the *contrast* is the structural signal — the palette difference encodes "different category of thing". These exceptions do not generalise: every other block follows rule 1 strictly, and these two blocks themselves still sit on a white zone (never on a coloured one).

2. **Coloured sections use only Terracotta-50 or Emerald-50 as their background.** No other surface colour is a legal full-width coloured section. Deeper shades of either palette appear only as the surface of *contained blocks inside* a coloured section.

3. **Dark Terracotta (Neutral-900) is footer and sub-nav only.** It is never a content section background above the footer. It is also the default colour of body copy and headlines on light surfaces, in preference to pure black.

4. **Curves belong to coloured sections, bowing outward into white.** White never curves into colour. A coloured section that touches white at both ends curves at both ends. Curves are dividers, not decoration.

5. **At least 2 white blocks separate any two coloured sections.** Coloured sections always alternate Terracotta ↔ Emerald — never two same-palette coloured sections in succession (even with white between them).

6. **A coloured section contains at least 2 blocks of content.** A coloured section is a zone, not a single emphasis card. If only one block of content exists, it's a contained-block on white, not a coloured section.

7. **Contained-blocks have 20px radius (16px for small elements) and 48px internal padding.** They sit inside a parent zone, not flush to its edges.

8. **No card pattern repeats more than twice on a single page.** Vary patterns: icon-led, photo-led, number-led, fragment-led, checklist. Repetition flattens the page.

9. **Three button styles exist.** Dark Terracotta filled pill with white text (primary), white transparent pill with Dark Terracotta 1px stroke (secondary), and Emerald-500 filled pill with white text (tertiary — used only inside emerald-coloured blocks). On dark surfaces, primary and secondary invert to their on-dark variants.

10. **Every spacing value comes from the 4px scale.** Tokens prefixed `--space-*`. Off-grid spacing (e.g. 25px, 70px) is forbidden.

11. **Filled cards adapt to their parent zone.** The canonical filled-card surface is Clay-400. On a white zone, Clay-400 reads correctly. On a coloured zone (Terracotta-50 or Emerald-50), Clay blends too closely with the background and looks muddy — so the cards switch to white. The card pattern is the same; only the surface colour adapts.

12. **Inside a coloured zone, the zone wraps its blocks with 100px of padding-top and padding-bottom.** The block is its own entity, with its own internal padding for content layout. The zone padding is *additive* — it creates 100px of clear breathing room between the block's outer edge and the curve, independent of whatever internal padding the block uses. This stops the curve from crowding the block visually.

    **Exception:** the homepage hero. The hero sits directly under the nav (no curve above) and its own internal padding already creates the right rhythm. Add the `.zone--hero` modifier class alongside `.zone--terracotta` to opt out of the 100px zone padding.

13. **The FAQ block only appears on white zones.** Never inside a Terracotta-50 or Emerald-50 section. Pair FAQ with a CTA block on a closing white zone before the footer.

14. **Hero blocks always use Display font.** Both homepage hero (Terracotta-50 background, curved bottom) and sub-level hero (white background, no curves) render their title in Display ExtraBold 800. The hero is the only block on the page allowed to use Display. Every other section heading drops to H1 Bold 700 or smaller.

15. **Coloured rectangle blocks sit on white zones only.** A coloured rounded rectangle inside a same-palette coloured zone is too low-contrast and looks jarring against the surrounding curves. The block needs a clean white canvas to pop. Affected blocks: **ContainedBlock** (both terracotta and emerald variants), **TrustBlock** (emerald-500), and the palette **CTA** block (both saturated variants). Coloured rectangles are visually "highlight" moments — they earn their saturation by sitting on white. If you find yourself wanting a TrustBlock in an emerald zone, replace it with a FeatureGrid or HowItWorks instead, and let the TrustBlock anchor a white zone elsewhere on the page.

---

## Page-level rules

### Page anatomy

A page is a vertical stack of full-width **zones**. Each zone is either:
- A **white zone** (`var(--color-surface-base)`), or
- A **coloured zone** (`var(--color-surface-terracotta)` or `var(--color-surface-emerald)`).

The first zone after the main navigation is the **hero**. The final zone is the **footer**.

### Hero variants

- **Homepage hero**: Terracotta-50 background, curved bottom into white. Slightly taller than the sub-level variant.
- **Sub-level hero**: white background, no curvature, slightly smaller hero imagery. The **sub-navigation bar** (Neutral-900 background with sub-nav links in white) appears directly beneath the main nav. Sub-level heroes may transition directly into a coloured zone immediately after — they do not need a white-zone buffer before the first coloured section.

### Zone rhythm

The page rhythm grammar:

- At least **2 white blocks** must separate adjacent coloured zones.
- Coloured zones **alternate palettes**: Terracotta → (white blocks) → Emerald → (white blocks) → Terracotta → …
- A coloured zone contains **at least 2 blocks of content**, never a single solitary item.
- The footer (Neutral-900) is the only Dark Terracotta zone on the page.
- There is no enforced maximum number of zones per page, but the rhythm rules above prevent stacking too many coloured zones too close.

### Curves

A curve is a `border-radius`-style smooth concave shape on the top or bottom edge of a **coloured zone**, bowing outward into the adjacent white space.

- Every coloured zone that meets white has a curve at that edge.
- Coloured zones that meet white on both top and bottom curve on both edges.
- The homepage hero is a coloured zone with a curved bottom (the only edge it can have, since it sits beneath the nav).
- White zones never curve. The concave dip is always on the coloured side.

### Vertical spacing between blocks

Each block contributes its own top and bottom padding. The base values:

- Standard block: 100px top, 100px bottom.
- White block adjacent to a curved coloured zone: the curve-facing side gets +50px, making it 150px on that side.
- Coloured zone (Terracotta-50 or Emerald-50): the zone itself adds 100px padding-top and 100px padding-bottom *around* its blocks. The block's own internal padding sits inside this — so the visible space from curve to block content is the zone's 100px plus the block's internal padding. The block reads as its own entity floating inside the zone, not flush with the curve.

So two stacked white blocks have 200px between their contents. A white block above a curved Terracotta section has 150px of padding on its bottom edge (the side facing the curve), and the first block inside the Terracotta section has the zone's 100px above it as breathing room before its own content begins.

### Horizontal layout

- Max page width: **1440px**.
- Horizontal padding: **76px** on the left and right edges (token: `--layout-edge-padding`).
- Content area: 1288px wide.

**Two exceptions to the 76px symmetric padding rule:**

- **Blog block** (carousel) — anchors the first card to 76px from the left viewport edge, but has zero padding on the right so cards bleed past the right edge. The bleed is the carousel's whole point; it signals "there's more, scroll".
- **Integrations block** (marquee) — full-bleed on both edges. The two rows of logos extend past both viewport edges as part of the continuous-scroll pattern. The block's title still respects the 76px rule.

These are the only blocks that break the symmetric edge rule. Other blocks must use it.

---

## Block-level rules

### Two block constructions

Within a zone, content sits in one of two ways:

1. **Direct-on-zone**: content (heading, copy, imagery) sits directly on the zone's surface colour, without a wrapper. Used for hero, simple feature rows, testimonial walls.
2. **Contained-block**: content is wrapped in a rounded rectangle (20px radius, or 16px for small elements) with 48px internal padding, sitting inside the parent zone with margin around it.

A **contained-block inside a coloured zone** typically uses a deeper shade of the same palette as its background. Example: an Emerald-500 contained-block inside an Emerald-50 zone (the green "Over 100,000 business owners" block on the homepage). Contained-blocks on white can use any palette surface, including the deep emerald-500 and terracotta-500/-600 fills seen in the published pages.

### Card patterns

Cards within a block come in distinct patterns. A page should mix patterns rather than repeat one.

- **Icon-led**: filled rounded-square icon container (typically Emerald-50, 48–64px) at the top of the card.
- **Photo-led**: image fills the top portion of the card.
- **Number-led**: large numeral in a coloured circle as the leading visual.
- **Fragment-led**: a floating UI mockup as the visual element.
- **Checklist**: list of ticked items, often paired with copy.

No card pattern repeats more than twice on a single page.

### Buttons

Three styles, no exceptions:

- **Primary**: Dark Terracotta (Neutral-900) filled pill, white text. The default CTA on light surfaces.
- **Secondary**: White transparent pill, 1px Dark Terracotta stroke, Dark Terracotta text. Used alongside primary as a softer alternate.
- **Tertiary**: Emerald-500 filled pill, white text. **Restricted** to use inside the emerald ContainedBlock (since that block has an emerald-500 imageslot, the emerald CTA reads as a paired element). Never on white surfaces directly, never on Terracotta surfaces.

On dark backgrounds (the footer at Neutral-900, and the CTA block's saturated Terracotta-500 / Emerald-500 surfaces), primary and secondary invert:
- Primary becomes white pill with Dark Terracotta text.
- Secondary becomes white-stroked, white text.

All buttons are pill-shaped (`border-radius: 999px` / `--radius-pill`).

### Icons

Icons inside cards sit in **filled rounded-square containers**, typically Emerald-50, at 48–64px. Floating outline icons without a container are not used.

### Forbidden patterns

These patterns have been incorrectly invented by AI generation in the past and must NEVER appear:

- **No highlighter-style coloured boxes or markers behind headline text.** ANNA does not use coral/Terracotta-500 fills, marker strokes, or any other coloured backgrounds behind key words in headlines. Headlines are plain text only. Emphasis comes from copy, hierarchy, and surrounding composition — never from a coloured box around words.
- **No Display (ExtraBold 800) titles outside the page-level hero.** The Display weight is reserved for the single primary headline of the page. Section titles within blocks use H1 Bold (700) or smaller. The Product Hero block has two stacked headings — only the top one uses Display; its sub-section heading drops to H3.
- **No flipped curves.** Curves bow OUTWARD into white. A coloured zone's bottom edge curves DOWN into the white below; a coloured zone's top edge curves UP into the white above. White never curves into colour. Use explicit divider paths, not `transform: scaleY(-1)` flips.
- **No FAQ blocks inside coloured zones.** FAQ is white-only (rule 13).
- **No 3D icons in large image slots.** The 3D claymation icons in `assets/icons/` are for FeatureGrid card slots only (80–220px). They are not hero imagery, not feature-split imagery, not contained-block imagery.
- **No breaking the 76px edge-padding rule** outside the two documented exceptions (Blog right-bleed, Integrations full-bleed).
- **No rounded-square chrome around hero images.** Hero images are transparent PNGs that sit on the zone surface directly — no wrapper card, no rounded background plate.

---

## Block catalog

Every block component currently in the system. Each entry: what the block does, which zones it can be placed on, and any block-level rules that apply only to it. Preview files live alongside this README at `preview-{name}.html`.

### Nav and hero

- **Main Nav** — top navigation bar. Always present. Logo, primary nav links, sign-in/sign-up CTAs. Sits on whatever the first zone's surface colour is.
- **Sub-Nav** — Dark Terracotta (Neutral-900) bar with white sub-section links, used on sub-level pages directly below the Main Nav. Only place above the footer where Neutral-900 appears as a section background.
- **Homepage Hero** — Terracotta-50 zone, curved bottom into white, Display heading, transparent hero PNG. Opts out of the zone's 100px padding-top via the `.zone--hero` modifier.
- **Sub-level Hero** — white zone, no curves, Display heading, smaller hero PNG.
- **Product Hero** — composite block on a white zone: top Display heading + intro → product image → H3 sub-section heading → 3-column feature pill grid (terracotta-100 pills with dark check badges) → secondary CTA. The block uses Display once on its primary headline, then H3 on its sub-section heading — rule 14 holds. White zones only.

### Content blocks

- **ContainedBlock** — a single rounded rectangle of palette colour. Comes in terracotta (terracotta-100 base, terracotta-500 imageslot) and emerald (emerald-100 base, emerald-500 imageslot) variants. **White zones only** per rule 15. 20px radius, 48px internal padding.
- **FeatureGrid** — a grid of feature cards (4 variants A/B/C/D differ in card pattern: icon-led, photo-led, number-led, fragment-led). Cards adapt to parent zone (Clay-400 on white, white on coloured). Any zone.
- **HowItWorks** — sequenced steps. Two variants: `cards` (numbered cards in a grid) and `timeline` (connected steps in a row). Palette-aware. Any zone.
- **FeatureSplit** — 50/50 split with an image on one side and content on the other. `image-position` modifier swaps sides. Any zone.
- **TrustBlock** — an emerald-500 contained-block with bidirectional marquee chips. **White zones only** per rule 15 — it's a coloured rectangle that wants a clean white canvas to pop against, not an emerald zone where it would compete with the surrounding emerald-50.

### Social proof

- **Trust Bar** — single horizontal row of mixed trust signals: statements, Trustpilot widget, award badges (e.g. British Bank Awards × Smart Money People), publication mentions. Award badges are supplied as complete brand-issued SVGs and dropped into the host slot. White zones only — the varied colours of the items need a clean canvas.
- **TestimonialGrid** / **TestimonialCarousel** — quote-led testimonial cards in a grid or carousel layout. Any zone.

### Specialised conversion blocks

- **Comparison Table** — wide grid pitting ANNA against named competitors. Terracotta-500 spotlight band runs vertically behind the ANNA column, extending past the table's top and bottom with rounded corners. Three cell content types: text values, ✓/✗ icons, ○ for partial. **White or terracotta zones only**, NEVER emerald — the spotlight (terracotta-500) and category bars (terracotta-100) would clash with emerald-50.
- **Pros and Cons** — two side-by-side cards comparing advantages vs disadvantages. Each card has a 2px border with a heavier 6px top stroke (label-cap effect). Emerald border + emerald icons for pros; terracotta border + terracotta icons for cons. White zones only. Mixes both palettes inside the block — see rule 1 exception.
- **Pricing** — 3 base-plan cards (terracotta) + 1 add-on card (emerald) separated by a dark "+" connector. The popular plan card gets a 2px terracotta-500 border, a "Most Popular" badge, and a primary (Dark Terracotta filled) CTA. Other cards use the secondary (stroke-only) CTA. Two-column header layout (heading left, intro right). Card heights auto-equalise via `align-items: stretch` and `margin-top: auto` on CTAs. White zones only. Mixes both palettes — see rule 1 exception.
- **Blog** — horizontal carousel of article cards. Anchors first card to 76px from left viewport edge; right edge open so cards bleed past it (the "scroll to see more" signal). Each card: 380px wide, 1.5:1 image at top, article-type tag in terracotta-500, two-line title, meta. Arrows at bottom-left. White zones only. **Breaks the symmetric 76px edge rule** by design — see Horizontal Layout exception.
- **Integrations** — marquee of integration logos in two rows scrolling in opposite directions. Each row's content is duplicated 4× so the track stays gap-free at viewports up to ~2800px. Logos cap at 96×48 inside 300×120 cards with neutral-100 borders. Pause-on-hover; respects `prefers-reduced-motion`. White zones only. **Breaks symmetric edge padding** on both sides — see Horizontal Layout exception.

### Closing blocks

- **CTA block** — palette-saturated full-width band (Terracotta-500 or Emerald-500), heading + primary CTA. Used as a section closer. Either palette variant.
- **FAQ accordion** — expandable Q&A list. **White zones only** (rule 13). Typically pair with a CTA block on a closing white zone before the footer.
- **Footer** — Neutral-900 surface with outward-bowing top curve. The only Dark Terracotta zone on the page apart from the Sub-Nav.

---

## Typography rules

- Family: **Inter only**.
- Default body copy colour: **Dark Terracotta (Neutral-900)**, not pure black.
- Headings: Bold (700) by default. Tracking -2.5%. Line-height 115% from Display through H4, 150% from H5 onward.
- Body: Regular (400) by default, with Medium (500) and Bold (700) variants available. Link variant: Terracotta-500, underlined, Regular weight. Tracking -1.0%. Line-height 150%.
- Use the desktop scale tokens at 1024px+, the mobile scale below that.

---

## Composition guidance

When given a copy brief, the page should be composed by:

1. **Identifying the page type** (homepage or sub-level) and selecting the matching hero.
2. **Mapping copy sections to block components** — not inventing new blocks.
3. **Sequencing blocks** to satisfy the rhythm rules: alternate coloured/white zones, alternate Terracotta/Emerald palettes, ≥2 white blocks between coloured zones, ≥2 content blocks within each coloured zone.
4. **Choosing card patterns** to vary across the page — no pattern more than twice.
5. **Placing a primary CTA** (the "Click the button to start now" coral contained-block CTA, or equivalent) at appropriate breakpoints — typically mid-page and pre-footer.
6. **Closing with the footer** (Dark Terracotta), preceded by no other dark zones.

A well-composed page reads as a rhythm of warm colour, white breath, warm colour, white breath, with content variety across the cards inside.

---

## What this repo does NOT cover

- Photography style and content (images are placeholders at this stage; the system describes their containers, not their content).
- Hand-drawn marker frames, scribbles, and other illustration-layer decoration. These exist as Figma vector assets and are out of scope for the structural system here.
- Animation and interaction states beyond hover/active button states.
- Form components and account-management flows (this system is for marketing pages only).

---

## Open assumptions awaiting confirmation

**Resolved (left in tree for traceability):**

- **Heading weights**: Display ExtraBold (800), H1 Bold (700), H2–H6 SemiBold (600). Confirmed.
- **Logo**: confirmed. `assets/logo/anna-logo.svg` is the canonical brand wordmark (filled `--color-illustration-terracotta`). For use on dark surfaces, the SVG can be inlined and the fill swapped to `currentColor` so it inherits white from the parent.
- **Sample-page edge-padding drift**: ~~80px vs 76px~~ — *resolved*; `sample-sublevel-page.html` now uses the canonical 76px.
- **HowItWorks cards palette adaptation**: ~~needed a patch~~ — *resolved*; rule now lives in `preview-howitworks-v2.html` at top level.
- **Marquee tokens for Integrations**: ~~not in canonical~~ — *resolved*; promoted to `tokens.css` and `sample-sublevel-page.html` `:root`.
- **ContainedBlock wrapper**: ~~missing from preview~~ — *unchanged*; preview still shows just `.anna-contained-block`, but the canonical `sample-sublevel-page.html` demonstrates the wrapper usage. Build scripts wrap manually when pulling from the preview. Could be improved by adding the wrapper to the preview at some point.
- **Page rhythm — hero followed by curve**: ~~causes flat sections~~ — *documented*; the rule is now followed in every stress-test page (Hero → divider → coloured zone).
- **Block-level padding inconsistency**: ~~96px in canonical, 48px in trust bar~~ — *resolved*; every block now uses `var(--layout-block-padding)` (100px). The curve-adjacent 150px exception still applies via the existing `.zone--white.curve-above/curve-below` rules.
- **HowItWorks `:not()` empty-parens bug**: ~~hidden desktop timeline polish~~ — *resolved*; `preview-howitworks-v2.html` rules are now top-level, no `:not()`. Dashed connector, larger circles, centered CTA all working.
- **Closing white zone needs `curve-below`**: ~~missed in invoicing build~~ — *documented*; all current stress-test pages include `curve-below` on the closing zone so the 150px before the footer fires.

**Still open:**

- **Shadow scale**: placeholder values in `tokens.css`. Awaiting screenshot of Otter 1.0 Shadows and Blurs page.
- **Rule 15 violations in older pages**: `sample-sublevel-page.html` (Auto Accountant) and `sample-businessbanking-page.html` both predate Rule 15 and have ContainedBlock/TrustBlock inside coloured zones. They serve as the canonical CSS source so we haven't restructured them — but they're not exemplars of the current rules. Future cleanup should re-author these pages to comply, or note them as "historical" in the file headers.
- **Tokens.css not sourced by sample pages**: each page redefines its own `:root` rather than linking to `tokens.css`. Token values are kept in sync manually. A cleaner architecture would have `sample-sublevel-page.html` reference `tokens.css` via `<link>`. Deferring this until Claude Design ingestion confirms which approach it prefers.
