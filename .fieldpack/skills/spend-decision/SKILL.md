---
name: spend-decision
description: Use at the start of any non-trivial task, before starting a Codex goal, and before spawning subagents or reviewers; the agent chooses its own model, effort, context window and budget, records why, and learns from the outcome. Never asks the owner for permission to spend.
---

# Spend decision

Owner decision (2026-12-08): no flat spend caps for Codex or Claude, and no
permission prompts about spend. You choose; code records what actually happened;
session learning turns the difference into lessons. Overspending and learning is
acceptable. Asking Amit for spend approval is not.

Design: `docs/plans/2026-12-08-usage-guardrails-and-multi-repo-learning.md` §13.

## 1. Look before deciding

Search prior spend lessons for similar work in this repository:

```sh
pnpm exec tsx cli/src/bin/fieldpack.ts memory search --repo Shopkeep --query "spend decision <task terms>" --json
```

To see what recent chats actually used (per chat: calls, total and median context,
goal budget, automated wakeups, flags; approximate, no message text), run from
any directory (agents run this themselves; never ask Amit to):

```sh
pnpm --dir /Users/amitrunchal/apps/fieldpack/Shopkeep/cli exec tsx src/bin/fieldpack-usage.ts sessions --days 7 --limit 25   # add --json for machine use
```

(Other repos: use the same command once the shared launcher from the design §6.2 is
installed; until then use Episodic Memory search for "Spend decision".) Cite the
lesson ID if it changes your choice. Lessons are provisional evidence, not orders.

## 2. Decide

Choose each of these for the task in front of you. Starting priors, to be replaced by
lessons as they accumulate:

- **Model and effort.** Routine implementation, edits, tests, reviews with a narrow
  brief: Codex `gpt-6.2-sol` / Claude Sonnet or Opus at medium effort. Reserve
  astra / high effort for design, ambiguous debugging or hard reasoning, and say why.
- **Context window.** Claude `opus` (200k) unless the task genuinely needs a very large
  working set in one context (whole-repo refactor, very long documents). `opus[1m]`
  costs more on every call once the context is large. In any harness, past ~100k of
  context, prefer writing a short handoff and continuing in a fresh thread over
  carrying the history.
- **Codex goals.** When you start a goal, set its `tokenBudget` yourself: your
  estimate of uncached input + output for the goal, with margin. For reference, the
  Dec 5–7 Dispatch goal used 10.5M on this unit and consumed ~62% of a weekly pool
  (~170k per weekly percent point). Pick a number you would defend afterwards.
- **Subagents and reviewers.** Start them fresh with a brief that names the files or
  diff (≤ 2k words). Do not fork your whole context into a reviewer unless the review
  is about the conversation itself.
- **Wakeups.** Watch a pull request only while you are waiting on a check or merge
  you own; unwatch afterwards. Open pull requests as drafts while iterating, mark
  ready after your own review passes.

## 3. Record the decision (one line)

Write exactly one line in your reply, early in the task:

```
Spend decision: <task type> · <harness/model> · <effort> · <context window> · budget <tokens or "none"> · expect <rough size> · because <reason>
```

Example: `Spend decision: dispatch calendar integration · codex gpt-6.2-sol · medium · default · budget 2.5M · expect ~150 calls · because similar to lesson calendar-sync-01, no design work`.

This line is ordinary conversation text; session learning cites it as evidence.
Do not store it anywhere else. Do not ask Amit to approve it.

## 4. Revise when reality diverges

If the task turns out larger or different, write a new `Spend decision:` line with the
reason. Do not stop work to ask for permission. A Codex goal that reaches its own
`budgetLimited` status should summarize progress and leave a clear next step; the
owner resumes it if wanted.

## 5. At closeout

Session learning (its own skill) compares the decision line with the recorded usage
and may write one scoped lesson, for example: "Dispatch calendar integration: sol at
medium was enough; 200k context sufficient; actual ~3M tokens; goal auto-continue
overnight multiplied cost ~10x." Until amendment B7 is implemented, cite only the
decision line and your own statements; afterwards usage counts can be cited too.
