# moonshot

Hand the agent four moonshots for the codebase (100x faster, half the code, every fixed bug as a property test, every implicit invariant proven or refuted), then retro the run for harness changes that let future agents meet them. Unlike a scoped task, it states each goal at its literal scale, word for word, leaves the approach and the measure of success to the agent, and turns what the run learned into changes for the agents that come after.

## When to use

- You want the agent to aim far past an incremental improvement to the codebase.
- You want the repo's harness, not just today's code, to carry those goals forward.

This skill must be invoked explicitly.

## Before you start

`retro` from [mattpocock/skills](https://github.com/mattpocock/skills) must be installed in the same agent; the run ends by invoking it, and without it reports it missing in place of the retro.

## Getting started

```text
/moonshot
```

In Codex, use `$moonshot`. Text after the command reaches the agent alongside the four goals, so you can name the one goal or the part of the codebase you mean.

## It's working if

- The agent takes on each goal at its stated scale (100x, half, every, all) rather than a smaller restatement of it.
- The run ends with a retro whose recommendations aim at the four goals: checks, docs or pointers that would steer the next agent's code toward them.

## Limitations

- It states the goals and nothing else: no plan, no measure, no stopping point. How far a run gets, and how it shows it, is up to the agent.
- "Without breaking anything" is only as strong as the tests and checks the codebase already has.
- The retro recommends harness changes; applying them is yours.
