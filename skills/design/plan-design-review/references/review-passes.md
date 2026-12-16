# Review Passes

Each pass: rate 0–10, list findings, run the decision protocol from `SKILL.md` §6 for each finding, edit the plan with approved fixes, re-rate. "Fix to 10" describes what the plan must contain for a 10.

## Pass 1 — Information architecture

**Rate:** Does the plan define what the user sees first, second, third on each screen, and how screens connect?

**Fix to 10:** an information hierarchy per screen and a navigation map, as ASCII in the plan:

```
[Screen: Projects]
 1. Page title + primary action "New project"
 2. Project list (name, owner, updated)  ← main job
 3. Filters (secondary, collapsible)
 Nav: Projects → Project detail → Settings ; back via breadcrumb
```

Apply constraint worship: if the screen could show only three things, which three?

**Persuade surfaces** (landing, pricing, waitlist, campaign, comparison pages) must also settle:

1. **One primary action**, named; nothing competes with it in the first viewport; the closing call to action repeats it.
2. **Named objections** — the visitor's top objections, each answered where it arises (real FAQ, comparison, guarantee).
3. **Proof beside each claim** — a real customer, quote or figure next to the claim it supports. Unsupported claims are cut or marked `[Needs proof: …]`. Ask the user for proof; never invent it.
4. **A real risk reversal** the business actually offers (free plan, trial, no card, refund). Never invent one.
5. **Index decision** — ad-only or time-bound pages are `noindex`; indexed pages have a real title and description.

## Pass 2 — Interaction state coverage

**Rate:** Does the plan specify loading, empty, error, success and partial states for every UI feature?

**Fix to 10:** a state table in the plan, describing what the user **sees**, not what the backend does:

```
FEATURE           | LOADING        | EMPTY                    | ERROR                  | SUCCESS        | PARTIAL
------------------|----------------|--------------------------|------------------------|----------------|-----------------
Project list      | 5 row skeleton | "No projects yet" + New  | inline retry, keeps    | list           | stale badge on
                  |                | project + import link    | last data              |                | rows that failed
```

Also check: disabled and read-only states, validation (inline vs. on submit), optimistic updates and their rollback, destructive-action confirmation and undo, permission-denied, offline/slow network, very long content and zero/one/many items.

## Pass 3 — User journey and emotional arc

**Rate:** Does the plan consider what the user feels at each step, not just what they click?

**Fix to 10:** a storyboard (create it without asking — it records the plan, it approves nothing new):

```
STEP | USER DOES             | USER FEELS        | PLAN SPECIFIES?
-----|-----------------------|-------------------|----------------------------
1    | Arrives from invite   | curious, unsure   | ? who invited, what this is
2    | Creates first project | wants quick win   | ? template or blank
...
```

Check three time horizons: first 5 seconds (visceral — is it clear and credible?), first 5 minutes (behavioral — can they finish the core task without help?), long term (reflective — does the 1000th use stay fast; are power-user shortcuts specified?). Check first-run vs. returning user, and where the user is likely to abandon.

## Pass 4 — Generic-UI risk

**Rate:** Does the plan describe specific, intentional UI, or default patterns anyone would produce for this category? Read `generic-ui-catalog.md` first.

1. **Classify the surface** by what the visitor's win looks like, per section if mixed:
   - **Persuade** — landing, pricing, campaign: they decide and act.
   - **Operate** — app UI, dashboards, settings, editors: they finish a task.
   - **Read** — docs, articles, changelogs: they understand something.
   - **Experience** — portfolio, gallery, showcase: they are inside the work.
2. Apply that mode's rules and the universal rules from the catalog.
3. Record each hard-rejection hit and each litmus check (YES/NO with evidence from the plan). Any unresolved hard rejection caps this pass at 7.

**Fix to 10:** replace vague descriptions with named decisions:

- "Clean, modern UI" → meaningless; name typeface, scale, accent, density.
- "Cards with icons" → what makes these different from every starter template? Are cards needed at all?
- "Hero section" → what makes it feel like *this* product?
- "Dashboard with widgets" → which three numbers matter, and what does the user do next?
- "Trusted by thousands" → supplied proof beside the claim, or no claim.

## Pass 5 — Design-system alignment

**Rate:** Does the plan use the project's design canon? With no canon, rate how explicitly the plan specifies tokens (color, type scale, spacing, radius, elevation, motion) and components — missing specs are findings.

**Fix to 10:** annotate plan UI with concrete tokens and existing components (cite tokens by their path or variable name, e.g. `--color-accent`, `{spacing.4}`). For each **new** component the plan introduces: does an existing one already cover it? does it fit the existing vocabulary? where will it be registered? With no canon, record "establish a design system" as a recommended follow-up rather than inventing one inside the plan.

## Pass 6 — Responsive and accessibility

**Rate:** Does the plan specify layout per viewport and the accessibility contract?

**Fix to 10:**

- **Responsive:** intentional layout per breakpoint (e.g. 375 / 768 / 1280 px) — what moves, collapses, hides or changes interaction, not "stacks on mobile". Navigation pattern on small screens. Touch vs. hover behaviour. Behaviour between breakpoints and at 200–400 % zoom.
- **Keyboard:** tab order, focus visibility, focus management on dialogs/route changes, shortcuts, no traps.
- **Screen readers:** landmarks, heading order, accessible names for icon-only controls, live regions for async status, form label/error association.
- **Visual:** body text ≥ 16 px, contrast ≥ 4.5:1 for text and ≥ 3:1 for UI components and focus indicators, information never conveyed by color alone, visible labels (no placeholder-as-label).
- **Targets and motion:** touch targets ≥ 44 × 44 px (WCAG 2.2 minimum is 24 × 24), `prefers-reduced-motion` honoured.

## Pass 7 — Unresolved design decisions

Start from choices left open in earlier passes. For each new item, cite an element that actually exists in the plan, canon or a sketch; if its existence is uncertain, keep the item conditional and say what must be verified. Do not invent controls or reopen accepted outcomes.

```
DECISION NEEDED              | IF DEFERRED, WHAT HAPPENS
-----------------------------|----------------------------------------
Empty state for search       | Engineer ships "No results found."
Mobile navigation pattern    | Desktop sidebar hides behind a hamburger
Delete: confirm or undo?     | Inconsistent per screen
```

Each row is one decision with recommendation, reason and alternatives. Edit the plan as each is made; unanswered rows go to **Unresolved decisions**.

## After Pass 7

If sketches were made and the passes changed structure, states or layout, offer once to update them. Then write the required outputs (`SKILL.md` §8).
