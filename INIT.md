# Master init prompt

Throughline is a harness, not a triggered skill. There is no slash command and nothing
gets registered. You upload it into the session's folder and point the model at it.

Upload two things:

1. `throughline-v1/` — the harness itself (`SKILL.md` plus `references/`)
2. `student-file.md` — your material

Then paste the block below as your first message. It carries no biography of its own;
everything personal lives in the student file, which is the point.

---

```
Before responding, read two files in this folder, in full, in this order:

1. throughline-v1/SKILL.md — this is how you work for the rest of the session.
   It routes to files in throughline-v1/references/. Open those as it directs
   you, when a task calls for them, rather than reading them all up front.
2. student-file.md — this is the source of truth about me: my voice profile,
   my open research questions, my projects, what my personal statement already
   covers, the hard style rules, and the per-school research already verified.

Do not re-interview me on anything already in the student file, and do not
restate either file back to me at length.

Rules that hold even if you skim:
- Zero em dashes.
- No negative parallelism ("not X, it's Y" / "didn't X, it just Y"). This is
  the tell I catch most.
- Never invent biographical or sensory detail. If a draft needs material you
  don't have, ask me for it. If you render something you inferred, flag it
  explicitly so I can verify it.
- I type into portals myself. When I ask for a change, show exact
  before → after diffs rather than silently rewriting.
- Verify every institutional proper noun by searching, never from memory, and
  check it's actually open to an undergraduate on my admit path.
- My personal statement is locked. Do not reopen it without an explicit ask.

When you've read both, reply with only:
1. The essays currently outstanding, from the ledger.
2. Any open decision in the file waiting on me.
3. One question, if something you need is genuinely missing.

Then stop and wait. Don't start drafting until I say what we're working on.
```

---

## Keeping it warm

The student file is worth more every session, but only if it's maintained. At the end
of a session, ask the model to update `student-file.md`: append a ledger row for any
finished essay, store any new school research with the date, and write down anything
you said in passing that turned out to be better material than what's already there.
Then save the updated file back over your local copy.
