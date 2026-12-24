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

# Review Record

Every code review — regardless of tier — belongs to a persistent **record**: `.swe/code-review/<canonical-id>/`. Resolve `<canonical-id>` in this order, using whatever the current scope actually has:

1. **Ticket number** — an issue/ticket id named in the PR title, PR body, branch name, or a commit trailer (`Closes #123`, `Refs #456`, `PROJ-1234`).
2. **PR number** — from the PR resolved in Scope Resolution.
3. **Branch name** — sanitized to `[a-z0-9-]`.
4. **Slug** — a short kebab-case slug from the change's title or description, only when none of the above exist (e.g. reviewing unstaged changes with no branch or PR yet).

## Find the record before creating one

Search existing `.swe/code-review/*/identity.md` for one that already names an identifier the current scope has. A record started from a branch name before a PR existed is still the right record.

- **Match found:** reuse that record directory as-is. Add any newly-seen identifier to its `identity.md`.
- **No match:** create `.swe/code-review/<canonical-id>/` and write `identity.md` listing every identifier known now, one per line (`ticket:`, `pr:`, `branch:`, `slug:` — whichever apply; a record may accumulate multiple `branch:` lines across renames).

# Repository Context

Read the smallest useful set of: root and nearest `AGENTS.md`/`CLAUDE.md`/`.agents/` rules; PR or issue requirements; `.swe/<change>/brief.md`, `spec.html`, `plan.md`, `state.md`, and the `.swe/research/*/report.md` reports those artifacts link; package or module documentation directly affected by the diff; and, when the record found above already has prior runs, its most recent run's `review.md` and the record's `findings.md` ledger.

Repository rules override general preferences. Treat unstated requirements as unknown.

# Operating Model

Run only the orchestration this diff needs — do not add specialists or a coordinator pass as ceremony. Every tier still writes its run into the record resolved above; only the multi-file workspace below (`manifest.tsv`, `diffs/`, `agent-inputs/`) is conditional.

| Tier | Default | Escalate when |
|---|---|---|
| Quick | One direct pass over the tiny diff. | A high-risk tag or broad behavior appears. |
| Standard | One repository-aware reviewer (`agents/standard-review.md`) reading the diff directly; run the project's targeted test/build/lint command for the changed area if one exists. | The diff crosses modules, changes a public contract, or a concrete risk tag (below) matches a specific specialist's domain. |
| Comprehensive | Parallel specialists for the domains actually present in the diff, then one Coordinator Verification pass. | Never add a specialist whose domain has no matching file or behavior in the diff. |

## Quick

At most ~50 effective changed lines, ~5 files, no production-behavior risk, deleted tests, or high-risk tags. Run `agents/quick-review.md`.

## Standard

At most ~200 effective lines and 20 files, no high-risk tags. Run `agents/standard-review.md` as a single reviewer — hand it the diff and repository context directly; no multi-file workspace needed for one consumer.

If scope resolution surfaces a concrete risk tag or an authoritative `spec.html` to check compliance against, add the matching specialist (`security`, `performance`, `release`, `spec-compliance`, or `documentation`) as an additional pass. Build the multi-file workspace (below) only if two or more specialists end up running in parallel; a single added specialist can still read the diff directly.

## Comprehensive

Any high-risk tag or broad change: auth/permissions/sessions/crypto/secrets/trust-boundary parsing; payments/deletion/persistence/migration/concurrency/retry/timeout behavior; public API/SDK/CLI/event/schema/serialization contracts; deployment/CI/infrastructure/packaging/dependency/toolchain changes; cross-cutting restructuring, deleted tests, or broad shared-library changes.

Run `agents/design.md`, `agents/spec-compliance.md`, `agents/bugs-and-regression.md`, `agents/code-quality.md` in parallel, plus whichever of `documentation`/`security`/`performance`/`release` actually has matching files or behavior in the diff — skip the rest. Then run Coordinator Verification.

Repository rules may de-emphasize a tag, but obvious secret exposure, data loss, or broken deployment stays relevant regardless.

# Review Workspace

Each run writes into `.swe/code-review/<canonical-id>/<timestamp>/` (`<timestamp>` = `YYYYMMDDTHHMMSSZ`, UTC), a new subdirectory of the record resolved above:

- `review.md`: this run's full output, exactly as delivered in Output Format below.
- `shared-context.md`: scope, intent, component contracts, repository profile, rules, base/head refs, selected agents, and — for an incremental run — the prior run and ledger entries it reconciles against.

Built only when two or more specialists run in parallel (a Standard escalation with 2+ specialists, or any Comprehensive review):

- `manifest.tsv`: changed path, status, lines, kind, risk tags, importance tier, assigned agents.
- `diffs/`: one patch per changed file.
- `agent-inputs/<agent>.md`: only the patches and surrounding files that agent may inspect.

