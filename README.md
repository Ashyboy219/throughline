# Throughline

A **Claude skill** that turns Claude into an expert college essay partner, specialized in the work that actually remains once a personal statement is locked: the eight to fifteen **supplements** — why this major, why us, community, activity expansions — plus drafting, rebuilding, and honest review of any application essay.

It works backward from what a tired admissions officer actually experiences when reading, and forward from the one specific person writing.

## Modes

- **Supplement** — the default. Researches the school for real, then welds verified institutional specifics to your actual work
- **Brainstorm** — surface a genuinely original topic, not the first cliché one
- **Draft** — write a full essay from your real material
- **Revise** — rebuild a weak draft without erasing your voice
- **Review** — an honest, specific read like a seasoned admissions reader would give

There is no slash command. It engages when you're doing real essay work and stays out of the way otherwise.

### What makes it different from a one-shot generator

- **A persistent student file.** It builds `student-file.md` in your working folder from an interview, not a questionnaire: your real material, a voice profile, what your personal statement already covers, and per-school research. Every later session is better because that file exists. This is the thing a great counselor has and a fresh chat doesn't — memory of you.
- **Real per-school research, never recall.** Faculty, labs, program structure, and building culture get searched and verified rather than remembered. A wrong professor name proves you didn't look.
- **A review council, not one voice.** A panel of differentiated readers — admissions officer, craft editor, peer, skeptic, contrarian — each reading only the essay, then surfacing where they agree and where they split. Blind, independent reads recover the fresh eyes a model loses the moment it starts helping you.
- **An iterative process.** Biggest things before smallest, structure before sentences, across a descent of drafts.
- **It builds from your real material.** Everything grows out of your actual life and voice, never invented biography, which is also what keeps an essay from reading as generic.

## What's in this repo

```
throughline-v1/
├── SKILL.md                          # the skill definition Claude reads
└── references/
    ├── supplements.md                # the connection move, per-school research, 250-word craft
    ├── intake.md                     # how to build and maintain the student file
    ├── admissions-psychology.md      # how officers actually read
    ├── craft.md                      # voice, structure, openings, endings
    ├── originality-engine.md         # anti-cliché / anti-generic protocol
    ├── failure-modes.md              # tired essay types + machine prose patterns
    ├── review-council.md             # the multi-reader council + blind cold-read
    ├── revision-process.md           # global-before-local, the draft descent
    ├── review-rubric.md              # the seasoned-reader rubric
    └── exemplars.md                  # using real published essays for calibration

throughline-v1.skill                  # the same package, pre-zipped for upload
```

## Setup

### Upload (Cowork, claude.ai)

Upload `throughline-v1.skill` as a skill, then work in a folder. The skill creates and maintains `student-file.md` there, so keep the same folder across sessions — that file is the whole point.

Once you have a student file, [`INIT.md`](INIT.md) has a master prompt to paste at the start of each session. It loads the file, restates the rules that must survive, and makes the model report the outstanding work before it starts drafting.

To rebuild the package after editing:

```bash
rm -f throughline-v1.skill && zip -rq throughline-v1.skill throughline-v1 -x ".*" -x "**/.DS_Store"
```

### Point a workspace at a folder

If your client asks for a project or folder rather than a skill file, upload
`throughline-v1/` (and `student-file.md`, once you have one) into the session's folder and paste the
prompt from [`INIT.md`](INIT.md). The model reads `SKILL.md` and follows it from
there, opening `references/` as the work calls for them.

Nothing is registered and nothing is installed. That is deliberate. The harness
is a set of instructions you hand the model for a session, not a command you
trigger, so it adapts to whatever the essay work actually is.

### Claude Code

Same as above: keep `throughline-v1/` (and `student-file.md`, once it exists) in the working
directory and paste the [`INIT.md`](INIT.md) prompt. Subagents are available here, so
the review council runs as genuinely blind independent readers rather than
sequential role-play.

You *can* install it to `~/.claude/skills/` instead, but that registers it as a
triggered skill with a slash command, which is a different tool from the one this
is trying to be. It then waits to be invoked rather than staying in the room.

## Usage

Just describe the work:

```
Wisconsin supplement, 250 words: "Briefly discuss your reasons for choosing your
major and your interest in studying at this campus location." [paste your draft]
```
```
I need to write the Why Michigan supplement, 300 words. Research it first.
```
```
Read this honestly, it's my Common App essay. [paste]
```

First substantial session, it'll run an intake to build your student file. That takes a while and is worth it.

## Note

`student-file.md` and `drafts/` are gitignored. Your material stays local.

## License

Open source — use it, fork it, adapt it.
