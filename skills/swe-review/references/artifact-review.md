# Artifact Review

# Objective

Independently determine whether one SWE artifact is ready for the next human-controlled step or, for execution state, factually safe to resume from. Find decision-changing omissions, contradictions, unsupported claims, infeasible assumptions, unnecessary prescription, duplicated ceremony, and inaccurate progress.

# Scope

Review exactly one primary artifact. Read only:

- its authoritative upstream artifacts;
- the research reports it links, and the saved artifacts needed to verify their claims;
- repository guidance and source needed to verify material claims;
- existing structure or contracts directly affected by the proposal.

For `spec.html`, use its table of contents to scope the review to the sections in question when the user names an area; otherwise review the whole document. For a work item's `spec.html`, the item's `roadmap.md` entry and the parent sections it names as binding are its authoritative upstream; read those, not the whole project architecture.

Do not use conversational rationale as a substitute for written evidence. Do not review downstream artifacts unless the user explicitly requests consistency review across them.

# Workflow

1. Identify artifact type from its content or filename.
2. Read the primary artifact and its declared upstream dependencies.
3. Inspect the smallest repository and external evidence needed to verify important feasibility or contract claims.
4. Apply the matching rubric below.
5. Challenge the artifact with these cross-cutting questions:
   - What assumption could invalidate the recommendation?
   - Is there a materially smaller or simpler coherent option?
   - Does this artifact decide something owned by another stage?
   - Does it repeat upstream information instead of linking it?
   - Would a reviewer know exactly which unresolved issue blocks the next step?
6. Verify every candidate finding, deduplicate overlaps, and remove preferences without concrete impact.
7. Assign a verdict using the rubric and return the required format.

# Artifact Rubrics

## Brief

Consider it ready for the next step when:

- the problem and desired outcome are distinct from the proposed solution;
- excluded behaviour is coherent and `Scope` is the only statement of what the change must cover;
- `Scope` items are capability boundaries, not exact testable behaviour, thresholds, or Given/When/Then — that precision belongs to `spec.html`;
- repository fit, complexity, risk, and main uncertainty are evidence-backed enough for the decision;
- the delivery depth is proportional to risk and uncertainty;
- assumptions that block the next step are explicit;
- it is bullet-driven and skimmable — no long prose paragraphs outside `Problem and outcome`, and no fixed length excuses incoherent or entangled `Scope`.
- it is proportional to the change — no padding, and not compressed past what the scope needs.

Apply the boundary test: every statement must still be true if the codebase were rewritten in another language. Flag solution choices, mechanisms, and contracts that have leaked in — especially through Non-negotiables.

Flag as blocking when the brief could authorize the wrong product behaviour, relies on an unsupported feasibility claim, cannot distinguish completion from partial success, or states `Scope` items so vague they don't bound anything. Do not flag a missing in-scope list beyond `Scope`, or a missing exact-behaviour section; those are deliberately absent.

## Research report

Consider it complete when:

- it directly answers the repository, external-system, feasibility, behaviour, or impact question;
- the investigation is broad enough for the claim, including producer and consumer paths for repository-wide impact questions;
- important repository claims cite paths and symbols;
- live or experimental claims link sanitized, reproducible scripts and outputs when those artifacts are needed;
- external claims identify authoritative sources, observation date, representative inputs, and material limitations;
- facts, interpretations, limitations, and implications are distinguishable;
- `Current understanding` is true today and consistent with the newest finding;
- superseded findings are marked rather than deleted, and front matter records `updated` and `verified-against`;
- the subject boundary is coherent — the report is not two unrelated subjects sharing a directory.

Flag shallow text search presented as repository-wide safety, documentation presented as observed runtime behaviour, missing probe artifacts, unreproducible experiments, leaked secrets, unsupported certainty, a stale standing summary contradicted by a later finding, and duplication of a subject that already exists in the corpus.

## Spec

`spec.html` spans high-level structure and exact contracts in one document, and different sections legitimately sit at different depths. Review each section **at the depth it claims**, not against a fixed template. A shallow section is not a defect; a shallow section presented as implementable is.

Consider it ready for the next step when:

