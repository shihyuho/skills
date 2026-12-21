# Scope-it aligns once and runs interchangeable spec steps

> Superseded by [ADR 0007](0007-scope-it-settles-scope-along-ask-matts-route.md).

This decision supersedes ADR 0005 as the current `scope-it` runtime contract. Decided in [shihyuho/skills#60](https://github.com/shihyuho/skills/issues/60).

## Context

- Engineers settle scope differently: `to-spec` followed by `to-tickets`, one large Issue, several independent Issues that each land on `main`, or spec and plan files in the repository. The fixed Scope and Tickets roles, the parent-and-children placement and the Ticket Map all assumed the `to-tickets` shape.
- The work is not always handed to an AFK agent; sometimes a local agent implements it. A fixed `to-afk-agent` handoff made every run end in AFK preparation, and most of the skill's references and evals described the handoff's own Carry, worktree and cleanup behavior.
- Calling the spec skills one by one stops at each of them for confirmation. How the work will be taken and delivered decides the blocking relations between Issues, yet nothing asked it before Tickets were cut.
- The ready-marker deferral no longer matched `to-afk-agent`, which leaves readiness markers as found and dispatches through its own labels.

## Decision

- `scope-it` stops once, at the start: it restates the goal, the problem and the settled decisions in its own words, asks who takes the work and how it lands, and lists the steps and destinations it will run. The user's confirmation authorizes this run's writes.
- The spec steps are an interchangeable ordered list, saved as a preference or named in the invocation. Each step receives the alignment and the previous step's output, and runs on its own recommendations, stopping only for a decision the user has to make or at a review of its written output that the user kept at alignment. Each step's skill defines what it produces, where it goes and when it is done, whether Issues on a tracker or files in the repository.
- A step is done at its own completion, or where its workflow goes on into implementation or handoff; the run ends when the last step is done. Handoff, dispatch and implementation are the user's next choice.
- `--publish`, the `to-afk-agent` handoff, landing obligations, the Ticket Map, placement rules and the ready-marker deferral are retired. Preferences move to the canonical config root from `docs/skill-user-data.md`.

## Consequences

`scope-it` no longer changes when `to-afk-agent` does. `fire-in-the-hole` invokes `scope-it` without `--publish`, settling a local agent and `integration` because `go-for-it` lands the spec as one pull request, and skips `go-for-it` when the user chooses another delivery at alignment. Existing Ticket Maps on published parents stay as ordinary comments.
