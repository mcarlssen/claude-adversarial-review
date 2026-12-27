---
name: adversarial-review
description: >-
  Adversarial, multi-agent review of the current uncommitted diff before it is
  committed. First pins down what the change was meant to do, and asks the user
  if that isn't clear. Spawns parallel reviewers (intent, correctness,
  security/OWASP, language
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

**Find where to look.** Ask which files a reviewer could check by comparing them
with an existing example. If that's most of the diff, name the example, and list
the few new parts that need a close read. Give every reviewer that split. A claim
that a PR mirrors an example, in the PR body or your own, is a hypothesis: ask
what the example relies on that the diff doesn't show (a backend handler, a route,
a server-side gate), and whether it exists for the new copy too. Where it doesn't,
that gap is a new part.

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

### 1a. Establish the intent (before any reviewer runs)

A diff can be free of bugs and still not do what was asked. Write down what the
change was meant to achieve, so the intent reviewer in §2 can check it.

Take the intent from the first of these that states it:

1. The user's own request and later corrections in this session. A later
   correction overrides an earlier request.
2. A spec, plan or ticket the user pointed to or approved.
3. The PR description, when reviewing a PR.

**Never infer the intent from the diff**, or from commit messages or a PR
description that an agent wrote from the diff: the code always matches a goal
derived from it. Use those only to draft the question below.

Write the intent as:

- **Goal:** one sentence, in the user's terms.
- **Outcomes:** 2–5 results that can each be checked as true or false, such as
  "From the orders page, a person can download an invoice". One is enough for a
  tiny change. "Improve the orders page" is not checkable.
- **Out of scope:** anything the user ruled out or deferred.

**If the intent is not explicitly clear, ask the user and wait for the answer
before you start the review.** It is not clear when no source above states it,
when two sources conflict, when the request can be read in ways that would
change an outcome, or when you had to guess an outcome. Ask with
AskUserQuestion where available, in one round: show your draft goal and
outcomes, and ask only about the unclear parts. Do not run the other lenses in
the meantime. If nobody can answer (an unattended run), stop and return the
question as the result.

If the intent is clear, do not ask. State it in the report and continue.

## 2. Fan out: parallel adversarial reviewers

Spawn the following reviewers **in parallel** as subagents (Agent tool,
`general-purpose` or `Explore` type). Give each one the diff scope, the list of
touched files, and its lens. Each returns a list of candidate findings; each
finding must include: `file:line`, a one-sentence claim, a concrete
failure scenario (inputs/state → wrong/harmful result), a severity (1–5), and
its own confidence (0.0–1.0). Every step of the scenario cites the `file:line`
at the reviewed commit that makes it true. Drop a step that can't be cited, and
the finding with it if the scenario no longer holds, before refutation.

Give the intent from §1a to the intent reviewer only. The other reviewers judge
the code without it, so "it was meant to do that" never excuses a defect.

- **Intent reviewer** — did the change do what was asked? Mark each outcome from
  §1a **met**, **partly met**, **not met**, or **not verifiable from code**, and
  cite the code that proves it. Trace each outcome from the page or entry point
  where a person starts, not from the function that implements it: a working
  function that nothing reaches is not met. Then look for:
  - **Unfinished work** — other callers, screens, seeds, fixtures, stored rows
    or docs that the goal covers and the diff left as they were.
  - **Unrequested changes** — behavior, copy or design the user didn't ask for
    and the goal doesn't need. Necessary supporting work is not a finding.

  Each partly met or not met outcome, and each unrequested change, is a
  candidate finding. For missing work, replace `file:line` with the outcome and
  the place where the work should be. Cite the entry point you traced from and
  what you searched, so the citation rule above still holds. An outcome that
  needs a running app is not verifiable from code: list it to check in the app,
  don't guess.