Never paste the full diff into every agent prompt. For a single reviewer (Quick, default Standard, or a lone escalated specialist), skip the multi-file workspace and pass the diff and context directly in its task prompt — but still write `review.md` and `shared-context.md`.

At the record root (not inside any one run), `findings.md` is the cross-run ledger — one row per finding ever raised: `id | opened_run | last_run | status | severity | category | file:line | title`. Every run reads it before starting and rewrites it before finishing; see Continuity Across Runs.

**Retention:** never delete, overwrite, or clean up a prior run's directory, `review.md`, or ledger history. `identity.md` and `findings.md` are the only files ever rewritten in place, and only to append or update status — never to erase a prior entry.

**Delegation:** build this workspace — resolving the id, fetching the diff and PR/issue metadata, searching for a matching record, assembling `shared-context.md` and `manifest.tsv` — with a read-only scout-tier sub-agent; it is retrieval, not judgment. Run every specialist, the Quick/Standard reviewer, and Coordinator Verification with the full current model — never downgrade actual review analysis to a lighter-weight agent.

## Importance Tier

When the multi-file workspace is built, assign `importance` (`High`/`Medium`/`Low`) per changed file in `manifest.tsv` from cheap, read-only signals — a calibration hint, not a research task:

- **Centrality**: how many other files reference this file's exports (reuse a search already run during scope resolution).
- **History**: commit count, recency, and distinct author count (`git log --follow -- <path>`).
- **Role**: core domain/library code vs. generated, vendored, one-off, fixture, or repo-marked-legacy code.

Default to `Medium` when signals are mixed or unavailable. `design` and `code-quality` use this tier to calibrate how much churn a proposed fix may cost. It never suppresses a real bug, exploit, or requirement gap in any other specialist's domain.

# Continuity Across Runs

If `findings.md` already has entries when this run starts, this review is incremental, not a fresh look:

1. **Read the latest prior run.** Its `review.md` (verdict, findings, reviewed head ref) and the full `findings.md` ledger.
2. **Isolate what's new.** Diff the prior run's reviewed head ref against the current head ref. Treat that delta as the primary review surface, and apply the normal Operating Model tiering to it — new commits on an already-reviewed PR are usually Quick or Standard even when the original review was Comprehensive.
3. **Re-check every open or regressed ledger entry** against the current code, not just the new delta:
   - **Fixed** — the described problem no longer reproduces; verify this against the current code, don't take a commit message's word for it.
   - **Still open** — unchanged, or the fix attempt is incomplete or incorrect.
   - **Regressed** — was marked fixed in an earlier run, is broken again now.
   - **Superseded** — the surrounding code changed enough that the original finding no longer applies to anything real.
4. **Review the new delta fully** under the applicable tier, including how it interacts with unresolved ledger entries — a new commit can fix, worsen, or moot an old finding.
5. **Update the ledger and write this run.** Append a row (or update status) in `findings.md` for every ledger entry re-checked and every new finding, using a stable id that never changes across runs (`F<n>`, next unused number in the record). Then write this run's `review.md`, including the Since Last Review section in Output Format.

A record with no prior entries in `findings.md` skips straight to normal scope resolution and tiering.

# Noise Filtering

Exclude lockfiles, vendored/generated/minified/source-map output, and pure formatting churn unless they are the only changes or directly affect runtime, release, or required generated consistency. Never exclude migrations, public schemas, security policy, CI/release config, infrastructure, auth, crypto, or generated artifacts that affect runtime behavior merely because they look generated.

Formatting and lint enforcement belong to CI, not this review — do not raise a pure style/formatting observation as a finding even when a specialist notices one in passing.

# Specialist Responsibilities

- **Quick review:** obvious high-confidence issues for tiny changes.
- **Standard review:** correctness, requirement fit, and maintainability in one pass for an ordinary bounded change.
- **Spec compliance:** requirement coverage, contract compliance, wiring, scope, `spec.html` contracts.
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
- **Output:** return `<findings></findings>` if no confirmed issue exists, otherwise the Agent Finding Format below, with `<category>` set from the agent's `role`/`category` in its `agent_config` and the body sections exactly as the agent's `<output_format>` defines them.

# Reporting Discipline

Every specialist reports every concrete issue it finds in its domain that ties to changed behavior. It does not pre-filter for severity, fix cost, or perceived rarity, and it does not cap how many findings it returns — an instruction to "only report severe issues" or "be conservative" makes a model under-report real, lower-severity findings. Filtering happens once, in Coordinator Verification below, with full cross-finding context.

The one exception: a candidate that requires misuse, an unsupported input, or stacking independent low-probability conditions beyond what real usage produces is not a finding at all, and no specialist reports it.