- it reads top-down — overall idea and how the pieces fit before any one part in detail — and is grouped by domain area;
- structural decisions trace to the brief or to evidence, and no product requirement is silently invented;
- components have coherent responsibilities, ownership, and reasons to change; dependency direction, mutation, state, retries, idempotency, and failure ownership are clear where relevant;
- the approach was challenged against a credible simpler alternative;
- every section that claims exact-contract depth is complete and internally consistent: API, module, event, schema, migration, compatibility, configuration, and failure details are exact, and existing paths, symbols, commands, and conventions are verified;
- private implementation remains flexible unless an invariant requires precision;
- every section that claims exact-contract depth states its component's contract as `Input`/`Responsibility`/`Output`, each `Responsibility` traceable to a brief `Scope` item, and `Input`/`Output` shapes are exact enough for deterministic verification;
- sections do not contradict each other across depths;
- sections have meaningful headings, references name those headings clearly, and links resolve.

Flag circular or impossible dependencies, ownerless invariants, coupled responsibilities, missing failure transitions, invented repository details, mismatched names or types across seams, unsafe migration states, vague failure semantics, implementation-by-prose, private methods or algorithms specified without a correctness, security, or contract reason, and an exact-contract section with no stated component contract or with one whose `Responsibility` traces to no `Scope` item.

Flag as blocking any place where a deeper section silently reverses a shallower one: that is a decision the human never made.

## Delivery plan

Consider it executable when:

- a separate plan is justified;
- slices deliver complete behaviour or independently useful risk reduction;
- dependencies are explicit and intermediate states remain valid;
- early slices reduce important uncertainty or deliver thin end-to-end value;
- each slice references the authoritative `spec.html` sections and the component contract(s) it implements, with deterministic verification;
- contracts and coding instructions are not duplicated from the spec;
- the plan is small enough to execute and review.

Flag horizontal placeholder layers, unsafe sequencing, future-dependent incomplete tasks, duplicated low-level design, and plans that should be omitted or split.

## Roadmap

Consider it executable when:

- the project spec was ready to decompose: every contract crossing an item boundary is exact, and item-internal detail is not;
- items are cut along outcomes rather than technical layers, and each is specifiable on its own from the section it cites;
- each item's contract — `Input`, `Responsibility`, `Output` — matches the project spec section it was lifted from, unchanged;
- item-to-item dependencies are real: a named `Input` matches another item's declared `Output`, not a shared file;
- the roadmap contains no design beyond the lifted contract: no schemas, interfaces, or elaboration the spec section does not already state;
- statuses match what is actually on disk;
- no item assigns itself a branch, worktree, or delivery group — that is the user's call, later, through `swe-worktree`.

Flag items that only add stubs or horizontal layers, items cut around a contract the spec has not settled, a contract that drifted from the spec section it cites, renumbered or re-slugged existing items, and any branch, worktree, or delivery-group assignment recorded in the roadmap.

## Execution state

Consider it safe to resume from when:

- completed, current, blocked, and remaining work match the repository and plan;
- verification commands and results are factual and scoped correctly;
- failed or skipped checks are not represented as passing;
- specification-impacting discoveries identify the earliest affected artifact;
- notes contain only context needed to resume rather than copied specification.

Flag false completion, stale dependencies, hidden divergence, unverifiable test claims, and state that would send the next session down the wrong path.

# Finding Threshold

- **Blocking:** The artifact cannot safely advance because of a contradiction, unsupported key assumption, infeasible design, missing shared contract, unsafe sequencing, or inability to verify required behavior.
- **Warning:** A concrete gap should be corrected before advancing but does not invalidate the core direction by itself.
- **Suggestion:** Optional improvement with clear review value; report it, then let step 6's verification pass decide whether it survives.

Do not report:

- wording or formatting preferences;
- missing sections that do not apply;
- implementation details deliberately owned by a later stage;
- concerns already resolved by linked authoritative evidence or a credible research report;
- speculative scale, security, or compatibility requirements not established by context.

# Assessment

- **Ready:** No confirmed findings or suggestions only.
- **Revise:** One or more warnings or blocking issues can be corrected in this artifact.
- **Return upstream:** The artifact depends on a missing product decision, evidence, or change to an earlier artifact.

# Output Format

```markdown
## Artifact Review — `<path>`

**Type:** Brief | Research report | Spec | Roadmap | Delivery plan | Execution state
**Assessment:** Ready | Revise | Return upstream

### Summary
<Two or three sentences describing readiness and the most important reason.>

### Findings

No confirmed findings.

<!-- Otherwise list in severity order. -->

**B1 · <Short title>**
`<path>#<section>`

**Problem:** <Concrete issue and evidence.>

**Impact:** <Why advancing with it is unsafe or costly.>

**Correction:** <Smallest useful change or upstream decision needed.>

### Evidence gaps

None.

<!-- Include only gaps that prevented verification or a safe next step. -->
```

Use `B<n>`, `W<n>`, and `S<n>` for blocking, warning, and suggestion findings.
