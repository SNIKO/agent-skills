---
name: swe-review
description: "Review an SWE brief, research report, spec, delivery plan, execution state, implementation diff, branch, or pull request. Use for fresh-context, evidence-backed findings before the human chooses the next action."
disable-model-invocation: true
---

# Pipeline

Two scales share the same skills:

- **Change** — one coherent outcome: `swe-shape` → `swe-spec` → [`legacy-plan`] → [`swe-worktree`] → `swe-execute` → `swe-review`.
- **Project** — several outcomes that only work as one architecture: `swe-shape` → `swe-spec` → `swe-decompose`, then each work item runs `swe-spec` → [`legacy-plan`] → [`swe-worktree`] → `swe-execute` → `swe-review` inside the project directory.

`swe-research` is available at any point.

Each stage runs in its own session — that separation is what makes this review independent. Assume no memory of the session that produced the target.

- **This stage:** review one artifact or one code change with fresh context.
- **Reads:** the review target, its upstream artifacts, and the repository. Artifacts are `brief.md` (problem and scope, from `swe-shape`), `spec.html` (design and component contracts, from `swe-spec`), `roadmap.md` (work items and their lifted contracts, from `swe-decompose`), `plan.md` (slice ordering, from `legacy-plan`), `state.md` (execution progress, from `swe-execute`), research reports (from `swe-research`), and, for code review, any prior review record for the same work under `.swe/code-review/`.
- **Writes:** nothing for artifact review. Code review persists its workspace, findings ledger, and every run's output under `.swe/code-review/`, described in the code-review reference — this is the one durable state this skill keeps.
- **Next:** the user decides whether to revise, return upstream, or proceed.

# Purpose

Provide an independent, concise review of either an SWE artifact or changed code. Optimize for confirmed, actionable findings rather than volume.

# Modes

Choose exactly one mode from the user's target:

- **Artifact review:** `brief.md`, `spec.html`, `roadmap.md`, `plan.md`, `state.md`, or a research `report.md`.
- **Code review:** pull request, branch, commit range, staged changes, unstaged changes, or an implementation checked against SWE artifacts.

When the target is ambiguous and artifact and code review would produce materially different scopes, ask one clarifying question. Otherwise infer the mode from the path or request.

# Project Scope

When the target sits inside a project directory, the review boundary is the item, never the whole project:

- **A work item's `spec.html`** is judged only against its own authoritative upstream, scoped in the artifact-review reference. A decision the parent already made is not this item's defect; a parent contract this item restates, contradicts, or silently widens is.
- **A project's `spec.html`** is reviewed at project depth: cross-item contracts must be exact, item-internal detail must not be. Detail past the seam is a real finding — it pre-empts an item's own design.
- **Code** is reviewed against the component contract(s) of every item it touches, at whatever boundary the user presents — a change, one item, or several items they combined into one branch themselves. There is no delivery-group boundary to match against.

# Workflow

1. Identify the exact review target and scope.
2. Read the corresponding reference completely:
   - artifact review: [references/artifact-review.md](references/artifact-review.md)
   - code review: [references/code-review.md](references/code-review.md)
3. Apply repository rules before general review preferences.
4. Treat the target as if entering with fresh context: verify its claims and do not defend decisions because they appeared earlier in the conversation.
5. Return only verified, deduplicated, actionable findings in the reference's output format.

# Shared Rules

- Prefer no findings when no concrete issue crosses the applicable review threshold.
- Review the requested artifact or changed behaviour and directly affected context, not the whole repository.
- Treat missing requirements or evidence as unknown; do not invent them.
- Match repository conventions and stated priorities when they differ from generic preferences.
- Distinguish blocking correctness or decision gaps from optional improvements.
- When verifying a material claim requires substantial repository impact analysis, an external probe, or a reproducible experiment, check `.swe/research/INDEX.md` and then run `swe-research` if needed, citing the report; keep ordinary source inspection inside the review.

# Autonomy

Read artifacts, source, diffs, branches, and history, and run read-only inspection and non-destructive repository checks without asking. Artifact review writes nothing. Code review writes and retains files only under `.swe/code-review/`, exactly as described in the code-review reference — never elsewhere, and never delete or overwrite a prior run's directory.

Ask first before authenticated, paid, mutating, or otherwise consequential external research.

Never edit the reviewed artifact or code; the user decides what to fix after seeing the findings.

# Output

Use the selected reference's exact output structure. State the review mode and target clearly. If no confirmed findings remain, say so directly.