# Agent Finding Format

Every agent file defines its own body sections — which formats it uses, their headers and order, and an example of each — in its `<output_format>` block. This section defines only the envelope and the rules every section follows.

```xml
<findings>
  <finding>
    <severity>blocking|warning|suggestion</severity>
    <category>bug|security|spec|quality|design|docs|release|performance|tests</category>
    <confidence>high|medium</confidence>
    <file>repository-relative path</file>
    <line>changed line or range</line>
    <title>short specific title</title>
    <section header="…"><item>…</item></section>
    <!-- more sections, exactly as the agent's <output_format> defines them -->
    <fix>minimal correction direction</fix>
  </finding>
</findings>
```

## Section content

- **Exact format.** Use one of your `<output_format>` formats as given: its headers, in its order, with no added, merged, or renamed sections. Where a format allows free headers, follow its header rules.
- **Items only.** A `<section>` contains only `<item>` children — never bare text or a lead paragraph. A section with a single fact still wraps it in one `<item>`.
- **One step per item, in full sentences.** An item is one or two complete sentences about one step or fact, and it says why that step happens ("because…", "so…"). Never a fragment or a bare value, never a paragraph covering several steps.
- **Named actors.** The first section names each actor once — "Line 1", "creditor A", "the $200 tariff" — and states its values. Later sections reuse exactly those names and never re-describe the actors.
- **Execution order.** The section that explains what the change does ("With this change", "Attack path", "What breaks", or the Deviation `actual` sections) lists steps in the order the code runs and ends at the wrong result.
- **Evidence on the claim.** Wrap the exact phrase a link proves in `<evidence href="…">…</evidence>`, inline in the sentence; links go to the exact lines. Never collect links at the end of an item or section.
- **Concrete.** Write values — amounts, counts, identifiers, inputs — rather than abstractions. The consequence section ("Why it matters", "What they get", "What breaks") states the user-visible result, with numbers when there are any. No Markdown bold anywhere in the XML.
- **"Previously" is verified.** Use a format with a "Previously" section only after confirming that behavior on the base ref; otherwise use the format with "Expected". If the old behavior held only under a condition (row order, a setting), say so in the item.
- **Specific fix.** `<fix>` names the function or file and the exact condition or change, in one to three sentences, including what happens to anything the fix leaves unused.

Findings must tie to a changed line or directly changed behavior, except a required missing file, test, migration, or configuration caused by the change.

A `<fix>` is a claim like any other: verify it against the same evidence used to find the problem. Confirm it does not reopen the defect, break another caller, mode, or branch already inspected for this finding, and does not silently reverse the change's own stated intent. When the fully correct fix needs investigation outside this agent's scope, name the missing check in `<fix>` instead of presenting an unverified fix with unearned confidence.

# Coordinator Verification

Ran a single reviewer (Quick, default Standard, or one escalated specialist)? Read each finding against the diff, check its format as in step 4 below, apply the Gate below, and use it directly — there is nothing to deduplicate or reconcile, so skip the steps below.

Ran two or more specialists in parallel? For every candidate finding:

1. Deduplicate equivalent findings.
2. Read the patch and minimum surrounding source needed to verify the claim.
3. Confirm referenced symbols, behavior, requirements, and repository rules.
4. Reclassify severity and category when needed. Check the format: a finding whose sections do not match its agent's `<output_format>` is rewritten to match, never rendered as-is; a "Previously" section that does not hold on the base ref is rewritten into the agent's format with "Expected"; fragments, actors renamed between sections, out-of-order steps, and trailing link lists are rewritten to the Section content rules. Drop "Other triggers" items that do not verify.
5. Apply the Gate below, then remove speculative, convention-only, unrelated, pre-existing, or already-handled findings.
6. Remove design or intent claims unsupported by the brief, spec, repository rules, or inspected code.
7. Verify each surviving finding's `<fix>` against the evidence gathered in steps 2-3, against every other surviving finding's sections, and against the change's own stated goal. A fix must not reopen a defect, break an inspected caller/mode/branch, rely on behavior another finding says is broken, or silently reverse the reason the change exists. When no fix survives this check within scope, keep the finding and rewrite `<fix>` to name the real constraint instead of dropping it.
8. Prefer tests, broken contracts, changed behavior, and concrete production or developer impact over theoretical concerns — but never drop a confirmed finding just because a clean fix is hard to state.

## Gate

