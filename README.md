# Gauntlet Loop

A Claude Code skill for the gauntlet loop technique: pick a real thing to beat, spawn a builder and a critic as separate agents, compare the two blind, and keep iterating until the builder's output actually wins. No self-grading, no fixed round count — the only exit is a win.

The technique was originated by [Matt Shumer](https://github.com/mshumer), who wrote it up while building [Claude of Duty](https://github.com/mshumer/Claude-of-Duty). This is an independent implementation of that idea as a reusable skill.

## The problem it solves

Ask an agent to "make it good" and it will tell you it's good. There's no outside reference, so there's nothing to fail against. Most agent output plateaus at whatever the model considers acceptable, which is rarely as high a bar as you'd set yourself.

## How it works

1. **State a goal.** A page, a doc, a script, a tool — anything with an output you can look at or run.
2. **Pick a real target to beat.** Not a vibe, not a rubric — a specific, existing thing: a competitor's live page, a named writer's published piece, a real repo. It has to be something an agent can actually go fetch — screenshot it, read it, run it.
3. **Spawn a builder and a critic.** The builder produces the work. The critic is a *separate* agent, with no visibility into how the builder got there, whose only job is to put the two side by side — labels stripped — and pick a winner.
4. **Loop on the verdict.** If the target wins, the builder gets the critic's specific complaint and tries again. If the builder wins, the loop stops. There's no round cap — it runs until the comparison flips.

## Usage

```
/gauntlet-loop <goal>
```

The skill proposes 2–3 candidate targets to beat, you confirm one, and it produces a single prompt that runs the builder/critic loop in a fresh session.

## Example prompts

```
/gauntlet-loop a pricing page for my B2B SaaS, three tiers, has to feel premium
```
Target: a named competitor's live pricing page, compared at desktop and mobile.

```
/gauntlet-loop a cold outbound email for my agency
```
Target: a real email that's known to have gotten a reply, judged on whether a busy exec would actually respond.

```
/gauntlet-loop a 1500 word explainer on vector databases for non-engineers
```
Target: a named writer's published piece on the same topic, judged on which a non-technical reader finishes and understands.

```
/gauntlet-loop a CLI that formats JSON logs
```
Target: an existing tool's implementation, compared on both output quality and a runnable benchmark.

## Why a target beats a rubric

A rubric is the agent grading itself against criteria it wrote. It drifts upward every round because there's no ground truth — eventually everything scores a 9. A named, fetchable target removes that: the critic isn't asked "is this good," it's asked "which of these two is better," with a real answer sitting right there.

## Failure modes

- **A vague target.** If the critic can't actually fetch and inspect the comparison, it invents one — and an invented comparison approves everything.
- **The builder critiquing its own work.** The critic needs a fresh context window and zero knowledge of how many attempts it took.
- **A critic that scores instead of picks.** A number can be talked up. A binary "which one wins" can't.
- **A fixed number of rounds.** The loop should exit on a win, not on a timer.

## License

MIT.
