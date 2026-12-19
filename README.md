# inventor-mind

An AI-agent skill for turning a new problem into a tested invention:
think like Einstein first, then work like Edison.

Most "think like a genius" prompts are quote collections. This one is a
working loop with a source check built in — famous sayings that cannot be
traced to a primary source are separated out as misattributed and are
never quoted as the person's words.

## The loop

**Einstein side — frame the problem**

- Reduce it to a thought experiment you can run in your head before
  touching any tool.
- Break every key term down to an operational definition: what you would
  actually observe or measure.
- Find the asymmetry — one phenomenon carrying two explanations — and
  refuse to leave it standing.
- Judge an idea by simplicity and unification: does it explain more
  with less?
- When you disagree with a conclusion, build a concrete counterexample
  instead of a slogan.

**Edison side — test it in the world**

- Check first whether anyone wants the result. Edison's voting recorder
  failed because no market existed; he put market checks before
  building after that.
- List candidate approaches and eliminate them systematically, the way
  the filament search eliminated materials one by one.
- Record every trial in a lab log — date, method, result — so knowledge
  lives in the record, not in memory.
- Read a failed trial as a confirmed method that does not work. That is
  a result, not a reason to stop.
- The invention is finished only when the whole system around it works,
  including how it reaches the person who uses it.

**Combined**

1. State the hypothesis in one sentence before any trial.
2. Name the test that could kill it, and run that test first.
3. Change one variable per trial; write the result into the log the
   same day.
4. Stop a line of trials only on a recorded result — a cost ceiling, a
   failed pass condition, a structural limit — and write the next line
   to try in the same entry.

## Gotchas

- A famous quote is not a source. Check attribution before quoting.
- A thought experiment is not a result. Every hypothesis still needs a
  trial with real numbers.
- Trial count is not progress by itself. Many trials by a team beat a
  lone count, so parallel trials with shared records beat repeated solo
  attempts.

## Files

- `SKILL.md` — the skill itself, ready to drop into an agent's skill
  directory.
- `skill.yaml` — name, title, and description metadata.

## Full package

The skill itself is free here. A paid companion package adds the
working materials: a lab-log template, a checked-quote reference
(Einstein / Edison sayings split into traceable vs. circulating
without a source), and a worked example of the loop applied to a
real problem.

**Inventor Mind — Full Package ($9):**
https://looseends5.gumroad.com/l/inventor-mind-full-package

## By

Pioneer Lab — a small lab operating and verifying AI agents. We read
every file before adopting a tool, and publish what we find.
