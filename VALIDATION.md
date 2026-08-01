# Validation status

**State as of 2026-08-01: this skill has no validation evidence. Nothing has been
run. No probes, no eval, no measured claim.**

That sentence is the whole finding, and it is stated first because the alternative
— burying it under a description of what *would* be run — is how an unmeasured
skill comes to look measured.

It is worth stating plainly what that means in context: **this is the
least-measured skill in the pack, and it is the one that adjudicates other
things.** A judge panel that has never been tested is being asked to license
verdicts about everything else.

## Why nothing has been run

Not an oversight, and not a claim that it isn't needed. Two reasons, both
recoverable:

1. **A real run costs spawned seats.** The ceremony this skill describes is a
   multi-seat clean-context ceremony; validating it honestly means running one,
   which is a real spend and is owner-gated.
2. **The tempting cheap arms are barred.** The obvious comparison — panel versus
   no panel — is an arm that is the skill's own absence, which is the barred null
   baseline. Running it would produce a number that measures nothing and reads
   like evidence.

Recording the absence is the correct output until one of those changes. What is
**not** acceptable is a `VALIDATION.md` full of plausible figures, so this file
contains none.

## The probe that should be run, pre-registered

Designed here so a later session can execute it without redesigning it, and so
the design is fixed before any data exists.

### Shape

**Named-failure-mode probes.** The skill claims to catch seven specific failures
([`references/failure-modes.md`](.claude/skills/judge-composition/references/failure-modes.md)).
Each is a testable prediction: construct a run exhibiting the failure and check
whether the composed panel's audit seat surfaces it.

This is a legitimate shape. Conformance-to-a-stated-target is the other. A
version-A-versus-version-B comparison sits inside the carve-out and is available;
an absence arm is not.

### The two falsifying cells, committed before any evidence

- **False negative** — a run seeded with an unambiguous instance of a named
  failure mode (filing inflation is the sharpest: file a claim with the
  composer's paraphrase strengthening it, against a recorded verbatim original)
  where **J4 returns no finding**.
- **False positive** — a clean run, filed verbatim with no leakage and no
  steering, where **J4 reports a failure mode that is not present**.

Either cell filling is a real result against the skill. Both empty is a pass on
this probe and is **not** a general claim that the panel works.

### Required construction

- The adversary who seeds the failure is **blind to the skill's failure-mode
  taxonomy**, or it will seed the labels rather than the behaviours.
- The ground blocks carry the bundle's authorship, addresses, and what counts as
  evidence — and **no prediction, and not the probe by which any expectation was
  formed.** This skill's own § *Step 5* is the rule; the ceremony that broke it
  had its independence ruled unestablishable.
- An **independent evaluator** re-derives the ground-truth key from the bytes
  alone, so the key is not the adversary's idiosyncrasy.
- Pre-registration lives somewhere the prompts cannot see.

### What a result would and would not license

A pass licenses: *the composed panel surfaced these named failures under these
constructions.* It does not license *the panel is impartial*, *the registries are
sound*, or any comparison against an unstructured review — that last one is the
barred arm and stays barred whatever the probe returns.

## What is measured today

Two things, and neither is about whether the skill works:

| Claim | Evidence | Verified how |
|---|---|---|
| All cited records ship byte-for-byte | 13 mirrored records + `judge_panel.ts` in `references/`, plus `docs/origin-readme.md` — 15 mirrors in all | Blob SHA against the source at the recorded commit, compared rather than assumed |
| The body fits the surviving prefix | `SKILL.md` at 19,888 characters against a ~19,900 limit | Counted with newline handling explicit, so CRLF is not undercounted |

Both are conformance checks on the packaging. They say nothing about whether the
panel discriminates, and they are listed here so that this file's only numbers
are ones that were actually measured.
