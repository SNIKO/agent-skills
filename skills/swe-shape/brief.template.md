# <Change>

## Problem and outcome

<!-- One short paragraph. Who or what has which problem today, and what becomes observably different. Not the proposed solution. -->

## Scope

<!-- What the change must cover, as short capability boundaries — not testable behaviour, not Given/When/Then, not a mechanism. List as many single-line items as the change genuinely touches; each names one capability, actor, or condition. Exact, testable acceptance criteria are written into spec.html per section once the design exists — do not anticipate them here. -->

- ...
- ...

## Out of scope

<!-- Only exclusions a reasonable reader would otherwise assume are included given Scope. Do not restate Scope negated. -->

- ...

## Non-negotiables

<!-- Only constraints that bind the solution and are NOT derivable from the repository: compatibility windows, regulatory or security rules, "must not touch X", external contracts, hard dates. Not coding conventions, not chosen mechanisms. Omit the section when there are none. -->

- ...

## Feasibility

- **Repository fit:** <existing seam, conflict, or missing capability; cite `path:symbol` where material>
- **Main uncertainty:** ...
- **Complexity:** Low | Medium | High
- **Risk:** Low | Medium | High
- **Recommendation:** Proceed | Narrow | Blocked | Stop

<!-- For `Blocked` or `Stop` only, add a short `## Blocker` section naming the decision that cannot yet be made and linking the research question that would resolve it. Omit it otherwise; this is not a backlog. -->

## Research used

<!-- Direct links to the reports this brief relied on, so downstream stages never scan the index. Omit when none. -->

- [`../research/<subject>/report.md`](../research/<subject>/report.md) — <what it established, and which Scope item or feasibility claim depends on it>
