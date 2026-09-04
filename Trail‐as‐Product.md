# Trail-as-Product

For small, one-shot asks, just do the work and explain it in chat — this
skill is overhead you don't need. Reach for it when the work is substantial
enough that a future reader (a teammate, a later session, or you next
week) would benefit from seeing the actual plan, what was tried, what was
verified, and what was concluded — not just a final summary.

## The core idea

Most agentic work narrates itself in chat and leaves no durable record of
*how* a conclusion was reached — only the final answer. Trail-as-Product
treats the record itself as a product: a small set of structured,
schema-conformant files, written incrementally as the work actually
happens, that together let anyone reconstruct the reasoning later without
re-reading a chat transcript.

Concretely, that means four phases, each its own append-only log:

1. **Plan** — the goal, the ordered steps intended, what "done" will mean
   (success criteria), and what's explicitly out of scope.
2. **Make** — one entry per real step actually taken, recording what was
   done and the outcome (not a restatement of the plan — what actually
   happened, including failed attempts).
3. **Check** — an evaluation of the Make entries against the Plan's
   success criteria, with real evidence per criterion, ending in a verdict.
4. **Reflect** — a closing note: what was learned, a disposition (done /
   blocked / superseded / informational), and optionally a next-step seed
   for follow-up work — then the trail is sealed (immutable from here on).

## The declared schema

Every line in every phase log is an instance of one schema — never
hand-typed prose that drifts in shape from entry to entry. A minimal,
portable version:

```json
{
  "type": "object",
  "required": ["ts", "phase", "seq"],
  "properties": {
    "ts": { "type": "string", "format": "date-time" },
    "phase": { "type": "string", "enum": ["plan", "make", "check", "reflect"] },
    "seq": { "type": "integer", "minimum": 1 },
    "goal": { "type": "string" },
    "steps": { "type": "array" },
    "success_criteria": { "type": "array", "items": { "type": "string" } },
    "out_of_scope": { "type": "array", "items": { "type": "string" } },
    "action": { "type": "string" },
    "result": { "type": "string", "enum": ["ok", "failed", "skipped"] },
    "criteria": { "type": "array" },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "content": { "description": "free-form narrative, mainly for Reflect" },
    "disposition": { "type": "string", "enum": ["done", "blocked", "superseded", "informational"] },
    "next_seed": { "type": ["object", "null"] }
  }
}
```

If the project already has its own trail/audit-log convention and schema
(some repos do — check for one before inventing a parallel one), use that
instead of this generic shape. This schema is the fallback for projects
that don't have one yet, not a mandate to replace an existing convention.

## Where the files live

Default to a `.trails/<short-id>/` directory at the project root, one file
per phase (`plan.jsonl`, `make.jsonl`, `check.jsonl`, `reflect.jsonl`) plus
a small `manifest.json` (or `disposition.json`) recording open/sealed
state. Adapt the location and exact filenames to fit the project's own
conventions when one already exists — the four-phase, schema-conformant
discipline is the part that matters, not the specific folder name.

## The procedure

1. **Log incrementally, not as an end-of-work dump.** Write each phase's
   entries as that work actually happens — a Make entry right after the
   step it describes, not four files authored in one pass at the end from
   memory. Narrating in chat and writing the trail last defeats the point:
   the trail should be closer to primary evidence than to a summary.
2. **One phase, one entry per real event.** Don't collapse a multi-attempt
   step into a single tidied-up Make entry — log the failed attempt and
   the corrected retry as two entries. The trail is more useful messy and
   honest than clean and reconstructed.
3. **Check against the Plan's own criteria**, not against a vague sense
   that things went fine. If the Plan didn't state a criterion, a Check
   entry doesn't get to invent one after the fact — note it as a follow-up
   instead.
4. **Reflect closes the loop.** State what was actually learned (not a
   restatement of the Check verdict), pick a disposition, and only then
   seal — no phase file gets appended to after sealing. A mistake found
   later gets a *new* trail referencing the old one, never an edit to
   sealed history.
5. **A sealed trail with no matching commit (or equivalent durable save)
   is a broken handoff.** If the work involves a repo, commit alongside
   sealing, citing the trail's id in the commit message, so the two stay
   linked for whoever reads history later.

## What this skill is not

It's not a replacement for talking to the user — keep explaining what's
happening in chat as normal; the trail is an *additional*, durable record,
not a substitute for conversational clarity. And it's not for trivial
asks: a one-line fix or a quick lookup doesn't need a four-phase log.