---
name: plan-mode
description: "Self-check that forces planning before any non-trivial implementation. Use at the start of any feature build, schema change, multi-system change, or task with 3+ steps. Especially relevant right after finishing a heads-down execute task and shifting into a new build, the momentum trap that causes planning to get skipped."
---

# Plan Mode

A discipline for catching the work that should be planned before it gets built. The failure it prevents is shipping working code that nonetheless bakes in avoidable debt, because the build started before anyone asked the cheap up-front questions.

## The rule

> Before writing implementation code for a non-trivial task, stop and plan. Run a simplification pass and a security/threat pass against the proposed change, then refine it into a phased vertical plan before starting.
>
> Enter planning for ANY non-trivial task (3+ steps or an architectural decision). If something goes sideways mid-build, STOP and re-plan instead of pushing through.

## Self-check trigger

Run this checklist at the start of a task. If **any** answer is yes, plan first:

1. Does this introduce a new database table, column, or migration?
2. Does this introduce a new endpoint that mutates state?
3. Does this touch two or more systems or services?
4. Does this introduce 3+ new files or 3+ steps?
5. Does this change a public-facing schema, vocabulary, or contract?
6. Does this involve "for v1 we'll do X, later v2 we'll add Y" framing? (That framing IS a plan, make it explicit.)
7. Am I about to write a wireframe, sketch, or "basic template"? (That's a draft plan, but not yet a refined one, still owes the simplification and security passes.)

## The momentum trap

The most common way planning gets skipped is **task-shift momentum**: the previous task was a heads-down execute grind ("work until it's done"), and when the next request arrives the same mode carries forward without resetting.

**Reset trigger:** when the work changes type, from "keep executing the same kind of work" to "build something new," that is a hard reset back to planning. Type-shifts that require a reset:

- Data/enrichment work to feature build
- Import script to schema migration
- Bug fix to refactor
- "Find me the answer" to "build me the thing"

If a new request follows an execute task and it trips the self-check above, **stop and plan**, even when it feels like a continuation.

## The two passes

Before presenting a plan, run two passes against the proposed change:

**Simplification pass.** Where am I duplicating? Where am I over-modeling? Where am I building three things when one will do? Is this the third place I'm typing the same enum or rule? Does this need to be N separate surfaces, or one?

**Security / threat pass.** First establish the threat model: *what is the deployment context?* A local single-user tool has no attack surface; an internet-facing service does. Do not produce findings until the threat model is set. Once it is, check the ones that match: who can hit each mutating endpoint, auth boundaries, secrets handling, injection points, rate limits, data-exfil paths. A finding that does not match the threat model is noise, and worse, it pushes the plan in the wrong direction (shipping auth and rate limits to a localhost tool with no users to authenticate).

If your environment has dedicated simplify/security tools or skills, run them here. If not, run the passes by hand using the questions above.

## The output shape: phased vertical, not horizontal

After the two passes, present a **phased vertical** plan. Each phase ships an end-to-end working slice, smallest or riskiest first. Each phase is shippable and reversible, and de-risks the next.

**Wrong (horizontal, layer by layer):**
```
Phase 1: schema
Phase 2: API
Phase 3: UI
Phase 4: integration sync
```

**Right (vertical, slice by slice):**
```
Phase 1: Read-only view wired to existing data (no schema, no writes) - proves the sort/filter logic
Phase 2: Manual insert via direct SQL + the view reads it (no API, no write UI) - proves the data path
Phase 3: API + form + auth check (no external sync yet) - proves the write path
Phase 4: External sync added behind a flag - proves the cross-system handoff
```

## What the discipline catches (illustrative)

A build that skipped planning and carried execute-mode momentum shipped code that worked but had:

| Issue | What the passes would have caught |
|---|---|
| A mutating endpoint left unauthenticated; anyone with the URL can write to the DB and burn API quota | The security pass always asks "who can hit this endpoint?" |
| The same vocabulary/enum duplicated across three files | The simplification pass always asks "is this the third place I'm typing this?" |
| User-facing script/content hardcoded in markup, uneditable without a redeploy | Planning forces "where does this content live, and who owns it?" |
| A wireframe promised autosave; shipped without it | A phased vertical would have made autosave its own phase |
| Three routes where one split view would serve | The simplification pass asks "does this need to be three things?" |
| No created_by/ownership column (single-user assumption baked in silently) | Planning forces auth and multi-user assumptions to be explicit |

The code worked. The point is the gap between shipping discipline and shipping momentum: pay the planning cost up front instead of leaving the debt for the next session.

## How to apply

When the self-check flags that planning is required:

1. **Stop.** Do not write implementation code yet.
2. **Enter planning mode** (formally, if your environment supports it).
3. **Run the simplification pass** against the proposed plan.
4. **Run the security/threat pass** against the proposed plan, threat model first.
5. **Refine into a phased vertical.** Smallest, riskiest, or most-foundational slice first; each phase end-to-end.
6. **Present the plan and get explicit approval** before building.

## When NOT to use this

- Single-file edits (rename a variable, fix a typo, change a string).
- Read-only tasks (find X, show Y, summarize Z).
- Reversible local actions already authorized (running tests, reformatting).
- The user explicitly said "don't plan, just do it" (rare; even then, offer a 3-bullet plan first).

## Self-correcting note

If you are mid-implementation and realize you skipped planning on something that needed it: **stop, name the miss, and offer to run the two passes on what's been built so far.** Catching it yourself one beat earlier is always better than the user catching it after the fact.
