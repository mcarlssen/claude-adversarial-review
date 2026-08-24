---
name: adversarial-review
description: >-
  Adversarial, multi-agent review of the current uncommitted diff before it is
  committed. Spawns parallel reviewers (correctness, security/OWASP, language
  and project-convention compliance, blast-radius/production-impact,
  over-engineering/complexity), then runs an adversarial refutation pass that
  tries to disprove each finding to filter false positives, and surfaces only
  the risk-scored survivors. Invoke with /adversarial-review, or when the user
  asks to "review before commit", "adversarial review", "attack this diff", or
  "what could go wrong with these changes".
---

# Adversarial review

Review the **current uncommitted changes** the way a hostile reviewer would:
fan out specialized reviewers, then adversarially refute every finding so only
real, high-risk issues survive. This is a read-and-report skill — it does not
edit code, stage, or commit. It runs on demand (manual invocation).

## 1. Establish the diff under review

Determine exactly what to review, in this order:

1. If there are staged **and** unstaged changes, review the union
   (`git diff HEAD`). Note which parts are staged vs not.
2. If there are only unstaged changes, review `git diff`.
3. If the working tree is clean, review this branch against its base:
   `git diff $(git merge-base HEAD "$BASE")...HEAD`.

Resolve `$BASE` rather than assuming a branch name: prefer the upstream
(`git rev-parse --abbrev-ref @{u}`), else the remote head
(`git symbolic-ref refs/remotes/origin/HEAD`), else whichever of
`origin/main` / `origin/master` / `main` / `master` exists. Say which base you
used.

Run `git status --short` first and state, in one line, what scope you settled
on and roughly how many files/hunks it covers. If the diff is empty, say so and
stop — there is nothing to review.

Read the full diff plus enough surrounding context in each touched file that
the reviewers can judge reachability (callers, guards, routes, auth checks).

**Project rules.** Locate the project's own conventions so the convention
reviewer has something concrete to check against: the nearest `CLAUDE.md`
(repo root and any closer to the touched files), plus whatever the repo uses —
`CONTRIBUTING.md`, `AGENTS.md`, a `docs/` style guide, linter/formatter configs
(`.eslintrc`, `.rubocop.yml`, `ruff.toml`, `.editorconfig`). Read what exists;
skip what doesn't. If the project states no rules, say so and let that lens
fall back to in-repo precedent alone.

**Reviewing a landed or merged PR (base has moved).** When the target is not the
live working tree but a specific PR/branch whose base has since advanced — or any
already-merged PR — pin its **true merge-base** and review `base...head`, not the
current tree. The working tree is not a safe stand-in: later commits may already
contain a fix for the very bug this PR introduced, and reviewing against them
hides it. Treat any place where the on-disk code *adds back* a field, parameter,
or symbol that the PR under review omitted or deleted as a **red flag** — a
likely later hot-fix — and investigate it as a finding rather than accepting the
current version as correct. Grep for callers and consumers at the PR's own
base/head SHAs, never at a HEAD that may have moved on.

## 2. Fan out: parallel adversarial reviewers

Spawn the following reviewers **in parallel** as subagents (Agent tool,
`general-purpose` or `Explore` type). Give each one the diff scope, the list of
touched files, and its lens. Each returns a list of candidate findings; each
finding must include: `file:line`, a one-sentence claim, a concrete
failure scenario (inputs/state → wrong/harmful result), a severity (1–5), and
its own confidence (0.0–1.0).

