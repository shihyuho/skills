# Scope-it runs the route without a confirmation

This decision amends ADR 0007, replacing its route confirmation; the rest of ADR 0007 stands.

## Context

In the first run on real work, the route confirmation was answered `ok` unchanged, for the same route the session had proposed two minutes earlier. Each step on the route then stopped on its own before publishing: `to-spec` at its seams, `to-tickets` at its breakdown. The confirmation guarded no write.

It was also what made the route's user-invoke skills count as named for the run. `ask-matt`'s own instructions already name every skill on its routes, so the route's steps are named by a workflow the run executes, not only by a model's recommendation.

## Decision

- `scope-it` announces the gap and the route, each step by its exact skill name, and goes on to the first step without waiting. A correction from the user at any point redirects the route.
- A user-invoke route step the host refuses, or one missing from the catalog, loads through `resolving-user-invoke-skills` or the host's equivalent. A user-invoke skill that `ask-matt`'s instructions do not name, whether the route suggests it or a step invokes it, still waits for the user.

## Consequences

The only stops in a run are the steps' own. Writes stay behind each step's own check.
