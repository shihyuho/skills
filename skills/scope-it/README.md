# scope-it

Settle a piece of work into a spec the next taker can start from: align with you once, then run your own spec skills through without stopping. Unlike calling `to-spec` and `to-tickets` one by one, each of which stops to confirm, it asks once, up front, for what the steps would otherwise stop to ask, and that alignment also settles who takes the work and how it lands, so the parts wait on one another the way the work will actually be delivered.

```mermaid
flowchart LR
    A["Alignment<br/>restate · who takes it · how it lands"] --> S1["Step 1<br/>e.g. to-spec"]
    S1 --> S2["Step 2<br/>e.g. to-tickets"]
    S2 --> O["The spec<br/>as the steps produce it"]
    O -.-> N["Your next choice<br/>to-afk-agent · go-for-it · by hand"]
```

The run stops for you at alignment, and later only at a step's review of its written output that you chose to keep; the dotted line is not part of the run.

## When to use

- You have discussed a piece of work and want it written down as a spec the next agent or person can pick up.
- You settle scope with a fixed sequence of skills and do not want to confirm each one's proposal along the way.
- You have not decided yet whether an AFK agent, a local agent or a person will build it, and want the work cut to fit whichever you choose.

This skill must be invoked explicitly. Use `to-afk-agent` instead when the spec already exists and should be handed to an AFK agent, because `scope-it` stops once the spec steps are done.

## Before you start

Install the spec skills you want it to run, set up as they require; Matt Pocock's `to-spec` and `to-tickets`, for example, need their tracker configured. Steps you choose to remember are saved in `~/.config/shihyuho/skills/scope-it/steps.json`. To install this skill on its own:

```bash
npx skills add shihyuho/skills --skill scope-it -g
```

## Getting started

```text
$scope-it
```

Name the steps for one run in the invocation, for example `$scope-it with to-spec then to-tickets`, and settle who takes the work and how it lands the same way, for example `local agent, integration`. Without steps it uses your saved ones, or recommends some at alignment and offers to remember the ones you pick.

## Alignment

Alignment is one message you confirm before anything is written. It holds:

- the goal, the problem and the decisions already settled, restated in the agent's own words, so a misunderstanding surfaces before it reaches the spec;
- who takes the work (an AFK agent, a local agent or a person) and how it lands (`integration`, one change for every part, or `independent`, one change per part), each with a recommendation;
- the steps it will run and what each one writes;
- each point where a step waits for you to review what it wrote, such as the design document Superpowers' `brainstorming` asks you to read, which you keep or hand to the agent; a review you hand over is one the agent actually does, checking the document against what you confirmed and having the step revise what is missing.

Who takes the work and how it lands decide which part waits for which. Two parts that touch the same code need an order when separate agents land them as separate pull requests, and need none when one run lands them together. Settling this before the step that cuts the work runs means its dependencies are right the first time.

Your confirmation also authorizes the writes it lists for this run. After it, each step runs on its own recommendations, such as the seams `to-spec` proposes or the slices `to-tickets` cuts, and the report lists what was taken. It stops again only at a review you kept, for a question neither the alignment, the conversation nor the step can answer, or for a decision that changes the goal, who takes the work, how it lands or where the output goes. When a step's workflow goes on into implementation, that step ends there and the choice stays with you.

### Steps

Any spec skills can be steps. What each produces, where it goes and when it is done is that skill's own definition; `scope-it` adds nothing to it and reshapes none of it. Some sequences:

| Collection | Steps |
| --- | --- |
| Matt Pocock | `to-spec`, `to-tickets` |
| [Superpowers 6.2.0](https://github.com/obra/superpowers/tree/v6.2.0/skills) | `brainstorming`, `writing-plans` |
| [Addy Osmani](https://github.com/addyosmani/agent-skills/tree/7cb7a20bb38b199728d456999c725a0488490ab6/skills) | `spec-driven-development`, `planning-and-task-breakdown` |

## It's working if

- You are asked to confirm once, at the start, and the run reaches the steps' output without asking again, except at the reviews you kept or for a decision only you can make.
- After an interruption, running it again finishes what was left without creating a second copy of anything already written, and still waits on a review you kept that you have not answered.
- The report gives the verdict of each review you handed to the agent, with any revision it asked the step for.
- The restatement says what you meant; when it does not, you correct it before anything is written.
- The dependencies between parts follow the delivery you chose: with `integration`, parts are not ordered just because their edits overlap.
- What each step produces matches what that skill produces when you run it on its own.
- The report names everything the steps wrote, and the recommendations it took.
- Nothing is dispatched or implemented when the run ends.

## Common questions

**Where did `--publish` go?**
Retired in #60. Every run now runs through without routine confirmations: alignment is its one stop, and confirming it authorizes the run's writes.

**Why doesn't it hand the work to `to-afk-agent` anymore?**
Because the work is not always for an AFK agent: sometimes a local agent builds it. Run `to-afk-agent` or `go-for-it` after `scope-it`; `fire-in-the-hole` chains `scope-it` with `go-for-it`.

**Where did the Ticket Map go?**
Retired in #60, with the parent-and-children placement rules, because they assumed the `to-tickets` shape. Maps already on published parents stay as ordinary comments.

**Where did `--scope-skill` and `--ticket-skill` go?**
Retired in #60 along with the two fixed roles. Name the steps in the invocation instead, in the order they should run.

**Where are my saved choices?**
In `~/.config/shihyuho/skills/scope-it/steps.json`. Choices saved by earlier versions under `~/.config/softleader/agent-skills/scope-it/` are still read, with a warning naming the new path, and move there only when you ask.

## Limitations

- It does not write the spec itself; its content and form come from the steps you choose.
- It does not check that the spec stands on its own for an agent without this conversation; that is the steps' work, and `to-afk-agent` fills gaps when it hands the work over.
- It stops once the steps are done: no handoff, dispatch or implementation.
