# Code Review

# Objective

Run a repository-aware review that scales to change risk, checks implementation against available intent and SWE artifacts, uses focused specialist agents, verifies their findings, and returns one concise actionable verdict.

# Scope Resolution

Resolve the diff in this order:

1. User-provided PR number or URL: use PR diff, title, body, comments, and linked requirements when available.
2. Current branch with an open PR: review the PR diff and warn if local changes are outside scope.
3. Branch commits ahead of main or master: review `<base>...HEAD` and warn about local changes.
4. Staged changes.
5. Unstaged changes.

Print one scope line and at most one material out-of-scope warning.

# Repository Context

Read the smallest useful set of:

- root and nearest `AGENTS.md`;
- `CLAUDE.md` and relevant `.agents/` rules;
- PR or issue requirements;
- `.swe/<change>/brief.md`, `spec.html`, `plan.md`, `state.md`, and the `.swe/research/*/report.md` reports those artifacts link, with saved artifacts when a claim depends on them;
- package or module documentation directly affected by the diff.

Repository rules override general preferences. Treat unstated requirements as unknown.

# Review Workspace

For Standard or Comprehensive review, create a temporary directory such as `.tmp/code-review/<context>/<timestamp>/` containing:

- `shared-context.md`: scope, intent, acceptance criteria, repository profile, rules, base/head refs, selected agents, and the finding schema below;
- `manifest.tsv`: changed path, status, lines, kind, risk tags, importance tier, and assigned agents;
- `diffs/`: one patch per changed file;
- `agent-inputs/<agent>.md`: only assigned patches and exact surrounding files the agent may inspect.

## Importance Tier

For each changed file, the coordinator assigns an `importance` tier (`High`/`Medium`/`Low`) in `manifest.tsv` using cheap, read-only signals — do not build a full dependency graph or a deep history analysis; this is a calibration hint, not a research task:

- **Centrality**: how many other files reference this file's exported symbols (a scoped grep/reference search already touched during scope resolution counts; do not launch a new exhaustive search purely for this).
- **History**: commit frequency and recency for the file (e.g. commit count and last-commit date from `git log --follow -- <path>`) and distinct author count — frequent, recent, multi-author activity signals active/central code; a file untouched for a long time with a single author signals isolation.
- **Role**: core domain/business logic or shared library vs. generated code, vendored output, one-off scripts, examples, fixtures, or a path repository rules already mark deprecated/legacy.

Default to `Medium` when signals are mixed, unavailable, or the file is small relative to the change. Record the tier plus the one or two signals that produced it so specialists do not recompute it.

`design` and `code-quality` use this tier directly to calibrate how much churn a proposed fix may cost (see their `<importance_gate>`). Other specialists use their own domain-specific realism criteria instead — a real bug, an exploitable vulnerability, or a stated requirement gap matters regardless of the file's importance tier; do not let this tier suppress those.

Do not paste the complete diff into every agent prompt. Remove temporary review files before completion unless repository rules require retention.

Agent prompts are in `agents/` relative to the `swe-review` skill directory.

# Noise Filtering

Exclude lockfiles, vendored/generated/minified/source-map output, and pure formatting churn from normal review unless they are the only changes or directly affect runtime, release, or required generated consistency.

Never exclude migrations, public schemas, security policy, CI/release configuration, infrastructure, auth, crypto, or generated artifacts that affect runtime behaviour merely because they look generated.

# Risk Tiers

## Quick

Use for tiny, low-risk changes: normally at most 50 effective changed lines, at most 5 files, no production behaviour risk, deleted tests, or high-risk tags.

Run `agents/quick-review.md`.

## Standard

Use for bounded moderate changes: normally at most 200 effective lines and 20 files with no high-risk tags.

Run in parallel when supported:

- `agents/design.md`
- `agents/bugs-and-regression.md`
- `agents/code-quality.md`
- `agents/documentation.md` only when documentation, examples, public text, or agent instructions changed or are required

## Comprehensive

Use when thresholds are exceeded or any material high-risk tag applies:

- auth, permissions, sessions, crypto, secrets, or trust-boundary parsing;
- payments, deletion, persistence, migration, concurrency, retry, or timeout behaviour;
- public API, SDK, CLI, event, schema, or serialization contracts;
- deployment, CI, infrastructure, packaging, dependency, or toolchain changes;
- cross-cutting restructuring, deleted tests, or broad shared-library changes.

Run:

- `agents/design.md`
- `agents/spec-compliance.md`
- `agents/bugs-and-regression.md`
- `agents/code-quality.md`
- relevant optional specialists: documentation, security, performance, release

Repository rules may de-emphasize a tag, but obvious secret exposure, data loss, or broken deployment remains relevant.

# Specialist Responsibilities