- **Semantic correctness reviewer** — logic errors, off-by-one, null/undefined and empty
  handling, error/exception paths, incorrect state transitions, race
  conditions, broken invariants, N+1 or wrong DB queries, mishandled
  promises/futures, regressions in edited behavior. Also check these failure
  modes that look symmetric but aren't:
  - **Shared-projection failure radius.** When a change adds a field/column to a
    *shared* read projection (SQL `SELECT` lists, GraphQL selection sets,
    batched API field lists), determine the blast radius: does one
    invalid/absent field fail only that field, or the entire query/batch for
    every record? Flag all-or-nothing projections whose new member is
    unverified (e.g. an inferred external API field name).
  - **Identifier round-tripping.** When a result set is keyed by a value
    *returned* from an external system but looked up by *caller-supplied* input
    (ids, emails, slugs), verify the two forms are guaranteed identical.
    External systems routinely hand back a different-but-equivalent rendering of
    the same identifier — different case, a canonicalized or normalized form, a
    long/short variant of the same key, a trailing-slash or zero-padding
    difference. Flag lookups that assume the echo equals the input.
  - **Flag-removal / un-gating.** When a diff deletes a feature-flag check
    rather than adding one, do not treat it as dead-code removal. Determine what
    the flag gated: if it gated *behavior or display* (not merely dormant code
    with no data behind it), removing it makes the gated path run for every
    actor the flag was OFF for. Trace whether the underlying work (jobs,
    external API calls, data writes) already ran unconditionally — if so, the
    flag only hid results, and un-gating surfaces existing production data plus
    new side effects. Flag the change as a **live behavior change contingent on
    unobservable rollout state**, name the exact flags and the rollout
    condition required for it to be behavior-preserving, and score it at full
    weight (not latent) unless the PR proves 100% rollout.
  - **Raw-query string-literal rendering.** For any raw SQL / shell / regex built
    from a host-language string literal — especially interpolating heredocs
    (e.g. `<<~SQL` vs the non-interpolating `<<~'SQL'`), double-quoted strings,
    and f-strings — render the literal *as the host language will* and inspect the
    exact bytes the target receives; do not read the source. Escape sequences
    (`\S`, `\d`, `\.`), quote-doubling, and `#{}`/`${}` interpolation are silently
    transformed at parse time, so a predicate that looks right in source can reach
    the engine as something else (an interpolating heredoc can turn `!~ '\S'`
    into `!~ 'S'`, flipping a blank-only filter into a match-almost-everything
    one). Verify empirically in a REPL or one-liner rather than by eye — a
    one-character mangle in a migration or query is a data-integrity bug, not a
    style nit.
  - **Parity with the path being mirrored or replaced.** When the diff adds a
    *new* implementation of an existing flow (a legacy/API shim beside the normal
    create, an embedded component replacing a hosted redirect, a second code path
    for a subset of tenants), enumerate every argument, option, and attribute the
    established path passes and diff it against the new one. A **dropped** field is
    the defect, and it fails in two silent ways: (a) an omitted ownership/actor
    field (`user_id`, `created_by`, `correlation_id`, tenant scoping) that a
    *downstream* endpoint authorizes against — the record is created fine, then
    later requests 403 or vanish from a scoped query; and (b) a dropped
    capability/compliance option (verification steps, consent flags, notification
    toggles, audit metadata) so the new path quietly does *less* than the old one.
    Neither throws at creation time, so tests and monitoring miss them — weight
    silent parity gaps HIGH, and for each field the old path sets that the new one
    omits, answer "what authorizes on this, or what does its absence turn off,
    downstream?"
  - **Hard-coded label/enum/option parity.** When a diff hard-codes a
    label, enum, option, or other constant that claims parity with a method's
    output (a filter option meant to match a displayed name, a status string
    meant to equal an enum, a copy constant mirroring an i18n key), resolve the
    method's *real* return value — including its dynamic, i18n, and per-tenant
    branches — rather than trusting a matching-looking literal. A literal that
    merely resembles the method's name is not proof of parity: if the method
    computes its value (a tenant-custom label, a humanized enum, a branch that
    returns a different string), the hard-coded copy silently disagrees with
    what users actually see. Verify against the method body, not its identifier.
- **Security reviewer** — OWASP top-10 lens: injection (SQL/command/HTML),
  broken authz/authn (missing policy/permission checks, IDOR), secrets or
  tokens in code/logs, unsafe deserialization, SSRF, mass-assignment,
  XSS/unescaped HTML injection sinks, CSRF, insecure direct object access, PII
  exposure. Calibrate severity to what the project handles: where the code
  touches financial, health, credential, or other personal data, treat authz
  gaps and PII leakage as high severity by default.
  For any **injection-class** finding, judge the escaping/quoting against the
  *target grammar's* full metacharacter/escape set (e.g. a SQL string
  literal must escape both `\` and `'`), enumerating each metacharacter and
  confirming it is handled. Matching an existing implementation is strong
  evidence for *design and convention* choices, but it is **not** proof of
  escaping completeness: a copied escape routine inherits the original's gaps.
  When the code mirrors a precedent that shares the flaw, report it as
  *shared exposure* (name the precedent) rather than treating "we already do it
  this way" as a pass — fix the primitive here and note the sibling.
- **Language convention reviewer** — best-practices and language-idiom issues in
  whichever languages the diff touches. Typical shapes: escape-hatch types and
  unsound casts (`any`, `as`, `unwrap`, `interface{}`) that discard checking a
  compiler would otherwise do; missing null/optional handling; unhandled union,
  enum, or error cases; non-idiomatic ORM/query use; missing input allow-listing
  or strong params; ignored return values and swallowed errors. Only report
  convention issues that affect correctness, safety, or clearly violate a stated
  project rule — skip pure style nits the linters already catch.
