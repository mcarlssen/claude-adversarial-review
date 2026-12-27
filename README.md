# adversarial-review

A Claude Code plugin that runs an **adversarial, multi-agent review** of your
uncommitted diff before you commit it.

Most AI review tools have the same failure mode: they hand you a wall of
plausible-sounding findings, you check the first three, two are wrong, and you
stop reading. This one adds a step — every candidate finding is handed to a
**skeptic agent whose job is to disprove it**. Only findings the skeptic fails
to refute reach you, scored by `severity × confidence`.

It is read-only. It never edits, stages, or commits, and never bypasses a git
hook. Fixing what it finds is a separate, opt-in step.

## Install

```
/plugin marketplace add mcarlssen/claude-adversarial-review
/plugin install adversarial-review
```

Then, in any repo:

```
/adversarial-review
```

or just ask Claude to "adversarially review this diff before I commit".

## What it does

1. **Establishes scope.** Staged + unstaged changes, or — if the tree is clean —
   this branch against its detected base. Handles the merged-PR case by pinning
   the true merge-base, so a later hot-fix in the working tree can't mask the
   bug the PR introduced. It also names the existing example the diff copies,
   if any, and the few new parts that need a close read.
2. **Establishes intent.** Writes down the goal and a few checkable outcomes,
   taken from your request, a spec you approved, or the PR description, and
   never from the diff. If the intent isn't clear, it asks you before any
   reviewer runs.
3. **Fans out parallel reviewers**, each with one lens. Every step of a
   finding's failure scenario must cite a `file:line`, or the finding is
   dropped before refutation.
   - *Intent* — did the change do what was asked? Marks each outcome met, partly
     met, not met, or not verifiable from code, and reports unfinished work and
     changes nobody asked for. The other lenses don't see the intent, so "it was
     meant to do that" never excuses a defect.
   - *Semantic correctness* — logic, state, races, queries, plus three
     assumptions that survive ordinary review: that two values are the same
     (a literal and a computed label, an id you sent and the id that came
     back), that a new path passes everything the old path did, and that a
     deleted guard, flag, or branch was holding nothing back.
     `references/failure-modes.md` holds the worked cases behind each one.
   - *Security* — OWASP top-10, with injection findings judged against the
     target grammar's full escape set rather than "we already do it this way".
   - *Language convention* — idiom and safety issues in whatever languages the
     diff touches, not style nits the linter already owns.
   - *Project convention and precedent* — reads your `CLAUDE.md`,
     `CONTRIBUTING.md`, and linter configs, and compares the diff against
     existing in-repo patterns. Reuse is the default, but a broken precedent
     gets flagged rather than propagated.
   - *Blast radius / production impact* — downstream consumers, migration
     hazards, query plans, backward compatibility for in-flight jobs and cached
     payloads, plus what to watch and how to roll back. Actively hunts
     cross-boundary callers that a symbol grep misses (URL path strings,
     reflective dispatch, job names in config). Flags tests that depend on
     things the repo doesn't control, such as a live vendor sandbox. For every
     finding, it says whether the failure already happens on the base branch,
     and scores only what the diff adds.
   - *Over-engineering* — the diff's best outcome is getting shorter.
4. **Refutes everything.** Each finding gets a skeptic; borderline high-severity
   findings get three, and survive only on a 2-of-3 vote. A skeptic sees the
   claim and its cited facts, never the reviewer's argument, so it can't just
   agree. Claims about ORM or framework behavior are settled by running code,
   not by reading the library. Crucially, the
   **all-clears get refuted too** — a "no callers found" or "handled by the
   framework" must survive a skeptic searching by a *different modality* than
   the one that produced it. Missed bugs are at least as expensive as false
   positives.
5. **Scores and thresholds.** `risk = severity × post-refutation confidence`,
   bucketed BLOCK / CONSIDER / NOTE, with explicit handling for defects that are
   real but not yet reachable (`latent`), real but dependent on an operational
   fact you have to go check (`env/data-gated`), and whole PRs of not-yet-wired
   infrastructure (scored at would-be-reachable weight so design defects don't
   get buried). Severity rises as your control over the touched system falls:
   your code, your infrastructure, a vendor's API, a customer's account. Each
   surviving finding names the one fact that would overturn it.

## Configuring it for your project

Nothing is required. The skill discovers project rules on its own — the nearest
`CLAUDE.md`, plus `CONTRIBUTING.md`, `AGENTS.md`, a `docs/` style guide, and
linter/formatter configs. If your project states no rules, the convention lens
falls back to in-repo precedent.

Two things are worth tuning if you fork it:

- **Severity calibration** in the security lens (`SKILL.md` §2). It weights
  authz gaps and PII leakage high where the code touches financial, health, or
  credential data. Adjust to your risk profile.
- **The BLOCK threshold** (`risk ≥ 3.5`, `SKILL.md` §4). Lower it if you want a
  louder reviewer.

## Cost

It spawns a lot of subagents — seven reviewers plus a skeptic per finding, and up
to three on borderline ones. That's the tradeoff for the signal-to-noise ratio.
The skill scales reviewer count down for small diffs, but a large,
security-sensitive diff is genuinely expensive. Use it before you commit
something that matters, not on every save.

## Enforcement

**Manual only** by design — it does not auto-run or gate commits. If you want it
to run before every commit, add the guidance to your project's `CLAUDE.md` or
wire a `PreToolUse` hook yourself.

## Attribution

The over-engineering/complexity lens (`SKILL.md` §2a) is adapted from the
MIT-licensed [ponytail-review](https://github.com/DietrichGebert/ponytail) skill
by DietrichGebert. Full license and copyright notice:
[`skills/adversarial-review/ATTRIBUTION.md`](skills/adversarial-review/ATTRIBUTION.md).

## License

MIT — see [`LICENSE`](LICENSE).