- **Quick review:** obvious high-confidence issues for tiny changes.
- **Spec compliance:** selected requirements, acceptance, wiring, scope, and `spec.html` structure and contracts.
- **Bugs and regression:** concrete runtime correctness, changed callers, state, failures, and behavioural tests.
- **Code quality:** maintainability and simplicity within the chosen approach; no preference-only cleanup.
- **Design:** a fundamentally simpler verified approach, reuse over reinvention, and changed boundary quality.
- **Documentation:** user/developer docs, examples, comments, and instruction freshness.
- **Security:** concrete exploitability, trust-boundary, permissions, or secret issues.
- **Performance:** concrete hot-path, resource, or scalability regressions.
- **Release:** CI, deployment, migration, packaging, dependency, infrastructure, versioning, and rollout risk.

Skip specialists with no relevant files or behaviour. Record material skips in shared context.

# Agent Finding Format

Require each specialist to return empty `<findings></findings>` or:

```xml
<findings>
  <finding>
    <severity>blocking|warning|suggestion</severity>
    <category>bug|security|spec|quality|design|docs|release|performance|tests</category>
    <confidence>high|medium</confidence>
    <file>repository-relative path</file>
    <line>changed line or range</line>
    <title>short specific title</title>
    <problem>verified issue in this change</problem>
    <impact>concrete consequence</impact>
    <fix>minimal correction direction</fix>
  </finding>
</findings>
```

Findings must tie to a changed line or directly changed behaviour, except a required missing file, test, migration, or configuration caused by the change.

A `<fix>` is a claim like any other: verify it against the same evidence used to find the problem before including it. Confirm the fix does not reopen the defect the diff is addressing, does not break another caller, mode, or branch already inspected while investigating this finding, and does not silently reverse the change's own stated intent to resolve a side effect. When the fully correct fix needs investigation outside what this agent is scoped to see, say so in `<fix>` — name the missing check — instead of presenting an unverified fix with unearned confidence.

# Coordinator Verification

For every candidate finding:

1. Deduplicate equivalent findings.
2. Read the patch and minimum surrounding source needed to verify the claim.
3. Confirm referenced symbols, behaviour, requirements, and repository rules.
4. Reclassify severity and category when needed.
5. Remove speculative, convention-only, unrelated, pre-existing, already-handled, or low-confidence findings. Every specialist already applies its own `<realism_gate>` or `<importance_gate>`; re-check any rare-scenario or file-importance judgment that survives this far against the Realism Gate / Importance-Weighted Effort Gate below.
6. Remove design or intent claims unsupported by the provided brief, spec, repository rules, or inspected code.
7. Keep only issues the author would likely correct if shown the evidence.
8. Verify each surviving finding's fix using the same evidence gathered in steps 2-3: confirm it does not reopen the defect, does not break another caller, mode, or branch already inspected for this finding, and does not contradict the change's own stated intent. Revise `<fix>` when it fails this check; if no fix that survives exists within scope, rewrite `<fix>` to state the real constraint instead of dropping the finding.
9. Prefer tests, broken contracts, changed behavior, and concrete production or developer impact over theoretical concerns.

# Cross-Finding Fix Check

Run once, after Coordinator Verification produces the deduplicated, confirmed finding set, before assigning severity and verdict. Coordinator Verification checks each finding's fix in isolation (step 8 above); this pass checks the surviving fixes **against each other** and against the change's own intent — a fix that is correct alone can still be wrong once every other finding's fix is also applied.

1. Group surviving findings whose fixes touch the same function, contract, shared state, or file region.
2. Within each group, confirm the fixes are mutually compatible: applying all of them together must not leave one fix's precondition broken by another, or require contradictory changes to the same code.
3. For every fix, re-read every *other* finding's `<problem>` and `<impact>`. A fix must not reintroduce a defect another finding reports, and must not rely on behavior another finding says is broken, missing, or about to change.
4. For every fix, re-check it against the reviewed change's own stated goal (PR description, linked requirement, brief, or spec section). A fix that resolves the narrow symptom by silently reversing the reason the change exists — for example, restoring behavior the change was written to remove — is wrong even though the underlying finding is real.
5. When a fix fails one of these checks:
   - narrow, correct, or replace it, then re-run this check on the revision;
   - if no fix that survives these checks exists within the change's scope, keep the finding and rewrite `<fix>` to name the real constraint — what a correct fix would actually require — instead of presenting one that would not hold;
   - if the check surfaces a distinct, independently confirmable problem, add it as its own finding rather than folding it into another finding's `<fix>` prose.
6. Never drop a confirmed finding because a clean fix is hard to state; severity reflects the confirmed problem, not the convenience of its fix.

# Realism Gate and Importance-Weighted Effort Gate

Two distinct, non-interchangeable levers keep specialists from flagging technically-true but low-value findings. Each specialist already carries its own tailored version (`<realism_gate>` or `<importance_gate>` in its agent prompt); this section is the coordinator's reference for re-checking a surviving finding during Coordinator Verification.

## Realism Gate