- **Project convention and precedent reviewer** — violations of the project
  rules gathered in §1 (`CLAUDE.md` and friends), divergences from established
  methods and conventions, reinventing functionality that already exists, and
  loose implementations that don't conform to existing structure. Compare the
  code under review to similar examples elsewhere in this codebase and surface
  divergences from the established norm. Reuse is the default: an existing
  implementation carries real weight, and matching it is usually the right call.
  But precedent is evidence, not immunity — if the established pattern is itself
  broken (a security/correctness defect, not merely a style choice), matching it
  *persists the dysfunction*. In that case flag the shared flaw (name the
  precedent) and fix it here rather than propagating it; don't reinvent a
  working wheel, but don't copy a broken one.
- **Blast-radius / production-impact reviewer** — review *severely*, as a senior
  engineer with deep expertise in this project's stack: backend architecture,
  frontend, data modelling, and the database in use, if applicable. Look past the diff itself to
  what it does to everything around it: what could break, how far the blast radius
  reaches, and what side-effects it introduces. Trace every downstream consumer
  of the changed code, schema, API shape, serializer, or contract — including
  callers not shown in the diff. Weigh, where relevant: migration hazards
  (table/row locks, long backfills, non-concurrent index builds, irreversible
  data changes, schema-dump drift); query/plan changes and N+1 or
  full-scan risk at production data volumes; concurrency and race windows;
  transaction boundaries and partial-failure/rollback behavior; cache,
  background-job, feature-flag, and hook/callback interactions; and backward
  compatibility for in-flight jobs, cached payloads, and clients on the old
  shape. Then answer the operational questions: what is **untested or edgy**,
  what are the bugs, gaps, oversights, and unhandled edge cases — and if it goes
  sideways in production, **what should someone watch** (which logs/metrics/alerts)
  and what's the rollback path? Surface anything with genuine production risk; for
  each finding, include the blast radius and, when it's an operational risk, a
  short "what to watch / how to recover" pointer.
  Two failure modes this lens must actively hunt, because a naive grep misses
  them: **(1) Removal breaks a cross-boundary caller.** When the diff deletes an
  endpoint, route, action, service, column, or exported symbol, a same-language
  symbol/route-helper grep is *not* proof of "no callers." Cross-boundary callers
  reference it by a *string surface*, not the symbol: frontend
  `fetch`/`axios`/XHR calls to a URL **path** (`/resources/:id/subresource`),
  server-to-server HTTP, reflective dispatch (`constantize`, `send`, `getattr`,
  `eval`), serializer keys, i18n keys, template/view lookups, cron or job class
  names in config. Search for the URL *path fragments* and the HTTP call sites,
  and trace the reverse direction — "what still calls this path?" — before
  accepting a deletion as safe.
  **(2) The PR's own claims are wrong.** Treat each load-bearing assertion in the
  PR description (what is kept and why, what is unused, which consumer needs a
  retained symbol) as a hypothesis to *disprove*, not context to trust: grep the
  post-change tree for the named consumer and report the claim as false when it
  doesn't hold, even if no runtime break results yet.
  This lens rewards extra-thoughtful analysis and long-horizon follow-through —
  run it on a high-intelligence model (see §7).
- **Over-engineering / complexity reviewer** — hunts unnecessary complexity;
  the diff's best outcome is getting *shorter*. Scope is complexity ONLY:
  correctness, security, and performance belong to the other lenses, never
  this one. This lens follows the vendored ponytail-review method described in
  **§2a** and reports in that format (one line per finding, tagged, ending with
  a net-lines metric). For the shared finding shape, map each item to
  severity 1–2 (pure complexity) plus a confidence, and let the refutation pass
  verify the proposed replacement is behavior-preserving.

Scale the number of reviewers to the diff: a tiny diff can use one combined
reviewer; a large, security-sensitive, or high-blast-radius diff should get all
six (and you may split a large diff by file group across several correctness
reviewers).

### 2a. Over-engineering lens — vendored from ponytail-review

