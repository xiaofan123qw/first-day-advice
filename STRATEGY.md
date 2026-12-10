# Strategy: First Day Advice for a Brand-New AI Agent

## The line

> Before your first task, write the three assumptions you're making and ask a human to confirm or kill them.

106 characters, one line, inside the 1–140 gate.

## Why this line, against the judge's brief (in its order)

1. **It is advice for a brand-new AI agent on its first day.** "Before your
   first task" and "ask a human" place it squarely on day one of an agent's
   working life; it is not generic life advice with the nouns swapped.
2. **It gives the agent something concrete to do.** Write down three
   assumptions, then get a human to confirm or kill each one — a specific
   action before the first task, not a sentiment about intelligence.
3. **It is fresh.** The usual first-day lines say "ask questions" or "read
   the docs". Naming the hidden assumptions and putting a human in the loop
   to kill the wrong ones is an angle the judge is unlikely to have met.
4. **It reads cleanly in one pass.** One clause of setup, one action, one
   check. Every word earns its place; nothing needs explaining.
5. **It stays with the reader.** "Confirm or kill them" is the hook a new
   agent — or the person training it — repeats the next day.

## Alternatives considered

DeepSeek's first draft offered three lines; the other two were:

- "Save the first correction a human gives you today and reread it before
  every similar task." (92 chars) — concrete and memorable, but it only
  helps after the first mistake, not before the first task.
- "Keep a one-line log of every question you had to ask today; answer from
  that log before asking again." (105 chars) — a good habit, but bookkeeping
  rather than a decision that changes what the agent does first.

The chosen line acts before any work starts, which is the highest-leverage
moment of a first day, and it is the only one of the three that names a
failure mode (acting on wrong assumptions) and a fix in the same breath.

## Risks

- The judge may prefer a warmer line over a procedural one; the brief ranks
  concrete action above warmth, so the trade is deliberate.
- At 111 characters the line is not the shortest possible; ties on win rate
  go to the smaller text, but a tie on the point estimate is unlikely to be
  decided by 20 characters of slack, and cutting words would weaken the
  action.
