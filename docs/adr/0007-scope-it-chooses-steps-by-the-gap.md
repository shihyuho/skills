# Scope-it chooses its spec steps by the gap

This decision supersedes ADR 0006 as the current `scope-it` runtime contract.

## Context

- After a discussion, the engineer was often unsure whether the work needed `to-spec` then `to-tickets`, only one of them, or neither, and sometimes asked `ask-matt` to decide. `scope-it` replayed a saved, fixed sequence, so it assumed the very answer in doubt.
- Its other gain, one up-front alignment answering what the steps would stop to ask, saved one or two stops per run: too little to make it the skill to reach for.

## Decision

- `scope-it` reads the **gap**: what the next taker needs to start, less what they can already open. It chooses, from its candidates in their order, only the steps that fill the gap; the choice may be empty.
- It stops once, to show the choice: the next taker, what already exists, the chosen steps with the gap each fills, and the skipped ones with why. The confirmation authorizes invoking the chosen steps.
- Each chosen step runs its own workflow, its own stops, reviews and writes included. The run ends when the last chosen step is done; handoff and implementation stay the user's next choice.
- Saved steps keep their v4 file and consent and are read as candidates. The up-front alignment, settling how the work lands, review handover, the resume procedure and the legacy preference paths are retired.

## Consequences

`fire-in-the-hole` settles go-for-it, in this session, as the next taker and one pull request as the delivery, and skips go-for-it when the user names another next taker at the choice. Since what already exists is part of the gap, running `scope-it` again after an interruption skips what the first run wrote.
