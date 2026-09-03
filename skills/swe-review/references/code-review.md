# Code Review

# Objective

Scale review depth and orchestration to change risk: check the implementation against available intent and SWE artifacts, run only the analysis the diff actually warrants, and return one concise actionable verdict.

# Scope Resolution

Resolve the diff in this order:

1. User-provided PR number or URL: use PR diff, title, body, comments, and linked requirements.
2. Current branch with an open PR: review the PR diff and warn if local changes are outside scope.
3. Branch commits ahead of main or master: review `<base>...HEAD` and warn about local changes.
4. Staged changes.
5. Unstaged changes.

Print one scope line and at most one material out-of-scope warning.

# Repository Context

Read the smallest useful set of: root and nearest `AGENTS.md`/`CLAUDE.md`/`.agents/` rules; PR or issue requirements; `.swe/<change>/brief.md`, `spec.html`, `plan.md`, `state.md`, and the `.swe/research/*/report.md` reports those artifacts link; package or module documentation directly affected by the diff.

Repository rules override general preferences. Treat unstated requirements as unknown.

# Operating Model

Run only the orchestration this diff needs — do not add specialists, a coordinator pass, or workspace files as ceremony.

| Tier | Default | Escalate when |
|---|---|---|
| Quick | One direct pass over the tiny diff. | A high-risk tag or broad behavior appears. |
| Standard | One repository-aware reviewer (`agents/standard-review.md`) reading the diff directly; run the project's targeted test/build/lint command for the changed area if one exists. | The diff crosses modules, changes a public contract, or a concrete risk tag (below) matches a specific specialist's domain. |
| Comprehensive | Parallel specialists for the domains actually present in the diff, then one Coordinator Verification pass. | Never add a specialist whose domain has no matching file or behavior in the diff. |

## Quick

At most ~50 effective changed lines, ~5 files, no production-behavior risk, deleted tests, or high-risk tags. Run `agents/quick-review.md`.

## Standard

At most ~200 effective lines and 20 files, no high-risk tags. Run `agents/standard-review.md` as a single reviewer — hand it the diff and repository context directly; no workspace needed for one consumer.

If scope resolution surfaces a concrete risk tag or an authoritative `spec.html` to check compliance against, add the matching specialist (`security`, `performance`, `release`, `spec-compliance`, or `documentation`) as an additional pass. Build the Review Workspace only if two or more specialists end up running in parallel; a single added specialist can still read the diff directly.

## Comprehensive

Any high-risk tag or broad change: auth/permissions/sessions/crypto/secrets/trust-boundary parsing; payments/deletion/persistence/migration/concurrency/retry/timeout behavior; public API/SDK/CLI/event/schema/serialization contracts; deployment/CI/infrastructure/packaging/dependency/toolchain changes; cross-cutting restructuring, deleted tests, or broad shared-library changes.

Run `agents/design.md`, `agents/spec-compliance.md`, `agents/bugs-and-regression.md`, `agents/code-quality.md` in parallel, plus whichever of `documentation`/`security`/`performance`/`release` actually has matching files or behavior in the diff — skip the rest. Then run Coordinator Verification.

Repository rules may de-emphasize a tag, but obvious secret exposure, data loss, or broken deployment stays relevant regardless.

# Review Workspace

Build `.tmp/code-review/<context>/<timestamp>/` only when two or more specialists run in parallel (a Standard escalation with 2+ specialists, or any Comprehensive review):

- `shared-context.md`: scope, intent, acceptance criteria, repository profile, rules, base/head refs, selected agents.
- `manifest.tsv`: changed path, status, lines, kind, risk tags, importance tier, assigned agents.
- `diffs/`: one patch per changed file.
- `agent-inputs/<agent>.md`: only the patches and surrounding files that agent may inspect.

Never paste the full diff into every agent prompt. Remove the workspace before completion unless repository rules require retention. For a single reviewer (Quick, default Standard, or a lone escalated specialist), skip all of this and pass the diff and context directly in its task prompt.

## Importance Tier

When the workspace is built, assign `importance` (`High`/`Medium`/`Low`) per changed file in `manifest.tsv` from cheap, read-only signals — a calibration hint, not a research task:

- **Centrality**: how many other files reference this file's exports (reuse a search already run during scope resolution).
- **History**: commit count, recency, and distinct author count (`git log --follow -- <path>`).
- **Role**: core domain/library code vs. generated, vendored, one-off, fixture, or repo-marked-legacy code.

Default to `Medium` when signals are mixed or unavailable. `design` and `code-quality` use this tier to calibrate how much churn a proposed fix may cost. It never suppresses a real bug, exploit, or requirement gap in any other specialist's domain.

# Noise Filtering

Exclude lockfiles, vendored/generated/minified/source-map output, and pure formatting churn unless they are the only changes or directly affect runtime, release, or required generated consistency. Never exclude migrations, public schemas, security policy, CI/release config, infrastructure, auth, crypto, or generated artifacts that affect runtime behavior merely because they look generated.

Formatting and lint enforcement belong to CI, not this review — do not raise a pure style/formatting observation as a finding even when a specialist notices one in passing.

# Specialist Responsibilities