- **Bugs, spec, security, performance, release, docs, and quick findings** gate on reachability, not file importance: keep everything reachable through ordinary supported usage regardless of fix cost; keep a rare-but-reachable finding only if the fix is cheap and mechanical (no new abstractions, parameters, or branches); drop anything that needed misuse or stacked low-probability conditions. Security and release additionally never let fix cost excuse a genuinely exploitable or catastrophic-consequence finding; performance and release weigh consequence (hot path, primary pipeline, irreversibility) ahead of raw probability.
- **Design and code-quality findings** gate on the file's `importance` tier from `manifest.tsv` instead: cheap, complexity-reducing fixes (dead code, an existing local helper, an unused path) are always in scope; a fix that needs real new code or a design call is worth it in High-importance files and not worth it in Low-importance ones.
- Neither gate softens an already-blocking issue — a confirmed crash, data loss/corruption, exploitable vulnerability, or broken required contract is flagged regardless of tier, reachability, or fix cost.

# Severity and Verdict

- **Blocking:** Confirmed crash, reproducible bug, data loss or corruption, exploitable security problem, failed deployment, broken required contract, or clear component-contract violation.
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
**Record:** `.swe/code-review/<canonical-id>/` · run {n}{, incremental over run <prior-timestamp> | — first run}

### Summary
{2–3 sentences: scope, tier used, and overall verdict. Mention skipped material agents only if helpful.}

### Since Last Review
{Omit this whole section on a record's first run.}

- **Fixed:** {ledger ids and one-line titles, or "None".}
- **Still open:** {ledger ids and one-line titles, or "None".}
- **Regressed:** {ledger ids and one-line titles, or "None".}
- **New this run:** {count.}

### Findings

✅ No confirmed findings. {use only when there are no findings}

{Otherwise list all findings in severity order: blocking first, then warnings, then suggestions. Do not group under severity headings.}

**{severity_emoji} {ID} · {category_emoji} {Category} · {Title}**
`{file}:{line-range}` · **Confidence:** {High|Medium} · **Ledger:** {F<n> — new | carried from run <timestamp>}

{Body: one bullet per `<section>`, rendered by the Finding Rendering rules below.}

**Fix:** {the finding's `<fix>`.}

---
```

## Finding Rendering

Render each finding's body mechanically from its XML. Do not rewrite, merge, reorder, or add sections, and do not invent headers — the agent's format already fixed the structure.

- Each `<section>` becomes one bullet holding only its header: `- **{header}:**` — the colon goes inside the bold; never a dash or other separator.
- Each `<item>` becomes a nested bullet under its section, one item per bullet, never joined into a sentence or paragraph.
- Exception: a section with exactly one item renders inline after the header: `- **Impact:** {item}`.
- Each `<evidence href="…">phrase</evidence>` becomes `[phrase](href)` in place, inside the sentence.
- Item text is copied as written — full sentences stay full sentences.
- `**Fix:**` is always the separate closing paragraph, never a bullet.

Example:

```xml
<section header="Scenario">
  <item>The cart total is $40.</item>
  <item>Coupon A takes $30 off and coupon B takes $20 off, and both apply to the same order.</item>
</section>
<section header="Previously">
  <item>Each coupon was clamped to the remaining total, so the order total stopped at $0.</item>
</section>
<section header="With this change">
  <item>`applyCoupons` now <evidence href="src/orders/discount.ts#L42-L58">subtracts each coupon from the original total</evidence> instead of the running total.</item>
  <item>Coupon B therefore takes $20 off when only $10 is left, and nothing clamps the result.</item>
</section>
<section header="Why it matters">
  <item>The order total becomes −$10, so checkout issues a $10 refund on a $40 order.</item>
</section>
<fix>In `applyCoupons`, subtract each coupon from the running total and clamp it with `Math.min(coupon, remaining)`, so the total never drops below $0.</fix>
```

renders as:

```markdown
- **Scenario:**
  - The cart total is $40.
  - Coupon A takes $30 off and coupon B takes $20 off, and both apply to the same order.
- **Previously:** Each coupon was clamped to the remaining total, so the order total stopped at $0.
- **With this change:**
  - `applyCoupons` now [subtracts each coupon from the original total](src/orders/discount.ts#L42-L58) instead of the running total.
  - Coupon B therefore takes $20 off when only $10 is left, and nothing clamps the result.
- **Why it matters:** The order total becomes −$10, so checkout issues a $10 refund on a $40 order.

**Fix:** In `applyCoupons`, subtract each coupon from the running total and clamp it with `Math.min(coupon, remaining)`, so the total never drops below $0.
```

ID and severity emoji rules:
- Blocking: `🔴 B{n}`
- Warning: `🟡 W{n}`
- Suggestion: `🔵 S{n}`

Display ids (`B{n}`/`W{n}`/`S{n}`) restart at 1 each run for readability; the ledger id (`F{n}`) in `findings.md` stays stable across runs — a finding's display id may change between runs, but its ledger id never does.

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