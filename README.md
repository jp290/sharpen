# sharpen

Two lightweight slash commands for Claude Code — **`/sharpen`** and **`/gosharp`** — that make a strong model produce better output by adding the few targeted nudges that actually move the needle, and nothing else.

They are deliberately small. The bet behind them: a frontier model already has the reasoning; what it's missing is the right prompt and the right context — not a heavy orchestration framework wrapped around it. So these complement the model instead of overriding it.

## What they do

**`/sharpen <prompt>`** — A prompt compiler. Takes your rough prompt, mines the session context it arrives in, classifies the task type, compiles for its destination (steering the current session vs briefing a fresh agent that shares none of your context), applies the right amplifiers, and returns a refined prompt you can use anywhere. It does **not** execute the task — it reshapes the prompt so whoever runs it does better work.

**`/gosharp <prompt>`** — Sharpen *and* execute in one shot. Situates the task in the current conversation, restates your intent visibly so you can catch a misread, names the files it will touch and what "done" means, applies the same task-type amplifiers while it works, argues against its own conclusions before finalizing, then delivers. Self-contained — works with or without a `CLAUDE.md`.

Both are **explicitly invoked only** (`disable-model-invocation`) — they never auto-trigger. You reach for them on purpose.

## Why this matters

Most prompts are underspecified. "Review this code" produces shallow output because the model doesn't know what to focus on, when to stop, or which failure modes to watch for. These commands encode that knowledge as targeted constraints:

- **Context mining** — weighs what the conversation already established, what the result will be used for next, and what in context might be stale, before interpreting the task.
- **Task-type detection** — different amplifiers for analysis, implementation, debugging, and research.
- **Scope protection** — distinguishes "X crashes when Y" (narrow debugging) from "X sucks" (broad assessment), so a broad request isn't quietly narrowed into one specific fix.
- **Requirement alignment** — "implement exactly what's asked" prevents gold-plating that misses the core ask.
- **Coverage honesty** — forces the model to state what it examined and what it skipped.
- **Self-critique** — argue against your own conclusion before finalizing, and change the answer if the counter-argument wins.

## What's new in 2.0

- **Context mining first** — both commands now read the task in relation to the session before judging or reshaping it, not as text in a vacuum.
- **Destination-aware compiling** — `/sharpen` compiles lean when steering the current session, and embeds files, environment, and discipline when the prompt targets a fresh agent that carries none of your context.
- **Situate step in `/gosharp`** — a small set of questions (what's already established, what would the user regret about the obvious interpretation, what does this touch, what's stale) that sharpen the visible restatement and plan.
- **Self-sweep** — `/sharpen` checks its own output before returning: what question would make this refined prompt better that it doesn't yet raise?

## Install

### Option A — as a plugin (recommended)

```
/plugin marketplace add jp290/sharpen
/plugin install sharpen@sharpen
```

Then use `/sharpen` and `/gosharp` in any session.

### Option B — copy the command files

```bash
# Global (available in all projects)
cp commands/sharpen.md commands/gosharp.md ~/.claude/commands/

# Or project-specific
cp commands/sharpen.md commands/gosharp.md .claude/commands/
```

Then:

```
/sharpen review the auth module for security issues
/gosharp assess why the API is slow and fix the worst bottleneck
```

## A/B test result

Both approaches were tested on the same prompt: *"Build an app that allows to play Doodle Jump inside the browser on a phone."*

|                   | Raw                                              | /gosharp                                         |
| ----------------- | ------------------------------------------------ | ------------------------------------------------ |
| Lines of code     | 907                                              | 637                                              |
| Tool calls        | 19                                               | 2                                                |
| Time              | 203s                                             | 126s                                             |
| Visuals           | Better (shooting, particles, detailed character) | Simpler (notebook aesthetic)                     |
| Playable on phone | No — touch only fired "shoot", no movement       | Yes — touch-sides movement works when tilt denied |
| Code quality      | Global scope, no cleanup on game over            | IIFE, proper cleanup, easier to extend           |

The raw version gold-plated while missing the fundamental requirement ("playable on a phone"). The sharpened version was less ambitious but actually delivered what was asked.

**The sharpening didn't produce better code — it produced better requirement alignment.**

## When to use what

- **Quick task, context already loaded** — just type normally; your `CLAUDE.md` handles it.
- **Assessment / review / debugging** — `/gosharp assess why the review page feels slow`.
- **Writing a prompt for another session or agent** — `/sharpen investigate the export pipeline quality`.
- **Already-sharp prompt** — skip both; `/sharpen` will tell you it isn't needed rather than over-process it.

## Design principles

Every line in these commands does one of three things: raises a question the model weighs while working, forces a visible artifact that later generation conditions on (a restatement, a plan), or sets a hard contract (output shape, scope, consequences). Lines that do none of those are noise that dilutes the ones that do — so there aren't any.

They are intentionally lightweight because heavier scaffolding (rigid multi-step frameworks, forced sub-agent orchestration) tends to make a strong model *worse* by replacing its own judgment with rote process. The job here is a light reminder to use abilities the model already has — not to bolt on capability it isn't missing.

Built from first principles, not collected from a "best practices" list.

## License

MIT © 2026 jp290