- **Semantic correctness reviewer** — logic errors, off-by-one, null/undefined and empty
  handling, error/exception paths, incorrect state transitions, race
  conditions, broken invariants, N+1 or wrong DB queries, mishandled
  promises/futures, regressions in edited behavior. Beyond those, three assumptions account for
  most of what a careful read still misses. Each names something the diff treats
  as settled that isn't:
  - **Assumed equivalence.** The diff treats two things as identical: a
    hard-coded literal and a method's computed output, an id returned by an
    external system and the id a caller supplies, source text and the bytes the
    engine actually receives, an inferred field name and the real one. Resolve
    the *consumer's* actual value and compare against that — never the
    identifier, the source, or a matching-looking literal. Where a host language
    renders the value (heredocs, f-strings, escapes), verify by execution rather
    than by eye; a one-character mangle in a query is a data-integrity bug.
  - **Assumed completeness.** The diff adds a path beside one that already
    exists — a shim next to the normal create, a widget replacing a redirect, a
    second branch for some tenants — and the defect is what it *drops*.
    Enumerate every argument, option, and attribute the established path passes
    and diff it field by field. Omissions fail silently and late: a missing
    ownership field that a downstream endpoint authorizes against, or a dropped
    compliance option so the new path quietly does less. For each field the old
    path sets and the new one omits, answer "what authorizes on this, or what
    does its absence turn off, downstream?" Weight silent parity gaps HIGH.
  - **Assumed continuity.** The diff removes a guard, flag, branch, or hook, and
    the question is what that thing was holding back — and for whom. A deleted
    flag check runs the gated path for every actor the flag was OFF for. A
    branch removed from the *head* of a first-match chain un-gates every sibling
    below it, where a tail removal un-gates nothing. A claimed or in-flight state
    whose only exit is the claiming process is stranded the moment that process
    dies. In each case name what stopped being suppressed, or stopped happening,
    and who notices — then check whether the base branch had an automatic
    recovery path that the diff quietly removes. Those live in unchanged code and
    appear nowhere in the diff.

  `references/failure-modes.md` holds the worked cases behind each principle —
  the exact shapes, why a naive read misses them, and how to verify. Read it when
  a diff plausibly matches a principle and you want the specific check.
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
- **Blast-radius / production-impact reviewer** — review *severely*, as a
  senior engineer with deep expertise in this project's stack: backend
  architecture, frontend, data modelling, and the database in use, if
  applicable. Look past the diff itself to what it does to everything around
  it: what could break, how far the blast radius
  reaches, and what side-effects it introduces. Trace every downstream consumer
  of the changed code, schema, API shape, serializer, or contract — including
  callers not shown in the diff. Weigh, where relevant: migration hazards
  (table/row locks, long backfills, non-concurrent index builds, irreversible
  data changes, schema-dump drift); query/plan changes and N+1 or
  full-scan risk at production data volumes; concurrency and race windows;
  transaction boundaries and partial-failure/rollback behavior; cache,
  background-job, feature-flag, and hook/callback interactions; and backward
  compatibility for in-flight jobs, cached payloads, and clients on the old shape. Then answer
  the operational questions: what is **untested or edgy**, what are the bugs,
  gaps, oversights, and unhandled edge cases? For test code, ask what the test
  depends on that the repo doesn't control: a live third-party host, a real
  credential or sandbox account (and whose), or data whose shape and count the
  test can't set (including a `skip` keyed on that data). How do sibling tests
  stub the same boundary? And if it goes sideways in prod,
  **what should someone watch** (which logs/metrics/alerts) and what's the
  rollback path? Surface anything with genuine production risk; for each
  finding, include the blast radius and, when it's an operational risk, a short
  "what to watch / how to recover" pointer.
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
  **Answer base-branch reachability for every finding.** State explicitly whether
  the failure mode is already reachable on the BASE branch unchanged, and cite the
  base-tree code that decides it; a finding that does not answer this is
  incomplete. This lens sees the widest blast radius and so inflates severity the
  most — the single question "does this already fail today?" is what separates a
  real regression from a pre-existing condition the diff merely stands next to.
  Where it is pre-existing, report only the DELTA this diff adds (a new input
  surface, a widened scope, a consumer newly stranded, a loop that now aborts
  earlier) and score that delta, not the whole failure.
  This lens rewards extra-thoughtful
  analysis and long-horizon follow-through — run it on a high-intelligence
  model (see §7).
