---
name: project-continuity
description: Maintain durable, resumable project-continuity docs — ROADMAP.md (broad checklists), CURRENT.md (what's in flight), NEXT.md (next chunk), GOTCHAS.md (traps that caused churn), and NICE.md (parked nice-to-haves) — so a project can be picked up again after a lost session or exhausted tokens. Use this skill whenever the user says "continue" or "pick up where we left off", asks to resume/restart a project or hand it off, wants to set up a roadmap or session-handoff docs, wants to track gotchas/churn or a "nice to have" ideas list, or mentions running out of context/tokens mid-task. Trigger it even when the user does not name the specific files, and especially when starting substantial multi-session work — set the docs up before diving in.
---

# Project Continuity

## Why this exists

Long projects outlive a single agent session. Context gets lost, tokens run out, a
different agent (or the same one weeks later) picks up the work. The difference
between "resume in 30 seconds" and "spend an hour re-deriving state" is whether the
project keeps a small set of living documents up to date.

The whole system is designed around one promise: **at any moment, the user can say
"continue" and the next agent knows exactly where things stand.** Everything below
serves that promise.

## The five files

All five live at the project root (or a docs dir if the project already has one —
match existing convention). Each has a distinct job; do not collapse them.

| File | Job | Changes |
|------|-----|---------|
| `ROADMAP.md` | Broad, durable plan — coarse phases with checklists | Rarely |
| `CURRENT.md` | The one thing in flight right now, with checkboxes | Every work chunk |
| `NEXT.md` | The next concrete chunk, short and actionable | Each transition |
| `GOTCHAS.md` | Traps that caused real churn, with the fix | When you burn time |
| `NICE.md` | Parked nice-to-haves and ideas (user's and yours) | Whenever ideas appear |

Templates for each are in `references/file-templates.md`. Read it the first time you
create or restructure these files.

### How they relate

- `ROADMAP.md` is the long view: phases, milestones, the shape of the whole effort.
  Checkboxes are coarse (a phase or a feature), not per-edit.
- `CURRENT.md` is the zoom-in on exactly one item from the roadmap. It answers "what
  am I doing and how far along am I". Its top section is always the current thing;
  finished chunks get moved to an Archive section at the bottom so history survives.
- `NEXT.md` is the single next chunk. Keep it small enough to finish in one sitting
  and concrete enough to start without re-reading everything. Definition-of-done
  matters more than detail here.
- `GOTCHAS.md` is the institutional memory of pain. A gotcha earns its place only if
  it actually cost time. Include symptom, cause, and the concrete fix.
- `NICE.md` is a parking lot, not a backlog. Anything interesting that is off the
  mainline goes here so it stops competing for attention with the current path.
  Both user suggestions and your own "this would be cool" ideas belong here.

## Resuming: what "continue" means

When the user says **"continue"** (or anything equivalent — "pick this back up",
"where were we", "carry on"), read in this order and then act:

1. `CURRENT.md` — find the in-flight item and its checkboxes. This is the source of
   truth for where we are.
2. `NEXT.md` — the concrete next action. If `CURRENT.md` is mid-item, continue it;
   if it's done, promote the top `NEXT.md` item.
3. `ROADMAP.md` — orient the current work within the bigger plan.
4. `GOTCHAS.md` — skim before touching the area; avoid re-stepping on rakes.
5. `NICE.md` — only if relevant; don't get pulled off the mainline.

Then briefly restate the plan in one or two lines and start working. Don't just
report status — continue the work. If the docs are missing or stale, say so and
offer to stand them up before proceeding.

## Keeping the docs current

The value of these docs is entirely in their freshness, so update them as you go,
not at the end:

- **Start a chunk:** set `CURRENT.md` to the new item, mirroring `NEXT.md`.
- **During a chunk:** tick checkboxes as things actually land. If you learn
  something that cost time, jot it in `GOTCHAS.md` immediately.
- **Finish a chunk:** move it to `CURRENT.md`'s archive, promote the next `NEXT.md`
  item, and update `ROADMAP.md` checkboxes if a coarse milestone moved.
- **Any time an idea surfaces** that isn't the mainline: drop it in `NICE.md`. If it
  came from the user, capture it verbatim in spirit even if you rephrase.

Prefer small, frequent edits over a big rewrite at the end. A doc that's 80% accurate
and current beats one that's perfect and stale.

## The tipshare handoff (gotchas only)

`GOTCHAS.md` entries are usually worth sharing to the team's `tipshare` knowledge
base so sibling agents don't hit the same wall. The rule: **share only after the
current turn is fully complete**, never mid-turn. A tip is a claim about a finished,
verified outcome; publishing a half-finished investigation pollutes the store.

When you do share, each gotcha becomes one `share_tip`: a short imperative title,
a one-sentence summary, the symptom as the problem, the fix as the solution, and the
non-obvious side effects as gotchas. Include any working script/config as
`artifact_code`. Never put secrets in a tip. After publishing, tick the
"shared" checkbox on that entry in `GOTCHAS.md` so it isn't posted twice.

If the `tipshare` tools aren't available, leave the boxes unticked and note that
sharing is pending.

## Setting this up on an existing project

If the docs don't exist yet, don't invent history. Read what's actually there
(the `AGENTS.md`/`README`, recent git log, the current task) and write down the
true state. Mark unknowns as unknowns rather than guessing. The first `CURRENT.md`
should describe the setup task itself, and the first `NEXT.md` should be the most
obvious valuable next step.

Also add a short pointer to these docs from `AGENTS.md` (and `CLAUDE.md` if it is
just a pointer to `AGENTS.md`) so a fresh agent discovers the resume ritual without
being told. The pointer should state the "continue" rule explicitly.

## A note on scope

Keep the docs lean enough that a fresh agent can read all five in a couple of
minutes. If `CURRENT.md` starts carrying a month of history, prune the archive.
If `NICE.md` grows large, that's fine — it's a parking lot. If `ROADMAP.md` starts
tracking individual edits, push that detail down into `CURRENT.md`.