- **Quick review:** obvious high-confidence issues for tiny changes.
- **Standard review:** correctness, requirement fit, and maintainability in one pass for an ordinary bounded change.
- **Spec compliance:** requirement coverage, acceptance, wiring, scope, `spec.html` contracts.
- **Bugs and regression:** runtime correctness, changed callers, state, failures, behavioral tests.
- **Code quality:** maintainability and simplicity within the chosen approach.
- **Design:** a fundamentally simpler verified approach, reuse over reinvention, changed boundary/contract quality.
- **Documentation:** user/developer docs, examples, comments, instruction freshness.
- **Security:** concrete exploitability, trust-boundary, permissions, or secret issues.
- **Performance:** concrete hot-path, resource, or scalability regressions.
- **Release:** CI, deployment, migration, packaging, dependency, infrastructure, versioning, rollout risk.

# Shared Specialist Protocol

Every file in `agents/` holds only its role, domain checks, exclusions, and severity/reporting nuance — none of them restate the following. When spawning a specialist, combine this protocol with the target agent file's content as its task instructions:

- **Input:** when a Review Workspace exists, read `shared-context.md`, `manifest.tsv`, and only the assigned `agent-inputs/<agent>.md`; otherwise the diff and repository context are given directly in the task prompt. Either way, read only the minimal surrounding source needed to verify a claim.
- **Repository rules:** `repo_profile` and repository rules override generic preferences; skip a concern the repo explicitly de-scopes unless the diff is obviously broken in a way the repo still cares about.
- **Reporting:** follow Reporting Discipline below.
- **Output:** return `<findings></findings>` if no confirmed issue exists, otherwise the Agent Finding Format below, with `<category>` set from the agent's `role`/`category` in its `agent_config`.

# Reporting Discipline

Every specialist reports every concrete issue it finds in its domain that ties to changed behavior. It does not pre-filter for severity, fix cost, or perceived rarity, and it does not cap how many findings it returns — an instruction to "only report severe issues" or "be conservative" makes a model under-report real, lower-severity findings. Filtering happens once, in Coordinator Verification below, with full cross-finding context.

The one exception: a candidate that requires misuse, an unsupported input, or stacking independent low-probability conditions beyond what real usage produces is not a finding at all, and no specialist reports it.

# Agent Finding Format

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

Findings must tie to a changed line or directly changed behavior, except a required missing file, test, migration, or configuration caused by the change.

A `<fix>` is a claim like any other: verify it against the same evidence used to find the problem. Confirm it does not reopen the defect, break another caller, mode, or branch already inspected for this finding, and does not silently reverse the change's own stated intent. When the fully correct fix needs investigation outside this agent's scope, name the missing check in `<fix>` instead of presenting an unverified fix with unearned confidence.

# Coordinator Verification

Ran a single reviewer (Quick, default Standard, or one escalated specialist)? Read each finding against the diff, apply the Gate below, and use it directly — there is nothing to deduplicate or reconcile, so skip the steps below.

Ran two or more specialists in parallel? For every candidate finding:

1. Deduplicate equivalent findings.
2. Read the patch and minimum surrounding source needed to verify the claim.
3. Confirm referenced symbols, behavior, requirements, and repository rules.
4. Reclassify severity and category when needed.
5. Apply the Gate below, then remove speculative, convention-only, unrelated, pre-existing, or already-handled findings.
6. Remove design or intent claims unsupported by the brief, spec, repository rules, or inspected code.
7. Verify each surviving finding's `<fix>` against the evidence gathered in steps 2-3, against every other surviving finding's `<problem>`/`<impact>`, and against the change's own stated goal. A fix must not reopen a defect, break an inspected caller/mode/branch, rely on behavior another finding says is broken, or silently reverse the reason the change exists. When no fix survives this check within scope, keep the finding and rewrite `<fix>` to name the real constraint instead of dropping it.
8. Prefer tests, broken contracts, changed behavior, and concrete production or developer impact over theoretical concerns — but never drop a confirmed finding just because a clean fix is hard to state.

## Gate

- **Bugs, spec, security, performance, release, docs, and quick findings** gate on reachability, not file importance: keep everything reachable through ordinary supported usage regardless of fix cost; keep a rare-but-reachable finding only if the fix is cheap and mechanical (no new abstractions, parameters, or branches); drop anything that needed misuse or stacked low-probability conditions. Security and release additionally never let fix cost excuse a genuinely exploitable or catastrophic-consequence finding; performance and release weigh consequence (hot path, primary pipeline, irreversibility) ahead of raw probability.
- **Design and code-quality findings** gate on the file's `importance` tier from `manifest.tsv` instead: cheap, complexity-reducing fixes (dead code, an existing local helper, an unused path) are always in scope; a fix that needs real new code or a design call is worth it in High-importance files and not worth it in Low-importance ones.
- Neither gate softens an already-blocking issue — a confirmed crash, data loss/corruption, exploitable vulnerability, or broken required contract is flagged regardless of tier, reachability, or fix cost.

# Severity and Verdict

- **Blocking:** Confirmed crash, reproducible bug, data loss or corruption, exploitable security problem, failed deployment, broken required contract, or clear acceptance failure.
- **Warning:** Realistic regression, missing required coverage, concrete maintainability cost, or misleading required documentation.
- **Suggestion:** Optional improvement with clear benefit and low false-positive risk.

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