# Correctness failure modes — worked examples

The correctness lens in `SKILL.md` states three principles. This file holds the
concrete cases each principle was generalized from: the exact shape, why a naive
read misses it, and how to verify.

It has two jobs. **As a checklist**, read it when a diff plausibly matches one of
the three principles and you want the specific check. Don't treat the list as
exhaustive — it records what has bitten before, not the boundary of what can.

**As a benchmark**, it is the corpus a proposed rule has to justify itself
against. Every case here is a real defect a real review either caught or missed,
so before adding a rule to a lens, ask two questions of this file: do the
existing principles already catch this case, and would the new rule catch
anything else recorded here that they miss? A rule that fires on exactly one
case, and only in hindsight, belongs here rather than in a lens. This is also the
seed of a proper eval set — with provenance, each case becomes a test you can
replay under `claude plugin eval --ablation with-without` to see whether a rule
earns its tokens instead of assuming it does.

**Adding a case.** A new case belongs here only if it is genuinely not an
instance of an existing one; if it is an instance, sharpen the existing case
instead. Record the PR that produced it and whether the skill *caught* or
*missed* it, so a later pass can ask whether the rule it motivated ever fired
again.

**Provenance is currently incomplete.** The cases below came from reviews of a
private codebase, so none links its source PR. They are still valid checks, but
they can't serve as replayable tests until you record a case from your own
repositories.

---

## Principle 1 — Assumed equivalence

*Two things the diff treats as identical. Resolve the consumer's actual value.*

### Identifier round-tripping

When a result set is keyed by a value *returned* from an external system but
looked up by *caller-supplied* input (ids, emails, slugs), verify the two forms
are guaranteed identical — canonicalization, case, length variants (e.g. 15- vs
18-character Salesforce ids). Flag lookups that assume the echo equals the input.

### Raw-query string-literal rendering

For any raw SQL, shell, or regex built from a host-language string literal —
especially interpolating heredocs (`<<~SQL` vs the non-interpolating
`<<~'SQL'`), double-quoted strings, and f-strings — render the literal *as the
host language will* and inspect the exact bytes the target receives. Do not read
the source.

Escape sequences (`\S`, `\d`, `\.`), quote-doubling, and `#{}`/`${}`
interpolation are silently transformed at parse time, so a predicate that looks
right in source can reach the engine as something else. An interpolating heredoc
turns `!~ '\S'` into `!~ 'S'`, flipping a blank-only filter into a
match-almost-everything one. Verify empirically (`ruby -e`, a REPL) rather than
by eye: a one-character mangle in a migration or query is a data-integrity bug,
not a style nit.

### Hard-coded label, enum, or option parity

When a diff hard-codes a constant that claims parity with a method's output — a
filter option meant to match a displayed name, a status string meant to equal an
enum, a copy constant mirroring an i18n key — resolve the method's *real* return
value, including its dynamic, i18n, and per-tenant branches.

A literal that merely resembles the method's name is not proof of parity. If the
method computes its value (a tenant-custom label, a humanized enum, a branch
returning a different string), the hard-coded copy silently disagrees with what
users actually see. Verify against the method body, not its identifier.

---

## Principle 2 — Assumed completeness

*A new or parallel path. Diff it field by field against the one it mirrors.*

### Parity with the path being mirrored or replaced

When the diff adds a *new* implementation of an existing flow — a legacy/API
shim beside the normal create, an embedded widget replacing a hosted redirect, a
second code path for a subset of tenants — enumerate every argument, option, and
attribute the established path passes, and diff it against the new one.

A **dropped** field is the defect, and it fails in two silent ways:

- An omitted ownership or actor field (`user_id`, `created_by`,
  `correlation_id`, tenant scoping) that a *downstream* endpoint authorizes
  against. The record is created fine, then later requests 403 or vanish from a
  scoped query.
- A dropped capability or compliance option — identity-verification checks like
  SSN, selfie, or government id; consent flags; notification toggles — so the
  new path quietly does *less* than the old one.

Neither throws at creation time, so tests and monitoring miss them. Weight
silent parity gaps HIGH. For each field the old path sets and the new one omits,
answer: what authorizes on this, or what does its absence turn off, downstream?

### Shared-projection failure radius

When a change adds a field or column to a *shared* read projection — SQL
`SELECT` lists, GraphQL selection sets, batched API field lists — determine the
blast radius. Does one invalid or absent field fail only that field, or the
entire query or batch for every record? Flag all-or-nothing projections whose
new member is unverified, such as an inferred external API field name.

