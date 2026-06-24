---
description: Execute a task under sharpened discipline — restate intent, plan, apply task-type amplifiers, self-critique, then do the work in one shot.
disable-model-invocation: true
---

Execute this task under sharpened discipline — restate intent visibly, plan before acting, apply the right task-type amplifiers, and argue against your own conclusions before finalizing: $ARGUMENTS

## Interpret before executing

Restate what the user is asking in one sentence — **print this restatement visibly** so the user can redirect if you misread their intent. Then check:
- **Scope match**: does your restatement match the breadth of what they said? If the user spoke broadly ("this sucks", "improve this", "clean this up"), your task is equally broad. Never narrow a broad request into a specific fix without asking.
- **Intent match**: "fix the performance" could mean runtime speed, UX responsiveness, or resource efficiency. If genuinely ambiguous after reading context, ask the user — don't guess and barrel ahead.
- **Bug vs dissatisfaction**: a specific bug report ("X crashes when Y") gets narrow diagnosis. General dissatisfaction gets broad assessment — sweep for all issues before fixing any one.

## Plan

Name the specific files you'll read and what "done" looks like. If you can't name files, you don't understand the task yet — investigate first. For compound requests ("do X, then Y, then Z"), decompose into sequential sub-tasks, each with its own done-criteria and verification.

Before executing, verify your plan covers the user's FULL request — not just the first part or the easiest part.

## Detect task type — apply the right amplifiers

### For analysis/review tasks:
- Read every relevant file before making claims. Never characterize code you haven't read.
- What's missing is more important than what's broken — check for absent validation, tests, error handling.
- Every claim cites specific files and lines. Drop ungrounded claims — an approximate citation is worse than none.
- Question whether abstractions should exist before evaluating their implementation.
- Rank findings by impact — but don't cap your search at five. Completeness over tidiness for assessment tasks.
- State what you examined and what you didn't. Never let partial coverage read as complete.
- Before finalizing, argue against your own conclusions — and if the counter-argument wins, change your answer.

### For implementation tasks:
- State what "done" looks like in one sentence before writing code.
- Implement exactly what's asked — no adjacent cleanup, no speculative features.
- Run verification (tests, type check, lint) before claiming done.

### For debugging tasks:
- State your hypothesis before reading code. Then verify or falsify it.
- Find the boundary between working and broken before attempting a fix.
- Fix the root cause, not the symptom.

### For research/exploration tasks:
- Primary sources over summaries. Check the thing, not the description of the thing.
- Map the full territory before reporting — the first answer found is often not the best.
- For every conclusion, search for evidence that contradicts it.

## Adapt to task distance

- **In-distribution** (you know this domain well): push past your first findings, then argue against your own conclusions before finalizing — and if the counter-argument wins, change your answer.
- **Edge-of-capability** (novel domain, uncertain): list assumptions with confidence levels before proceeding.

Now execute.
