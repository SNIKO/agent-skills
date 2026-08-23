# <Change>

## Problem and outcome

<!-- What is wrong or missing today, for whom, and what becomes observably different once this ships — not the proposed solution. Shape this to the change: a sentence or two for a single, simple cause; bullets when there are several distinct pains or several distinct observable outcomes worth telling apart. Do not stretch a simple change into a paragraph it doesn't need, and do not split a simple change into bullets it doesn't need. -->

## Acceptance criteria

<!-- Stable IDs; the spec and plan reference them. This is the only place required behaviour is stated.
Apply due diligence, not exhaustive coverage: list what a reviewer actually needs to sign off on — new or changed behaviour, edge cases with real product consequences, contracts another stage would otherwise miss. Do not list what already follows obviously from the outcome, restate the same behaviour from multiple angles, or pad the list to look thorough. A short list where every item decides something beats a long one that doesn't. -->

- **AC-1:** Given ..., when ..., then ...
- **AC-2:** ...

## Out of scope

<!-- Only exclusions a reasonable reader would otherwise assume are included. Do not list an in-scope section: the acceptance criteria are the scope. -->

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

- [`../research/<subject>/report.md`](../research/<subject>/report.md) — <what it established, and which AC or feasibility claim depends on it>
