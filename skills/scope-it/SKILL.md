---
name: scope-it
description: "Choose which of your spec skills the discussed work still needs, possibly none, and run them one by one."
license: MIT
disable-model-invocation: true
---

# scope-it

After a discussion, close the **gap** between what is already written about the work and what its next taker needs to start, by running only the spec steps that fill it. A candidate step fills the gap when the next taker needs its output and nothing they can already open provides it; the other candidates are skipped, and when nothing is missing, no step runs.

## The gap

The gap is what the next taker needs to start, less what they can already open.

- **The next taker** is who takes the work next (this session, another session or agent, or a person) and how they take it: in one go, or as separate parts. Take both from the invocation when it names them; otherwise infer them from the work, the conversation and repository guidance.
- **What they need** follows from how they take it. Without this conversation, they need its decisions written where they will look. Taking the work as separate parts, they need the parts written with which part waits for which. When the next taker is a skill, what its own workflow takes in counts too: read its `SKILL.md`.
- **What they can already open** is what is written about this work where they will look: the Issue it started from, a spec, tickets, a design document, an earlier run's output.

## Workflow

1. **Read the gap.** Read the conversation, repository guidance and any Issue the work started from, until you can name the next taker and how they take the work, what they need, and what they can already open.
2. **Choose the steps.** Resolve the candidates under [Candidates](#candidates) and read each one's `SKILL.md` for what it takes in and what it writes. Choose, in candidate order, those whose output fills the gap. Present the choice and wait for the user:
   - the next taker, how they take the work, and what they can already open;
   - each chosen step with the part of the gap it fills;
   - each skipped candidate, and whether its output already exists or the next taker does not need it.

   Fold in the user's corrections and present the choice again until they confirm it. The confirmation authorizes this run to invoke the chosen steps; nothing is written before it.
3. **Run the steps.** Invoke each chosen step in order, passing the decisions the invocation and the choice settled, the next taker, what they can already open and the previous step's output. Each step runs its own workflow, and its questions and reviews go to the user; its writes follow that workflow. When a step invokes the next chosen step itself, that run is the next step's. A step whose workflow goes on into implementation or handoff ends there, leaving that to the user.
4. **Report.** What each step wrote and where, and anything a step left unfinished; with no step chosen, what the next taker starts from.

## Candidates

Candidates are the spec skills a run chooses its steps from, listed in the order they run.

Take the candidates the invocation names. Otherwise read the saved candidates from `steps.json` in the config directory, `~/.config/shihyuho/skills/scope-it/` unless the user's own instructions name another skill config root; report an unusable root instead of falling back:

```json
{"schema_version":4,"steps":["<skill identity>","<skill identity>"]}
```

With neither, recommend candidates from the installed skills when presenting the choice. Resolve each candidate's exact installed identity first; a user-invoke skill missing from the catalog may still be installed. Ask about an unavailable or ambiguous candidate in the choice instead of substituting another.

Saved candidates record the user's consent for later explicit invocations of `scope-it` to invoke them for planning content. When the user picks candidates that are not saved, offer to save them. Save only after the user approves the exact list and the consent it records: reread the file and keep its other fields, write it, and read it back.

$ARGUMENTS