---

## Principle 3 — Assumed continuity

*Something stops being suppressed, or stops happening. Name what it was.*

### Flag removal and un-gating

When a diff deletes a feature-flag check rather than adding one, do not treat it
as dead-code removal. Determine what the flag gated. If it gated *behavior or
display* — not merely dormant code with no data behind it — removing it makes
the gated path run for every actor the flag was OFF for.

Trace whether the underlying work (jobs, external API calls, data writes)
already ran unconditionally. If so, the flag only hid results, and un-gating
surfaces existing production data plus new side effects. Report the change as a
**live behavior change contingent on unobservable production rollout state**,
name the exact flags and the rollout condition required for it to be
behavior-preserving, and score it at full weight — not latent — unless the PR
proves 100% rollout.

### Removal from a first-match chain

For a removal from a first-match chain (if/elsif, case, ordered predicate list,
routing table), record the removed branch's INDEX and enumerate every branch
that was previously unreachable because of it.

Removing the tail un-gates nothing. Removing the head un-gates every sibling
below it, which turns "we moved a leg" into a live behavior change for any actor
matching two branches at once. When the PR cites a precedent for the move,
verify the precedent removed a branch at the same position: a tail-removal
precedent does not license a head removal, and the difference is invisible in
the diff.

### Claim without a reaper

*From a real review — missed by the lens rules; found by free-form tracing, then
upheld by three independent skeptics.*

When a diff adds an in-flight, "claimed", or "processing" state entered by
compare-and-swap or a lock, do not stop at "does the CAS work". Ask what
releases the state if the process holding it dies.

Enumerate every exit and classify each as (a) the claiming run itself, (b)
another automated actor, or (c) a human. If every exit is (a), the state is
unowned and any abnormal termination strands it permanently — score at full
weight.

Then check the interruption semantics concretely. Does the job runner redeliver
with the *original* arguments? A claim keyed on the pre-claim value no-ops on
redelivery. Is the shutdown exception catchable at all? `Sidekiq::Shutdown`
inherits from `Interrupt`, so `rescue StandardError` never fires.

Finally, diff the base branch's equivalent in-flight state for automatic
re-drives. An observer or `case` arm that re-enqueued from the old state and has
no arm for the new one is a removed safety net, and it appears nowhere in the
diff.

---

## Blast-radius cases

*Cases for the blast-radius lens, not the three correctness principles.*

### Test depends on a system the repo doesn't control

*From a PR that predates this skill. It broke CI for every PR months later,
when a vendor's sandbox began rejecting requests. Caught on a blind
replay of that diff with the SKILL.md rules this case motivated: the
live-sandbox dependency scored CONSIDER, and the pagination test that skips on
sandbox data scored BLOCK.*

An E2E scenario pointed one vendor integration at that vendor's live sandbox
subdomain, with no stub. The scenario for a second vendor beside it was stubbed, with a
comment saying live calls exceed Playwright's waits. A pagination test in the
same spec skipped itself when the sandbox returned 15 or fewer records.

When a diff adds or changes test code, ask what the test needs that the repo
doesn't control: a third-party host, a real credential or sandbox account, or
data whose shape or count the test can't set. A `skip` or early return keyed
on that data is the same dependency, hiding as a guard. Compare with how
sibling tests in the same file stub the same boundary. Don't accept "it passes
today" or "it's only test code". The failure arrives when the outside system
changes, and it blocks every PR.

---

## Refutation method

*Cases for how a skeptic settles a finding, not the three correctness principles.*

### Repro through the real caller

*From Cindy Sridharan, "How to effectively debug when you no longer understand
the code" (Medium, 2026-10-10). Not yet seen in a review.*

A repro proves that *a* failure exists, not that it is the failure the finding
claims. In the article, a coworker's test harness reproduced a hang by
simulating clock skew. The symptom matched, but the packet capture and the
kernel IPC state didn't, so it was a different bug.

When a skeptic settles a finding by execution, ask two questions. Does the
repro enter through the same caller the finding names, with the input shape
that caller really sends? A repro that calls a service directly with
hand-built params can hit a branch the real controller never reaches, or miss
one it does. And does the repro show the same evidence the finding cites,
such as the same SQL, the same record state, or the same exception? If not,
the repro is real but it is about something else: it neither confirms nor
refutes the finding.
