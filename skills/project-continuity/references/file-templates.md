# File templates

Starting points for the five continuity docs. Adapt headings to the project, but keep
the intent of each file intact. Delete the italic guidance once the files are real.

---

## ROADMAP.md

```markdown
# ROADMAP.md — <Project>

Broad, durable plan. Coarse-grained phases with checklists. `CURRENT.md` holds the
in-flight detail; this file is the long view.

## Phase 0 — Bootstrap
- [x] ...
- [ ] ...

## Phase 1 — <Name>
- [ ] ...

## Continuity Workflow
- [x] Adopt ROADMAP/CURRENT/NEXT/GOTCHAS/NICE docs
```

Guidance:
- Phase-level or feature-level checkboxes only. If it takes more than a line, it
  belongs in `CURRENT.md`.
- Rarely edited. When a milestone truly completes, tick it.

---

## CURRENT.md

```markdown
# CURRENT.md — What we are working on RIGHT NOW

> Resume rule: if you are told to **"continue"**, read this file first, then `NEXT.md`.
> Keep the top section current; move finished items to the archive at the bottom.

## In flight: <one-line goal>

**Goal:** <what done looks like>

- [ ] step
- [ ] step

**Blockers:** <none / ...>

**Next action if resuming:** <the very next thing to do>

---

## Archive (completed work — newest first)

### <Chunk name>
- [x] ...
```

Guidance:
- Exactly one "In flight" section. It mirrors the top of `NEXT.md` while being worked.
- "Next action if resuming" is the single most valuable line in the whole system —
  make it concrete and unambiguous.
- Prune the archive when it gets stale.

---

## NEXT.md

```markdown
# NEXT.md — The next chunk of work

> The single, concrete thing to pick up next. Keep it short and actionable.
> When you finish it, move it to `CURRENT.md` archive and promote the next item here.

## 1. <Chunk title>
<one paragraph of context: why, and what "done" means>

- [ ] concrete step
- [ ] concrete step

**Definition of done:** <observable result>

## 2. <Next chunk (can be rough)>
- [ ] ...
```

Guidance:
- The top item should be finishable in one sitting.
- Include a definition-of-done so the next agent knows when to stop.
- Lower items can be rougher; they're just queued.

---

## GOTCHAS.md

```markdown
# GOTCHAS.md — Traps that cost us churn

> Log anything that burned time so a future session (or agent) skips it.
> **Also share to tipshare** — but only after the current turn is fully complete,
> so the tip reflects a finished, verified outcome. Tick the "shared" box then.

## <Short imperative title>
- **Symptom:** <what you observed>
- **Cause:** <why it happened>
- **Fix / workaround:** <the concrete fix, command, or config>
- **tipshare:** [ ] not yet shared
```

Guidance:
- One heading per trap. Symptom/Cause/Fix is the useful shape.
- Only log things that genuinely cost time — this is not a general tips file.
- Never put secrets in an entry.
- The tipshare box flips to `[x] shared <date>` only after the turn completes and the
  tip is actually published.

---

## NICE.md

```markdown
# NICE.md — Nice-to-haves, ideas, and tangents

> Anything outside the mainline that we might want later. User suggestions and agent
> brainstorms both live here. Nothing here blocks the current path — it's a parking lot.

## Gameplay
- idea

## Feel & polish
- idea

## Tech & meta
- idea
```

Guidance:
- Park anything off-mainline here, including the user's casual "wouldn't it be cool
  if..." remarks. Capturing these is a feature, not a distraction.
- Group loosely by theme; don't over-organize.
- Never delete user-suggested ideas without asking.