> **Attribution.** The over-engineering lens below is adapted from the
> **ponytail-review** skill by DietrichGebert
> (https://github.com/DietrichGebert/ponytail), used under the MIT License.
> The full license and copyright notice are in `ATTRIBUTION.md` in this skill
> directory. Changes: reformatted as a lens within adversarial-review and
> wired into this skill's refutation and scoring stages.

Review the diff for unnecessary complexity. One line per finding: location,
what to cut, what replaces it. The diff's best outcome is getting shorter.

**Format:** `L<line>: <tag> <what>. <replacement>.`, or
`<file>:L<line>: ...` for multi-file diffs.

**Tags:**

- `delete:` dead code, unused flexibility, speculative feature. Replacement: nothing.
- `stdlib:` hand-rolled thing the standard library ships. Name the function.
- `native:` dependency or code doing what the platform already does. Name the feature.
- `yagni:` abstraction with one implementation, config nobody sets, layer with one caller.
- `shrink:` same logic, fewer lines. Show the shorter form.

**Examples:**

- `L12-38: stdlib: 27-line validator class. "@" in email, 1 line, real validation is the confirmation mail.`
- `L4: native: moment.js imported for one format call. Intl.DateTimeFormat, 0 deps.`
- `repo.py:L88: yagni: AbstractRepository with one implementation. Inline it until a second one exists.`
- `L52-71: delete: retry wrapper around an idempotent local call. Nothing replaces it.`
- `L30-44: shrink: manual loop builds dict. dict(zip(keys, values)), 1 line.`

**Scoring:** end this lens's output with the only metric that matters:
`net: -<N> lines possible.` If there is nothing to cut, say `Lean already. Ship.`
and stop.

**Boundaries:** over-engineering and complexity only — correctness bugs,
security holes, and performance are explicitly out of scope for this lens
(the other lenses own them). A single smoke test or `assert`-based self-check
is the ponytail minimum, not bloat — never flag it for deletion. This lens
lists cuts; it does not apply them.

**Cross-stack awareness.** Before emitting a `delete:`/`yagni:` cut for an
*unused* symbol, check the PR description for a declared stack / merge order.
If a later stacked PR (or an imminent, named consumer) uses the symbol,
downgrade to a NOTE ("unused in this stack, consumed by <PR>") rather than a
cut, and exclude it from the `net:` metric unless the consumer is
unverifiable. A "one implementation, zero callers" abstraction is not YAGNI
when the very next stacked PR is its first real consumer.

## 3. Adversarial refutation pass (the point of this skill)

Collect all candidate findings and dedupe by `file:line` + claim. Then, for
each candidate, spawn a **skeptic** subagent whose explicit job is to *refute*
the finding — prove it is a false positive. Instruct the skeptic to default to
"refuted" when uncertain and to check specifically:

- Is the flagged path actually reachable, or dead/guarded upstream?
- Is the concern already handled elsewhere (validation, policy, callback,
  framework default, type system)?
- Does the failure scenario actually reproduce, or does it rest on a misreading
  of the diff or surrounding code?
- Is this pre-existing behavior unchanged by this diff (out of scope)? Before
  scoring a correctness finding on a *reused* helper/sink, enumerate its
  callers on the **base branch**. If the same failure mode is already reachable
  there unchanged, mark it pre-existing and drop it — *unless* this diff
  materially widens exposure (a new input surface, or weaker upstream
  constraints than the existing callers had).
- For a **security escaping/injection** finding, "matches an existing
  implementation" or "proven pattern" is **not** a valid refutation — escaping
  completeness is judged against the target grammar, not a sibling. If the
  precedent shares the gap, the finding stands as shared exposure (this is the
  one place reuse does not earn a pass; see the security and precedent lenses).
- For **over-engineering** findings specifically: does the proposed replacement
  actually preserve behavior and cover the same edge cases, or does the
  "complexity" earn its keep (a real second caller, a config that is set, a
  library edge the stdlib one-liner misses)? Refute the cut if so.

**Refute the negatives, not only the positives.** A false negative — a real bug
the reviewers missed or waved off — is at least as costly as a false positive, and
this skill's biggest historical misses were all-clears, not over-eager findings.
So also spawn a skeptic against every **all-clear**: a lens's "verified clean",
"no surviving callers", "handled elsewhere / by the framework", or a
low-confidence dismissal of a real-looking omission or deletion. Instruct this
skeptic to *find the caller / reproduce the failure* using a **different search
modality** than the one that produced the all-clear (path-string grep instead of
symbol grep; the PR's base SHA instead of a moved HEAD; the downstream authorizer
instead of the creation site). An all-clear survives only if this skeptic also
fails to break it. Never let "grep found nothing" or "matches the existing
pattern" stand as the sole basis for clearing a deletion or a dropped-field
concern.

A finding **survives** only if the skeptic cannot refute it. For expensive or
borderline HIGH findings, use 3 skeptics and keep the finding only if at least
2 fail to refute it. Record the refutation verdict and reasoning for each.

## 4. Score and threshold

For each surviving finding compute `risk = severity × confidence`, where
severity is 1–5 and confidence is the **post-refutation** confidence (0.0–1.0,
not the reviewer's original). Risk therefore ranges 0–5. Bucket:

- **BLOCK (high risk)** — `risk ≥ 3.5` (e.g. severity 4–5 held at high
  confidence), or any confirmed, currently-reachable security/authz/PII issue
  regardless of score. These should stop a commit.
- **CONSIDER (medium)** — `2.0 ≤ risk < 3.5`.
- **NOTE (low)** — `risk < 2.0`. Summarize as a count; list only if asked.

Over-engineering findings that survive refutation are reported in their own
`OVER-ENGINEERING` block (ponytail format, with the net-lines metric) rather
than the risk buckets — they are quality cuts, not defects, and never
auto-BLOCK. If a complexity issue also causes a real bug or perf problem, the
owning lens (correctness/security) raises that separately and it is scored
normally.

**Reachability adjustment:** if a defect is real but not reachable in the
current code (e.g. a new controller with no route, dead code, a flag-gated path
that is off), label it **latent** and drop it one bucket — *unless the same
diff also makes it reachable* (adds the route, enables the flag), in which case
score it at full weight. Say explicitly when a finding is latent so the reader
knows it will bite the moment the path is wired up.

**`env/data-gated` findings.** Distinguish a *latent* defect (code not reachable
— no route, flag off, dead) from one that is fully reachable in code but whose
*manifestation* depends on an operational or data fact not verifiable from the
tree (an env var being set, a record always having an associated parent, a
tenant's plan or product type, whether any client still hits a removed path).
These are **not** latent — the code runs — so do not drop them a bucket and do
not bury them in NOTE. Score at would-be-reachable weight, label
`env/data-gated`, and state the single fact to go verify. Hand the reader an
actionable check, not a shrug.

**Inert-infra mode.** When an *entire* PR is inert foundational infra (no
callers in-tree yet — a new client, mapper, or library that later PRs will
consume), the blunt one-bucket latency drop can bury design defects that never
clear the threshold and then bite silently once wired up. In that case, score
each finding at its **would-be-reachable** weight and label it
`latent — full weight on wiring`, and always surface the highest such finding
even if it lands in NOTE, naming the PR/ticket that makes it reachable so the
risk is tracked across the stack rather than lost. A security primitive that
will fan out to many call sites (e.g. an escaping helper) is the archetype:
report it as if already reachable.

## 5. Self-review

After each evaluation, use a high-intelligence model to review the entire skill
reasoning and output. Identify the skill's successes and failures in that instance.
Consider ways that the skill could be improved, delivering a more holistic,
detailed, and thorough review. The goal is to develop a skill that can review
code with comparable effectiveness to a staff engineer.

If any potential improvements are identified, add these to the final report, like so:

```
REVIEW IMPROVEMENTS - <count>:

Proposal:
  • <lens> - <one-line improvement summary>
    <full explanation>

    Recommendation: <text to commit to adversarial-review/SKILL.md>
```

## 6. Report

Output a compact report, most severe first:

```
Adversarial review — <N> files, scope: <staged+unstaged | branch vs <base>>
Reviewers: <lenses run>   Candidates: <X>  →  Survived refutation: <Y>

BLOCK (n)
  • <file:line> — <claim>
      Scenario: <how it fails>
      Why it survived: <what the skeptic could not refute>
      Severity <s> · Confidence <c> · Risk <r>

CONSIDER (n)
  • ...

NOTE: <count> low-risk items (ask to see them).

BLAST RADIUS / IF IT GOES SIDEWAYS
  • <what the change touches downstream — consumers, schema, jobs, clients>
  • Watch: <logs / metrics / alerts that would show trouble>  ·  Rollback: <path>
  (Omit if the change is self-contained with no meaningful downstream reach.)

OVER-ENGINEERING (surviving cuts, ponytail format)
  • <file>:L<line>: <tag> <what>. <replacement>.
  net: -<N> lines possible.   (or "Lean already. Ship.")
```

Close with a one-line verdict: either **"No blocking issues — safe to commit"**
or **"<n> blocking issue(s) — recommend fixing before commit."** Do not commit
or bypass any git hook on the user's behalf; leave the decision to them. If the
user asks, offer to fix the surviving findings.

## 7. Sub-agents

Use appropriate models for the task at hand. For straightforward logic tests and
deterministic evaluation, cheaper models with weaker reasoning may be suitable.
For evaluation of intent, larger context, scope, and criteria requiring advanced
reasoning, use more intelligent models. In particular, run the
**blast-radius / production-impact** lens — and the refutation of its findings —
on the highest-intelligence model available: its value comes from
extra-thoughtful analysis and long-horizon follow-through across code it must
trace beyond the diff.
