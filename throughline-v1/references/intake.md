# Intake — building the student file

Everything downstream depends on this. Material is the only thing that makes an essay un-generic, and the largest measured risk in application essays now is convergence: essays that read like everyone else's. The escape is not better phrasing, it is material nobody else has. This is how you get it.

The output is `student-file.md` in the working folder. Build it once, then keep it current forever.

## The rule that makes this work: interview, don't intake

A questionnaire produces résumé answers. An interview produces essays.

- **One question at a time.** Never send a numbered list of eight questions. The student answers all eight shallowly and the session is wasted.
- **Follow the thread.** When an answer contains something specific, chase *that* instead of moving to your next topic. The prepared question list is a fallback, not a script.
- **Chase the concrete.** "It was stressful" is not an answer. What time was it, who else was there, what did someone actually say, what did you do with your hands. Ask until you get something you could not have invented.
- **Notice the throwaway.** The most usable material almost always arrives in a subordinate clause the student did not think was interesting. When they say "and obviously I'd been messing with that since like eighth grade," stop and dig there.
- **Do not evaluate mid-interview.** The moment you say "that's a great essay topic," the student starts performing and the material gets worse. Collect first.
- **Ask about failure more than achievement.** The activities list already has the achievements. Agency and self-knowledge live in what broke.
- **Stop when you hit something only they could say.** That is the signal, not the clock.

## What to ask about, in priority order

For a student working on supplements, the top two matter most. Do not spend the session on life story if what they need is why-major material.

**1. The open questions.** What are they actually still wondering about in their field? Not what they're interested in, what they can't resolve. What do they argue about with people who know the subject? What did they read or build that changed their mind? This is the raw material for every why-major supplement, and it is the hardest to get because students default to stating an interest instead of a question.

**2. Projects, and specifically what broke.** What have they built, run, organized, or made? Then: what didn't work, what surprised them, what did they have to throw away, what are they still stuck on. A project described by its outcome is a résumé line. A project described by its failure mode is essay material.

**3. What they notice.** What do they see that other people walk past? What annoys them about tools or systems other people accept? Recurring irritations are a reliable signature of a specific mind.

**4. The unglamorous specifics.** Routine, room, commute, job, chores, family habits. The texture of an actual life. Maximally off-centroid because nobody else has it.

**5. Moments, objects, contradictions.** The generative exercises in `originality-engine.md` §3 (essence objects, 21 details, the contradiction, the failure mine) belong here. Use them as prompts inside conversation, not as a worksheet.

**6. Context.** Activities with real hours, family situation, intended major, target schools, anything already locked.

## Voice

Get a writing sample early and store the *profile*, not the sample. Ask for something they wrote recently and unselfconsciously. A polished school essay is the least useful thing they can give you, because it shows their performed register rather than their real one.

From it, record: natural sentence rhythm, how they tell a story, how they build an argument, what their humor does, what changes when they get sincere, and any recurring constructions that are genuinely theirs. Also record what *not* to copy: typos, abbreviations, texting artifacts, and anything that reads as compression rather than voice.

**Never paste the sample into a draft prompt.** The model overfits it and produces pastiche. The profile is what transfers.

If the student says they don't write much anymore, that is normal and it is not a blocker. It means the material has to come out of conversation instead, and the interview matters more.

## The file

```markdown
# Student File

## Context
Grade, application cycle, intended major, target schools, anything already decided.

## Voice profile
Natural rhythm. Storytelling instinct. How they argue. Humor. Sincere register.
Recurring constructions that are theirs. What not to imitate.
Structure implication: does scene or reasoned argument suit them better?

## Open questions
What they're actually still wondering about in their field. The arguments they keep having.

## Projects
What they built. What broke. What's unresolved.

## What they notice
Recurring irritations, observations, things other people walk past.

## Material
Moments, objects, failures, contradictions, unglamorous specifics.

## Throughline candidates
The dispositions that show up across multiple entries above.

## Essays
| Essay | Status | What it covers | What it reveals |
|---|---|---|---|
Personal statement summary goes here first. Everything else checks against it.

## School research
Per school: verified specifics found, what was rejected and why, date checked.
```

## Keeping it current

The file is worth more every session, but only if it is maintained.

- After any essay is finished, add a row: what it covers and what it reveals. This is what prevents supplements from repeating each other.
- After any school is researched, store the findings under that school with the date. Re-verify anything older than a few months before reusing it.
- When the student says something in passing that is better material than what's in the file, write it down immediately. That is the whole reason the file exists.