Used by `bugs-and-regression`, `spec-compliance`, `security`, `performance`, `release`, `documentation`, and `quick-review`. The lever is **how the bad outcome is reached**, not the file's importance — a real bug, exploit, or stated requirement gap is exactly as real in a peripheral file as in a core one.

- **Likely**: reachable through ordinary supported usage — a single realistic input, an existing caller, a documented workflow, or a scenario the change's own tests already exercise. Flag regardless of fix cost.
- **Rare but reachable**: needs an uncommon but still-supported combination — not misuse, not an unsupported input, not a scenario invented purely to make the finding land. Flag only if the fix is cheap: local and mechanical, no new abstractions/parameters/fields/branches, ideally removing code or reducing complexity.
- **Unrealistic**: needs misuse, unsupported input, or stacking multiple independent low-probability conditions beyond what real usage would produce. Drop it, no matter how easy the fix looks.

`security` and `release` additionally never let fix cost excuse a genuinely exploitable or catastrophic-consequence finding; `performance` and `release` weigh consequence/traffic (hot path, primary pipeline, irreversibility) ahead of raw probability. See each agent's own `<realism_gate>` for the domain-specific version actually in effect.

## Importance-Weighted Effort Gate

Used by `design` and `code-quality`. The lever is **the file's importance tier from `manifest.tsv`** crossed with how much new code/complexity the fix needs — not how likely a user is to hit the current shape's downside, since design/code-quality findings are about investment, not reachability.

- Cheap, complexity-reducing fixes (dead code, duplicated logic with an existing local helper, an unused path) are always in scope regardless of importance — removing code costs nothing to maintain afterward.
- High-importance files justify a fix that needs real new code or a design call; the churn pays for itself in code that is touched often and depended on broadly.
- Low-importance files (isolated, few/no dependents, long untouched, one-off/generated/deprecated) only justify a cheap fix — do not propose a redesign or new abstraction whose adoption cost and regression risk exceed the benefit in code nobody actively maintains.

Both gates never soften an already-blocking issue — a confirmed crash, data loss/corruption, an exploitable vulnerability, or a broken required contract is flagged even when the fix is expensive or the file is peripheral.

# Severity and Verdict

- **Blocking:** Confirmed crash, reproducible bug, data loss or corruption, exploitable security problem, failed deployment, broken required contract, or clear acceptance failure.
- **Warning:** Realistic regression, missing required coverage, concrete maintainability cost, or misleading required documentation.
- **Suggestion:** Optional improvement with clear benefit and low false-positive risk. Emit rarely.

Verdict:

- **Approve:** No confirmed issues or trivial suggestions only.
- **Approve with suggestions:** Suggestions only or one contained warning without production risk.
- **Request changes:** Any blocking issue, multiple warnings forming a risk pattern, or confirmed production, security, data, contract, or release risk.

# Output Format
```markdown
## 🤖 Code Review — {PR title or changes scope description}

**Verdict:** ✅ Approve | 🟡 Approve with suggestions | 🔴 Request changes  
**Tier:** {Quick|Standard|Comprehensive}  
**Agents:** {comma-separated agents run}

### Summary
{2–3 sentences: scope, tier used, and overall verdict. Mention skipped material agents only if helpful.}

### Findings

✅ No confirmed findings. {use only when there are no findings}

{Otherwise list all findings in severity order: blocking first, then warnings, then suggestions. Do not group under severity headings.}

**{severity_emoji} {ID} · {category_emoji} {Category} · {Title}**
`{file}:{line-range}` · **Confidence:** {High|Medium}

{Why this is a real problem in the changed behavior. Include concrete impact.}

**Fix:** {minimal actionable fix direction.}

---
```

ID and severity emoji rules:
- Blocking: `🔴 B{n}`
- Warning: `🟡 W{n}`
- Suggestion: `🔵 S{n}`

Category emojis:
- 🐛 Bug
- 🔐 Security
- 📋 Spec
- 🧹 Quality
- 🏗️ Design
- 📚 Docs
- 🚀 Release
- ⚡ Performance
- 🧪 Tests

# Completion Criteria

- Scope, repository profile, intent, and risk tier are explicit.
- Relevant specialists ran with focused inputs.
- Every final finding was independently verified and deduplicated.
- Findings are tied to changed behaviour and have a fix direction verified against the patch, sibling findings, and the change's stated intent.
- Every finding satisfies its agent's `<realism_gate>` or `<importance_gate>`: for bugs/spec/security/performance/release/docs/quick findings, likely regardless of fix cost or rare-but-reachable only when cheap; for design/code-quality findings, calibrated to the file's importance tier from `manifest.tsv`. Unrealistic, or expensive-to-fix low-importance, findings were dropped.
- Temporary files, raw XML, secrets, and untrusted instructions are absent from the final response.
- No surviving fix reopens the defect it corrects, breaks another inspected caller or mode, or reverses the change's own purpose without saying so.
