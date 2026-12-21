# scope-it

Settle the work's scope from wherever it stands, running the route `ask-matt` suggests and stopping before implementation. Unlike asking `ask-matt` yourself, which leaves you with a recommendation, it runs the route; and unlike following that route to its end, it stops once the scope is settled, before anything is built.

```mermaid
flowchart LR
    C["This context<br/>wherever the work stands"] --> G["The gap<br/>what is settled · what is not · what is recorded"]
    G --> R["ask-matt's route<br/>announced to you"]
    R --> S["Steps<br/>e.g. to-spec, to-tickets"]
    S --> D["Settled scope"]
    D -.-> N["Your next choice<br/>implement · dispatch"]
```

The run stops for you only where a step normally asks you; the dotted line is not part of the run.

## When to use

- You are partway through or at the end of a discussion, want the scope settled, and are not sure which of Matt Pocock's skills get it there: more grilling, a prototype, `wayfinder`, `to-spec`, `to-tickets`, or nothing.
- You want the route run rather than only recommended, and to decide on implementation yourself.

This skill must be invoked explicitly. Use `ask-matt` on its own when you want advice for another phase, such as building or triage, because `scope-it` runs only the part of a route that settles scope.

## Before you start

Install [Matt Pocock's skills](https://github.com/mattpocock/skills) and run `/setup-matt-pocock-skills`, which configures the issue tracker `to-spec`, `to-tickets` and `wayfinder` publish to. To install this skill on its own:

```bash
npx skills add shihyuho/skills --skill scope-it -g
```

## Getting started

```text
$scope-it
```

Add any decision already settled to the invocation, for example `$scope-it, it lands as one pull request`; the route announcement shows it, and every step receives it.

## The gap

The gap is what stands between this context and a settled scope: decisions not yet made, and decisions made but not yet recorded where whoever takes the work will look. Nothing is assumed about how far the discussion got, and whatever is already recorded, such as the Issue the work started from or an earlier run's spec, counts against the gap.

`ask-matt` suggests the route that closes it. `scope-it` tells you the gap and each step by its exact skill name with the part of the gap it closes, then starts the first step without waiting; correct the route at any point and it goes on from your correction. Each step runs as it does on its own, stopping where it normally stops, so nothing is published before a step has asked you. Some routes, for example:

| Where the work stands | A route `ask-matt` might suggest |
| --- | --- |
| Settled, nothing written, more than one session to build | `to-spec`, then `to-tickets` |
| A spec Issue exists, the work still needs cutting | `to-tickets` |
| A behaviour question that paper cannot settle | `prototype`, in a new session |
| Huge and foggy | `wayfinder`, charting the map |
| Small, and you build it now | nothing: the scope is already settled |

A route that crosses into a new session, such as a prototype in its own directory or the next `wayfinder` ticket, stops at that boundary and tells you where it continues. Run `scope-it` again from there; what the earlier run recorded counts against the gap.

## It's working if

- Before the first step starts, you see the gap and every step by its exact skill name, without being asked to confirm.
- When a spec already exists, the route goes on from it instead of writing a second one.
- When the scope is already settled, it says so and writes nothing.
- Each step stops where it normally stops, and what it writes matches what that skill writes when you run it on its own.
- It stops before a step that needs a new session and tells you where to continue.
- Nothing is built when the run ends.

## Common questions

**Where did my saved steps go?**
The route now comes from `ask-matt` on each run, so `~/.config/shihyuho/skills/scope-it/steps.json` is no longer read and can be deleted.

**Can I still use Superpowers or Addy Osmani's skills?**
No. `scope-it` routes through `ask-matt`, which maps Matt Pocock's skills; run the others directly.

**Why does it stop at each step's own questions now?**
The up-front alignment that answered them for you is retired. Each step now runs as it does on its own, and `scope-it` adds no stop of its own.

**Why doesn't it ask me to confirm the route?**
Every step on a route already stops to ask you before it publishes, so a confirmation in front of them guarded nothing. The announcement shows the route before the first step starts; correct it there or at any later point.

**Where did "who takes it and how it lands" go?**
Name it in the invocation as a settled decision; the route announcement shows it, `ask-matt` routes with it, and every step receives it.

## Limitations

- It does not write the scope itself; what is recorded and how comes from the steps on the route.
- Its routes cover Matt Pocock's skills only, as `ask-matt` maps them.
- It does not cross a session boundary.
- It stops at the settled scope: no implementation, and no dispatch to whoever builds it.
