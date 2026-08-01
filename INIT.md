# Master init prompt

Start every session by uploading two things into the working folder:

1. `throughline-v1.skill` (the skill)
2. `student-file.md` (your material — never committed, keep your own copy)

Then paste the block below as your first message. It carries no biography of its own; everything personal lives in the student file, which is the point.

---

```
Before responding, read student-file.md in this folder in full, then use the
throughline skill for everything that follows.

That file is the source of truth about me: my voice profile, my open research
questions, my projects, what my personal statement already covers, the hard
style rules, and the per-school research already verified. Do not re-interview
me on anything already in it, and do not restate it back to me at length.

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

When you've read the file, reply with only:
1. The essays currently outstanding, from the ledger.
2. Any open decision in the file waiting on me.
3. One question, if something you need is genuinely missing.

Then stop and wait. Don't start drafting until I say what we're working on.
```

---

## Keeping it warm

The file is worth more every session, but only if it's maintained. At the end of a
session, ask the model to update `student-file.md`: append a ledger row for any
finished essay, store any new school research with the date, and write down anything
you said in passing that turned out to be better material than what's already there.
Then save the updated file over your local copy.
