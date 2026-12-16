# Generic-UI Catalog

Patterns that signal "nobody made a decision here". Use them as evidence in Pass 4; each finding names the pattern and the plan text that triggers it. A pattern is fine when the brief explicitly asks for it.

## Hard rejections

Flag if any apply:

1. Generic card grid as the first impression.
2. Beautiful image with a weak or absent brand.
3. Strong headline with no clear action.
4. Busy imagery behind text.
5. Several sections repeating the same mood statement.
6. Carousel with no narrative purpose.
7. App UI built from stacked cards instead of a layout.

## Litmus checks (YES/NO with evidence)

1. Is the brand or product unmistakable in the first screen?
2. Is there one strong visual anchor?
3. Is the page understandable by scanning headings only?
4. Does each section have one job?
5. Are the cards actually necessary?
6. Does motion improve hierarchy or atmosphere, or only decorate?
7. Would it still feel premium with every decorative shadow removed?

## Rules by surface mode

**Persuade**

- The first viewport reads as one composition, not a dashboard.
- Hierarchy: brand > headline > supporting sentence > call to action.
- First-viewport budget: brand, one headline, one supporting sentence, one action group, one image.
- No cards in the hero; cards only where the card *is* the interaction.
- One job per section: one purpose, one headline, one short supporting sentence.
- One authored motion moment, eased out from an already-visible state; hover effects only where they carry information.
- Product language, not design commentary. If deleting 30 % of the copy improves it, keep deleting.

**Operate**

- Calm surface hierarchy, strong typography, few colors, one accent.
- Dense but readable; minimal chrome.
- Structure: primary workspace, navigation, secondary context.
- Avoid dashboard-card mosaics, thick borders, decorative gradients, ornamental icons.
- Copy is utility language — orientation, status, action.
- Section headings say what the area is or what the user can do there.

**Read**

- One reading column, 65–75 characters per line.
- Headings sit closer to what follows than to what precedes.
- Wayfinding is a feature: where am I, what is next, how do I search.
- A docs index is not a landing page: no hero, no call-to-action theatre.

**Experience**

- The work fills the first viewport; chrome earns every pixel.
- One authored transition, not a scroll-jacked tour.
- Never crop the work to fit a template.

## Universal rules

- Color defined as named tokens/variables, not ad-hoc values.
- A deliberately chosen display typeface; system/default stacks (Inter, Roboto, Arial, `system-ui`) are not a display voice. A neutral sans is fine for UI/body text when the plan assigns it that role.
- Body text ≥ 16 px; text contrast ≥ 4.5:1.
- Visible labels on form fields; placeholder is never the only label.
- Visited and unvisited links are distinguishable in reading content.
- More space above a heading than below it.
- Browser surfaces are themed: selection color, caret, focus ring, scrollbars, tabular numerals for data.
- Shadows have offset and soft blur; a zero-offset colored glow is decoration, not depth.
- Secondary text on a colored surface is tinted from that hue, not neutral gray.
- Light or dark comes from the usage scene (who, where, what light), not the product category.

## Default-look blacklist

1. Purple/indigo gradients or blue-to-purple schemes.
2. The three-column feature grid: icon in colored circle + bold title + two-line description, ×3.
3. Icons in colored circles as section decoration.
4. Everything centred.
5. The same large border-radius on every element.
6. Decorative blobs, floating circles, wavy dividers.
7. Emoji as design elements (in headings, as bullets).
8. Colored left border on cards.
9. Generic hero copy: "Welcome to X", "Unlock the power of…", "Your all-in-one solution…".
10. Cookie-cutter rhythm: hero → 3 features → testimonials → pricing → CTA, all the same height.
11. Gradient text, glassmorphism, grid-paper or radial-glow backgrounds, logo marquees.
12. Eyebrow chips or kicker labels above every heading; numbered section labels.
13. Nested cards; monotonous spacing; flat type hierarchy; oversized H1 with extreme negative tracking.
14. Stock-photo hero; left-text/right-image hero by default; generic testimonial block; "hero metric" row of unsupported numbers.
15. Modal as the default container; generic labels ("Learn more", "Get started") on every action.
16. Motion tells: bounce easing, entrance from `scale(0)`, pulsing status dots, hover motion without a hover-capable check, animation on high-frequency actions, slow control transitions.

## The three default looks

Generated interfaces tend to land in one of three looks regardless of product: (1) cream background, high-contrast serif display, terracotta or red accent; (2) near-black with one neon accent and glowing edges; (3) newspaper hairlines, italic serif display, tiny tracked monospace labels. Each is fine when asked for. If the brief left the look open and the plan landed in one anyway, or someone could guess the look from the product category alone, flag it and ask for a direction grounded in this product's users and context.
