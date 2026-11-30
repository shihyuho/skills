---
name: scope-it
description: "Align on the work once, then run your chosen spec skills through without stopping."
license: MIT
disable-model-invocation: true
---

# scope-it

Settle a piece of work into a spec the next taker can start from, through the user's own spec steps, such as `to-spec` then `to-tickets`. Stop for **alignment** once, before the first step: restate the work in your own words and settle who takes it and how it lands. Alignment answers what each step would otherwise stop to ask, including which part waits for which, so after it the steps run through on their own recommendations, pausing only at the reviews of their written output that the user keeps. Each step's skill defines what it produces, where it goes and when it is done. The run ends when the last step is done; handing the work over or implementing it is the user's next choice.

## Workflow

1. **Orient.** Read the conversation, repository guidance and any Issue the work started from. The invocation may name the steps, who takes the work and how it lands; carry what it names into the alignment as settled. Resolve the steps under [Steps](#steps).
2. **Align.** Present one alignment and wait for the user:
   - the goal, the problem and the decisions already settled, in your own words;
   - who takes the work and how it lands, as [Alignment](#alignment) defines them: what the invocation settled, otherwise one recommendation each with its reason from repository guidance or the work;
   - the steps in order, with any question or save offer [Steps](#steps) calls for, the writes each step's workflow makes, and any starting Issue they build on;
   - each point where a step's workflow waits for the user to review what it wrote, such as a written spec it asks them to read, which the user keeps or hands to you.

   Fold in the user's corrections and present the alignment again until they confirm it. The confirmation settles the alignment and authorizes the writes it lists for this run, and any save the user accepted; until then, nothing is written.
3. **Run the steps.** Invoke each step in order, passing the alignment as settled decisions together with the starting Issue and the previous step's output. Follow the step's own workflow. Where it stops to confirm a proposal or asks a question, answer from the alignment and the conversation, or else take its recommendation and note it for the report. At a review the user kept, give them what the step wrote and wait for their verdict. At a review they handed to you, review it yourself: read what the step wrote against the alignment and the settled decisions, then approve it or have the step revise what is missing or wrong and read the revision again; note the verdict for the report. Stop for the user when a question has neither answer nor recommendation, when the answer would change the goal, who takes the work, how it lands or where the output goes, or before a write the alignment did not list. When a step's own workflow runs the next listed step, that run is the next step's. A step is done when its own completion holds, including an approved review of its current output by whoever the alignment named, and its output reads back, or where its workflow goes on into implementation or handoff.
4. **Report.** List what each step produced, the recommendations taken, and anything unresolved.

## Alignment

Two answers settle how the work will be taken: who takes it, an AFK agent, a local agent or a person, and how it lands, `integration`, where one change lands every part together, or `independent`, where each part lands as its own change. Together they decide how the work is cut into parts and which part waits for which. Under `independent`, parts that separate takers land as separate changes need an order where their edits overlap; under `integration`, one taker reconciles the overlap, and a parent never waits for its own children. Carried into the steps as settled decisions, they let the step that cuts the work set its dependencies, and any readiness markers, to match. When `github-issue-conventions` is available, use its meanings of taker, delivery and readiness.

## Steps

The steps are an ordered list of spec skills, each producing what it defines.

Take the steps the invocation names. Otherwise use the saved steps in `steps.json` in the config directory, `~/.config/shihyuho/skills/scope-it/` unless the user's own instructions name another skill config root; report an unusable root instead of falling back:

```json
{"schema_version":4,"steps":["<skill identity>","<skill identity>"]}
```

With neither, recommend steps at alignment from the installed skills and repository guidance. Resolve each step's exact installed identity before presenting the alignment; a user-invoke skill missing from the catalog may still be installed. Ask about an unavailable or ambiguous step in the alignment rather than substituting another.

Saved steps record the user's consent for later explicit invocations of `scope-it` to invoke them for planning content. They grant no publication, Git or implementation authority; each run's alignment does. When the user picks steps that are not saved, offer in the alignment to save them. Read [preferences.md](references/preferences.md) before saving steps, before migrating preference data, or when the config directory has no `steps.json` and a legacy file exists.

## Resume

After an interruption, read back what each step already produced. Reuse the confirmed alignment while the work it describes is unchanged and continue at the first step that is not done, giving that step what it already wrote, with each item's identity and any review verdict on that version, so it completes what remains, such as a pending review or the remaining writes, instead of repeating what is finished. A changed goal, taker, delivery or destination returns to alignment.

$ARGUMENTS
