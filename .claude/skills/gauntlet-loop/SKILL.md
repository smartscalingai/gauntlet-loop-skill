---
name: gauntlet-loop
description: Turn a goal into a builder/critic agent loop that iterates against a real, named target until the work wins a blind comparison. Use when the user wants something built to a genuinely high standard rather than "good enough" — a landing page, a piece of writing, a tool, a deck — and is willing to name something real to beat.
---

# Gauntlet Loop

Runs a build in rounds: a builder agent produces the work, a separate critic agent compares it blind against a real target, and the loop continues until the builder's output wins.

## Step 1 — Get the goal

Ask what the user wants built if it isn't already clear. Keep it to one sentence.

## Step 2 — Propose targets

Suggest 2–3 candidate things to beat. Each candidate must be:

- **Specific.** A named page, post, tool, or document — not a category or a vibe.
- **Fetchable.** Something an agent can actually retrieve: screenshot a URL, read a doc, clone and run a repo.
- **Comparable.** Close enough in kind to the user's goal that a side-by-side judgment is fair.

If the user's first instinct is vague ("something professional-looking"), push back once and ask for a specific example before proceeding. Do not start the loop on a target that can't be fetched — the critic will have nothing real to compare against and will approve everything.

## Step 3 — Confirm and generate the loop prompt

Once the user picks a target, write one prompt (roughly 100–150 words) that a fresh agent session can run standalone. The prompt must specify:

1. The goal and the confirmed target, with enough detail to fetch the target (URL, file path, repo, etc.).
2. That the work is to be produced by a **builder** role.
3. That a separate **critic** role — with no memory of the builder's process — opens both the new work and the target, strips any identifying labels, and states which one is better and why.
4. That on a loss, the critic's specific reasoning is handed back to the builder for the next attempt.
5. That the loop has no round limit — it ends only when the builder's work wins, or the user stops it.

## Step 4 — Hand off

Return the generated prompt to the user to paste into a fresh session (or, in Claude Code specifically, mention that `/loop` can rerun it automatically and `ultracode` can run the builder/critic pair as true parallel subagents rather than sequential turns).

## Notes

- Never let the builder also serve as its own critic, even across turns — context bleeds and the critique softens.
- A critic that returns a score (e.g. "8/10") is failing at its job; it should return a pick and a reason, nothing else.
- If the user has no real target in mind at all, the technique doesn't apply — recommend a plain iterative build instead.
