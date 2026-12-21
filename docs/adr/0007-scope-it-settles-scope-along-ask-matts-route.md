# Scope-it settles scope along ask-matt's route

> Amended by [ADR 0008](0008-scope-it-runs-the-route-without-confirmation.md): the route runs without a confirmation.

This decision supersedes ADR 0006 as the current `scope-it` runtime contract.

## Context

- After or during a discussion, the engineer was often unsure whether the work needed `to-spec` then `to-tickets`, only one of them, neither, or something before them such as a prototype or `wayfinder`, and asked `ask-matt` to decide. `scope-it` replayed a saved, fixed sequence of spec steps, so it assumed the very answer in doubt.
- Its other gain, one up-front alignment answering what the steps would stop to ask, saved one or two stops per run: too little to make it the skill to reach for.
- `ask-matt` already maps Matt Pocock's skills into routes, but as a router it only recommends: it runs nothing and has no point where a route stops.

## Decision

- `scope-it` closes the **gap** between where the work stands in the context and a settled scope: every decision the work needs made and recorded where whoever takes it will look. It assumes nothing about how far the discussion got.
- `ask-matt` suggests the route. `scope-it` keeps the route up to the settled scope and shows the gap and each step by its exact skill name; the user's confirmation authorizes invoking exactly those skills. No skill is listed as allowed or excluded in `scope-it` itself.
- Each step runs its own workflow, its own stops, reviews and writes included. The run stops before a step the route places in a new session, and before anything that builds the work; implementation stays the user's next choice.
- Candidates and saved steps, interchangeable non-Matt spec skills, the up-front alignment, settling how the work lands, review handover, the resume procedure and the legacy preference paths are retired.

## Consequences

`scope-it` now depends on Matt Pocock's skills. `fire-in-the-hole`, which chained `scope-it` with `go-for-it`, is removed. Since what is already recorded counts against the gap, running `scope-it` again after an interruption or a new session goes on from what the earlier run wrote.
