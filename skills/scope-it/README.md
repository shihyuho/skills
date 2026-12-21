# scope-it

After a discussion, choose which of your spec skills the work still needs, possibly none, and run them one by one. Unlike running the same `to-spec` then `to-tickets` sequence every time, it skips any step whose output already exists or that the next taker does not need, so a spec is not written twice and a change you are about to build yourself gets no paperwork.

## When to use

- You have finished discussing a piece of work and are not sure whether it needs a spec, tickets, both or nothing before someone builds it.
- You keep a set of spec skills and want only the ones this work needs, run in their usual order.

This skill must be invoked explicitly. Use `ask-matt` instead when the question is which flow fits your situation at all, because `scope-it` starts once the discussion is done.

## Before you start

Install the spec skills you want it to choose from, set up as they require; Matt Pocock's `to-spec` and `to-tickets`, for example, need their tracker configured. Candidates you choose to remember are saved in `~/.config/shihyuho/skills/scope-it/steps.json`. To install this skill on its own:

```bash
npx skills add shihyuho/skills --skill scope-it -g
```

## Getting started

```text
$scope-it
```

### Options

Add these to the invocation in plain words; anything you leave out is inferred or recommended at the choice.

| Option | Example | Without it |
| --- | --- | --- |
| Candidates for this run | `$scope-it from to-spec, to-tickets` | Your saved candidates, or a recommendation it offers to remember |
| Who takes the work next, and how | `an AFK agent takes each part` | Inferred from the work, the conversation and repository guidance |

## The gap

The gap is what the next taker needs to start, less what they can already open. Who takes the work next decides what they need: another session, agent or person needs the decisions written down, and work taken in separate parts needs the parts and their order. What they can already open is anything written about the work where they will look, such as the Issue it started from or an earlier run's spec.

Before running anything it shows you the choice: the next taker and how they take the work, what already exists, the steps it picked with the gap each fills, and the ones it skipped and why. Once you confirm, each step runs as it does on its own, stopping where it normally stops, such as `to-spec` checking its testing seams with you.

With Matt Pocock's skills as candidates, the choice usually falls out like this:

| Situation | Steps |
| --- | --- |
| No spec yet, and the work splits into parts with blocking edges | `to-spec`, then `to-tickets` |
| No spec yet, and one taker builds it in a single pass elsewhere | `to-spec` |
| A spec already exists, such as an Issue or a design document, and the work splits into parts | `to-tickets` |
| A small change you build right now in this session | none |

Any spec skills can be candidates, such as [Superpowers](https://github.com/obra/superpowers)' `brainstorming` and `writing-plans`, or [Addy Osmani](https://github.com/addyosmani/agent-skills)'s `spec-driven-development` and `planning-and-task-breakdown`. It reads what each one takes in and writes to judge whether it fills the gap.

## It's working if

- The choice names who takes the work next and what already exists, and every skipped candidate has a reason you agree with.
- When a spec already exists, it goes straight to tickets, or to nothing, without writing a second spec.
- For a small change you are about to build, it writes nothing and says what to start from.
- Each step stops where it normally stops, and what it writes matches what that skill writes when you run it on its own.
- Running it again after an interruption skips what the first run already wrote.
- Nothing is implemented or handed off when the run ends.

## Common questions

**Why does it stop at each step's own questions now?**
Choosing the steps replaced the single up-front alignment that answered them for you. Each step now runs as it does on its own, and the only stop `scope-it` adds is the choice.

**Where did "who takes it and how it lands" go?**
Who takes the work next is part of the choice; it is inferred, or named in the invocation. How it lands, such as one pull request for everything, is no longer asked; name it in the invocation and it reaches the steps as a settled decision, or answer it when `to-tickets` asks about blocking edges.

**Where are my saved steps?**
Still in `~/.config/shihyuho/skills/scope-it/steps.json`, now read as the candidates a run chooses from. Files from earlier versions under `~/.config/softleader/agent-skills/` are no longer read; copy their skills into the new file.

## Limitations

- It does not write the spec itself; its content and form come from the steps it runs.
- It judges what exists from what it can read; a spec it cannot reach counts as missing unless you point it out at the choice.
- It stops once the chosen steps are done: no handoff, dispatch or implementation.
