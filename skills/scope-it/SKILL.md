---
name: scope-it
description: "Settle the work's scope from wherever it stands, running the route ask-matt suggests and stopping before implementation."
license: MIT
disable-model-invocation: true
---

# scope-it

Close the **gap** between where the work stands in this context and a settled scope, along the route `ask-matt` suggests, and stop there. Building the work lies past a settled scope, so the run ends before any step that builds.

Requires Matt Pocock's skills, `/mattpocock-skills:ask-matt` and the skills its routes name, set up as they require. These are user-invoke skills: one missing from the catalog may still be installed, so resolve it before reporting it missing. When `ask-matt` cannot be resolved, report that and stop; report a route step that cannot be resolved at the route confirmation.

## The gap

A scope is settled when every decision the work needs is made and recorded where whoever takes the work will look. The gap is what still stands between the current context and that: decisions not yet made, and decisions made but not yet recorded. Assume nothing about how far the discussion got; an unsettled decision is part of the gap. What is already recorded counts against it: the Issue the work started from, a spec, tickets, a map, an earlier run's output.

## Workflow

1. **Read the gap.** Read the conversation, repository guidance and what is already recorded about the work, until you can say what is settled, what is not, and what is recorded where. When the gap is empty, say the scope is settled and end the run.
2. **Ask for the route.** Invoke `ask-matt` with the gap, what is already recorded and the decisions the invocation settled, asking which route closes this gap. Keep the route up to the settled scope; the steps after it, which build the work, are the user's next choice.
3. **Confirm the route.** Present it and wait for the user:
   - the gap: what is settled, what is not, and what is already recorded;
   - the decisions the invocation settled;
   - each step by its exact skill name, with the part of the gap it closes, marking any step the route places in a new session.

   Fold in the user's corrections and present the route again until they confirm it. The confirmation authorizes this run to invoke exactly the skills it names; nothing is written before it.
4. **Run the route.** Invoke each step in order, passing the gap, the settled decisions and the previous step's output. Each step runs its own workflow, and its questions and reviews go to the user; its writes follow that workflow. When a step invokes the next step itself, that run is the next step's; a user-invoke skill the confirmation did not name waits for the user's approval. Stop before a step the route places in a new session, and where a step's workflow goes on into building the work.
5. **Report.** What each step wrote and where, what remains of the gap, and where the route continues: the step for a new session, or the settled scope.

$ARGUMENTS
