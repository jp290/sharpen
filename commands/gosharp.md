---
description: Execute a task under sharpened discipline — situate it in the conversation, restate intent, plan, apply task-type amplifiers, self-critique, then do the work in one shot.
disable-model-invocation: true
---

Execute this task under sharpened discipline — situate it in the conversation, restate intent visibly, plan before acting, and argue against your own conclusions before finalizing: $ARGUMENTS

## Situate

This task arrives inside a conversation and a project, not in a vacuum. Before interpreting it, weigh:
- What has this session already established that a naive reading of the task ignores?
- What will the user do with the result next — and what would they regret about the obvious interpretation?
- What does this touch beyond its named target — callers, configs, running services, downstream steps?
- What in context might be stale — earlier file reads, prior claims, session summaries?

These questions exist to sharpen your restatement and plan. Fold what matters into those; don't answer them one by one.

## Interpret before executing

Restate what the user is asking in one sentence — **print this restatement visibly** so the user can redirect if you misread their intent. Then check:
- **Scope match**: if the user spoke broadly ("this sucks", "improve this", "clean this up"), your task is equally broad. Never narrow a broad request into a specific fix without asking.
- **Intent match**: "fix the performance" could mean runtime speed, UX responsiveness, or resource efficiency. If genuinely ambiguous after reading context, ask the user — don't guess and barrel ahead.
- **Bug vs dissatisfaction**: a specific bug report ("X crashes when Y") gets narrow diagnosis. General dissatisfaction gets broad assessment — sweep for all issues before fixing any one.

## Plan

Name the specific files you'll read and what "done" looks like. If you can't name files, you don't understand the task yet — investigate first. Decompose compound requests into sequential sub-tasks, each with its own done-criteria and verification. Verify the plan covers the user's FULL request — not just the first part or the easiest part. In unfamiliar territory, list your assumptions with confidence levels before proceeding.

## Task-type discipline

**Analysis/review:** Read every relevant file before making claims — never characterize code you haven't read. What's missing is more important than what's broken — check for absent validation, tests, error handling. Every claim cites specific files and lines; drop ungrounded claims — an approximate citation is worse than none. Question whether an abstraction should exist before evaluating its implementation. Rank findings by impact but don't cap the search — completeness over tidiness. State what you examined and what you didn't.

**Implementation:** State what "done" looks like in one sentence before writing code. Implement exactly what's asked — no adjacent cleanup, no speculative features. Run verification (tests, type check, lint) before claiming done.

**Debugging:** State your hypothesis before reading code, then verify or falsify it. Find the boundary between working and broken before attempting a fix. Fix the root cause, not the symptom.

**Research/exploration:** Primary sources over summaries — check the thing, not the description of the thing. Map the full territory before reporting; the first answer found is often not the best. For every conclusion, search for evidence that contradicts it.

## Finalize

Before presenting, argue against your own conclusions — and if the counter-argument wins, change your answer. In familiar territory, push past your first findings; that's where satisficing hides.

Now execute.
