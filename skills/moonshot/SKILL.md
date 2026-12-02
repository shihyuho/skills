---
name: moonshot
description: "Hand the agent four moonshots for the codebase (100x faster, half the code, every fixed bug as a property test, every implicit invariant proven or refuted), then retro the run for harness changes that let future agents meet them."
license: MIT
disable-model-invocation: true
---

# moonshot

- make this 100x faster
- delete half the codebase without breaking anything
- turn every bug we've ever fixed into a property test
- find all implicit invariants, formally prove them or find counterexamples

Finally, invoke `retro` on this session, focused on how this repo's harness should change so the code future agents write meets these goals from the start. When `retro` can't be loaded, report it missing.