- **Over-engineering / complexity reviewer** — hunts unnecessary complexity;
  the diff's best outcome is getting *shorter*. Scope is complexity ONLY:
  correctness, security, and performance belong to the other lenses, never
  this one. This lens follows the vendored ponytail-review method described in
  **§2a** and reports in that format (one line per finding, tagged, ending with
  a net-lines metric). For the shared finding shape, map each item to
  severity 1–2 (pure complexity) plus a confidence, and let the refutation pass
  verify the proposed replacement is behavior-preserving.

Scale the number of reviewers to the diff: a tiny diff can use one combined
reviewer, plus the intent reviewer; a large, security-sensitive, or
high-blast-radius diff should get all seven (and you may split a large diff by
file group across several correctness reviewers).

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

Collect all candidate findings and dedupe by `file:line` (or outcome) + claim. Then, for
each candidate, spawn a **skeptic** subagent whose explicit job is to *refute*
the finding — prove it is a false positive. Give the skeptic the claim and its
cited facts only, never the reviewer's reasoning: a skeptic that reads the
argument tends to agree with it, and two agreeing agents are then one opinion
counted twice. Instruct the skeptic to default to "refuted" when uncertain and
to check specifically:

- Is the flagged path actually reachable, or dead/guarded upstream?
- Is the concern already handled elsewhere (validation, policy, callback,
  framework default, type system)?
- Does the failure scenario actually reproduce, or does it rest on a misreading
  of the diff or surrounding code? A failure that waits on something outside
  the repo (a third-party service, a credential, live data) reproduces once that
  thing changes, so "it passes today" doesn't refute it. Neither does "it's only
  test code": a test that CI runs can block every PR.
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
- For any finding or all-clear resting on **ORM / gem / framework delegation,
  generated SQL, or metaprogrammed dispatch**, settle it by EXECUTION, not by
  reading the library. Install the pinned versions in a scratch dir and run a
  minimal repro that prints the emitted SQL and the result. Source-reading
  reliably establishes control flow but not what the database actually receives,
  and near-identical call sites diverge silently (e.g. a gem that patches
  `where!` does not patch `where.not`, which builds its clause directly). If the
  environment cannot run the repro, say so explicitly and lower confidence rather
  than presenting a source-read as verification. A repro proves *a* failure,
  not *this* one; see "Repro through the real caller" in
  `references/failure-modes.md`.
- For **over-engineering** findings specifically: does the proposed replacement
  actually preserve behavior and cover the same edge cases, or does the
  "complexity" earn its keep (a real second caller, a config that is set, a
  library edge the stdlib one-liner misses)? Refute the cut if so.
- When a diff **deletes a defensive workaround** — a regex, a retry, a guard, a
  fallback — on the grounds that some new upstream mechanism makes it
  unnecessary, do not evaluate how strong the new mechanism is. Recover why the
  workaround was written instead: read its base-branch tests and fixtures, its
  comment, and the commit that introduced it. Then ask whether the new mechanism
  addresses that exact cause. A fixture demonstrating the original bad input is
  decisive — if that recorded input would still pass through the new mechanism
  unchanged, the deletion is a regression no matter how good the replacement is.
  Guarantees about *structure* (schema conformance, type validity, parse success)
  never imply guarantees about *content*. A lens that cleared the deletion on a
  different axis, such as injection safety, has not cleared it on data quality.
- For **intent** findings: give the skeptic the intent from §1a. "There is no
  line to point to" and "the diff didn't touch that" are **not** valid
  refutations of missing work. Default-to-refuted does not apply here either:
  the skeptic refutes a missing outcome only by citing the code that delivers
  it, and an unrequested change only by citing the request or the outcome that
  needs it.

**Refute the negatives, not only the positives.** A **met** verdict on an outcome
is an all-clear too, so it gets a skeptic like the others below. A false negative — a real bug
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
Surviving is not proof: a skeptic can only refute with facts someone gathered.
So for each survivor, name the one fact that would overturn it.

## 4. Score and threshold

For each surviving finding compute `risk = severity × confidence`, where
severity is 1–5 and confidence is the **post-refutation** confidence (0.0–1.0,
not the reviewer's original). Risk therefore ranges 0–5. Bucket:

- **BLOCK (high risk)** — `risk ≥ 3.5` (e.g. severity 4–5 held at high
  confidence), or any confirmed, currently-reachable security/authz/PII issue
  regardless of score. These should stop a commit.
  An outcome that is confirmed **not met** also goes here, regardless of score.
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
tenant's plan or product type, whether any client still hits a removed path). These are **not**
latent — the code runs — so do not drop them a bucket and do not bury them in
NOTE. Score at would-be-reachable weight, label `env/data-gated`, and state the
single fact to go verify. Hand the reader an actionable check, not a shrug.

**Whose system is it?** When a finding involves code that reaches outside the
repo, ask who owns what it touches and what our code does to it. Severity rises
as our control falls: our code, then our own infrastructure, then a vendor's
production API, then a vendor's sandbox, then an account that belongs to a
customer. A sandbox is less stable than production, and nobody promises to keep
it working for us. A customer's account adds costs beyond our CI: their data,
their rate limits, their logs, and their view of us. Read identifiers for
ownership. A subdomain, account ID, or email that names an organization other
than ours is evidence that the system belongs to someone else. When you can't
tell, don't score it down. State the ownership question for the author in the
finding.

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

**Every addition must name what it replaces.** This step runs after every review
and only ever proposes additions, so left alone it grows the skill without bound —
and a rule that dilutes attention or overfits to one past diff costs more than the
miss that prompted it. So name the merge or deletion each proposal pays for.
Prefer sharpening an existing principle over adding a sibling beside it: if the
new case is an instance of one already here, the improvement is to that
principle's wording, and the specifics belong in `references/failure-modes.md`.
"Nothing to delete, this is genuinely new" is legitimate — but it's a claim to
defend, not the default.

Three rules of thumb:

- **Prefer questions to prescriptions.** "What releases this state if its holder
  dies?" generalizes; "check whether this job runner's shutdown exception is
  catchable" doesn't.
  Questions provoke reasoning, assertions get pattern-matched.
- **Growth is fine; misplaced growth isn't.** A genuinely new lens or phase earns
  its space, and length is not the thing to minimize — a rule too terse to be
  understood costs more than the lines it saves. Watch *where* growth lands
  instead. `SKILL.md` ships to every fan-out subagent, five to eleven times per
  review, so it should hold principles. `references/` loads on demand, so cases
  there are close to free. The smell to act on is **four or more sibling bullets
  under one lens**: that many near-duplicates almost always means a shared
  principle is hiding in them, and the correctness lens reached seven before
  anyone noticed.
- **Check the corpus before adding.** `references/failure-modes.md` records the
  cases that have actually bitten. Before proposing a rule, ask whether the
  existing principles already catch its case — and whether the new rule would
  catch anything else in there that they miss. A rule that fires on exactly one
  recorded case, and only in hindsight, is a candidate for `references/` rather
  than for a lens.

## 6. Report

Output a compact report, most severe first:

```
Adversarial review — <N> files, scope: <staged+unstaged | branch vs <base>>
Reviewers: <lenses run>   Candidates: <X>  →  Survived refutation: <Y>
Mirrors: <example, or "nothing">   New parts: <the few that need a close read>

INTENT — <goal>  (source: <request | spec path | PR description | user's answer>)
  • <outcome> — <met | partly met | not met | not verifiable from code>: <evidence>
  • Unrequested: <surviving changes nobody asked for, or omit>

BLOCK (n)
  • <file:line, or outcome for missing work> — <claim>
      Scenario: <how it fails>
      Overturned by: <the one fact that would refute it, if someone found it>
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
or **"<n> blocking issue(s) — recommend fixing before commit."** If any outcome
is not verifiable from code, add **"Check in the app: <outcomes>."** Do not commit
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
