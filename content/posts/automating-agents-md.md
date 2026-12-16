+++
title = "Automating AGENTS.md (So I Don't Have To)"
date = 2026-12-16T10:55:00-08:00
draft = false
description = "A homegrown, local-first memory stack (xp-db, Patina, and Graft) that automates working habits and keeps codebase decisions alive across AI coding agent sessions."
tags = ["ai-agents", "developer-tools", "rust", "sqlite", "local-first"]
+++

Anyone using AI coding agents daily probably has a `CLAUDE.md` or `AGENTS.md` file sitting somewhere on disk.

The lifecycle of that file is predictable: ten thoughtful rules get written on a Sunday afternoon, you feel neatly organized for about forty-eight hours, and then the file is never touched again. Two months later, half the real working habits are missing, a few rules are phrased loosely enough to be misread, and you are still typing *"do not push to remote without asking"* for the fourteenth time.

Plenty of commercial memory products already exist for this. But I wanted an outlet for some revenge procrastination at night. So together with Gemini (and some of Opus), we created a homegrown, local-first setup tailored to how I actually work. It was built in a **spec-driven** way: write a concrete plan first, grill every assumption and edge case until the holes show up, and only then let the agent write the code and tests against that locked spec.

The stack ended up in three pieces: **`xp-db`**, **`Patina` (`xp`)**, and **`Graft`**.

---

## Separating "Me" From "The Code"

My first attempt crammed everything into one bucket, and it turned messy real fast.

When working with a coding agent, there are really two very different kinds of memory:

1. **Working habits:** how plans should be structured, how commits get split, how direct feedback should be, what kind of hand-waving drives me crazy, and which phrases trigger me ("It’s not this, it’s that"). Those travel across every repository.
2. **Codebase decisions:** why a server must never print logs to `stdout`, why a binary boundary stays 16-bit, or why two modules are decoupled. Those belong strictly to one repository, and they expire the moment the code changes.

Mixing the two meant repo-specific quirks leaked into unrelated projects while personal style preferences cluttered up code context. So I split it into:

- **`xp-db`:** A small shared local SQLite storage engine underneath. It handles memory records, version history, scopes, and links. Just a local database file on disk.
- **`Patina` (`xp`):** An application which uses `xp-db` and models **me**.
- **`Graft`:** An application which uses `xp-db` and models **the code**.

---

## Patina (`xp`): Automated Upkeep for Working Habits

**Patina is not magically smarter than a lovingly handcrafted `AGENTS.md` file.**

A crisp 200-token rules file that gets audited and polished every Sunday works great. But I’m never going to keep doing that. Anything that depends on manual upkeep either gets forgotten or ends up phrased hastily and ambiguously.

Patina's real job is automating that maintenance loop:

- It quietly scans my session transcripts in the background using a small(-ish) local model (so that I don’t burn extra $).
- Recurring corrections and working preferences get distilled into plain-text rules while one-off task instructions are filtered out.
- New rules land in a lightweight review queue, so nothing activates behind the scenes (though I may eventually let high-confidence recurring rules auto-approve once the filter earns that trust). Reviewing those candidates is my **only** upkeep, which is significantly less cognitive load than manually writing bulletproof instructions into a `.md` file.
- The result: whatever agent opens next gets the *latest* way of working, not a stale snapshot from three months ago.

### Two Lessons From Actually Benchmarking It

Running a blind benchmark of Patina against real held-out sessions was humbling. The first version didn't match my short, hand-written rules file at all. In fact, it made architecture answers worse.

Digging into it showed two problems:

**1. Dumping every rule into every prompt backfires.**
Injecting ~1,700 tokens of accumulated rules on every turn over-steered the model and clipped detailed design explanations nearly in half (median response length dropped from ~220 tokens to ~120).

Switching to a two-tier setup fixed that: a tiny core block at session start, paired with a fast local 4B model that picks 0 to 2 situational rules for the current prompt, staying completely silent about 40% of the time. Context overhead dropped by roughly two-thirds, and response depth was restored.

**2. Models have different temperaments, just like teammates.**
One of the strongest rules Patina extracted for me was *"Be decisive and avoid tangents."* I originally wrote that out of frustration with a frontier model (yes, it was Opus-5.5) that likes to meander and think in circles before writing code.

When that exact same rule got replayed to a smaller local model that was *already* terse, it choked a 1,100-token design explanation down to 36 tokens.

It works the same way as managing a real team: You talk differently with the different personas in your team. Some need frequent course-corrections while some others are low-touch. Patina now records which model triggered a correction, scopes behavioral quirks to that model family, and promotes a rule to universal only when the same correction shows up across two distinct model families.

---

## Graft: Keeping Code Decisions Alive Across Sessions

If Patina tracks *how work gets done*, Graft tracks *what a codebase decided*.

Every project accumulates constraints that `grep` cannot find: *"this server must keep `stdout` strictly protocol-only,"* *"calibrate latency only from real cold runs, never hardcoded constants,"* or *"keep this C boundary fixed and cast types in the wrapper."* Those decisions were agreed on in one session. A couple of days later, a fresh agent has no idea they exist and happily breaks them.

Code search tools (like Sourcegraph) answer **what the code says today**. They cannot answer **what was decided about a function last week**, or warn when today's edit quietly invalidates an older assumption.

Graft fills that gap:

- **Anchoring decisions to code structure:** Graft indexes a repo's build graph, symbols, and call relationships locally inside a `.graft/` folder (Rust and C/C++ today). Each saved decision anchors to a specific function along with a structural hash of that function's body.
- **Automatic recall instead of hoping the agent asks:** Exposing Graft solely as pull-based MCP tools flopped in my benchmark. Frontier models called the code-exploration tools **0 out of 8 times**, preferring `grep` and file reads every time (yay, tokenmaxxing). Hooking directly into file reads and edits solved that. The moment an agent opens a file, Graft checks that file's symbols and immediate callers/callees in ~1 millisecond and pushes any relevant invariants into context. If none apply, it stays silent.
- **Catching drift without false alarms:** After edits, Graft compares the new structural hash against the stored one. Formatting changes or moving a function down 50 lines re-anchor silently (0% false alarms in a 10-commit drift test). Real logic changes trigger a check so outdated decisions get flagged for review instead of lingering forever.

In a blind test (designed by Gemini) on fresh-session edits, Graft preserved **3 out of 3** non-inferable cross-session invariants (versus **0 out of 3** with no memory), using **~81% fewer tokens** than stuffing 30 rules into a flat `AGENTS.md`.

*(On the side, I also wired Graft into `libKVC`, a KV cache library written by me, to cache pre-computed code chunks on NVMe for local offline Q&A. Warm call-graph-guided recomputation cut local query latency from ~56s down to ~11.8s, though local 30B model quality still trails frontier models for everyday work, so I am treating that piece as an active experiment for now.)*

---

## Auditing the Memory Layer Itself

One small addition turned out to be essential in daily use: **automatic audit logs**.

Whenever context gets injected behind the scenes, an unexpected reply immediately raises the question: *"Did the model just have an off turn, or did one of my own rules steer it wrong?"* Both Patina (`xp audit`) and Graft (`graft audit`) now log a compact shorthand trace on every turn (what fired, what got filtered out by model scope, and what stayed silent), so tracing an odd answer takes two seconds instead of guesswork.

---

## What It Looks Like in Practice

To make this less abstract, here is what the stack actually looks like during a normal day, including while drafting this very article.

### Patina: `xp list`, `xp audit`, and `xp gain`

A handful of my top active habits Patina extracted on its own (`xp list`):

```text
#3  [preference | s=0.86] (planning) Probe for concrete value proposition over the status quo
#5  [preference | s=0.81] (global)   Ground claims in measured evidence and qualify limits
#10 [correction | s=0.78] (coding)   Hold remote pushes until explicitly approved
#18 [preference | s=0.78] (global)   Avoid jargon and explain the underlying 'why'
#22 [preference | s=0.69] (planning) Stress-test plans with an adversarial expert review before execution
#56 [decision   | s=0.79] (planning) [model:gemini] Scope instructions by model temperament, not universally
```

None of those were hand-typed into an `AGENTS.md`. They came straight out of past sessions where I pushed back on an agent, and the strength score (`s=...`) climbed as the same pattern showed up again.

Here is `xp audit` showing what exactly fired while drafting this post.

```text
[writing | llm | 137 tok] "Create a draft for an honest, grounded article describing the stack..."
  injected:
    - #7  Apply only the explicitly requested edits [universal]
    - #27 Write public docs for the uninitiated reader, not the team [universal]

[discussion | llm | 73 tok] "Great start. Let's change the title to..."
  injected:
    - #18 Avoid jargon and explain the underlying 'why' [universal]

[silence | 0 tok] "Dump this to a .md file: ~/dont-want-you-to-know.md"
  injected: (none - silence)
```

For the bigger picture, `xp gain` tracks whether the memory pool is actually staying lean instead of turning into prompt bloat:

```text
Patina Gain (window: all, all projects)
  Prompt saved      99,341 tok    (96.1% pruned · avg 105 / 2,719 pool tok across 38 renders)
  Correction rate   0.15/sess     (15 corrections / 98 sessions · 7d: 0.05 vs earlier: 0.61)
  Personality       45 active     (100% embedded) · 1 awaiting `xp review`
```

Instead of injecting all 2,700+ tokens of accumulated preferences on every session, selective recall trims ~96% of the pool and delivers an average of ~105 tokens at a time. And more importantly, my correction rate dropped from 0.61 per session early on to 0.05 over the last seven days. This essentially means that I'm repeating myself far less often.

### Graft: `graft audit` and `graft gain`

On the code side, here is a real slice of `graft audit` from editing Graft itself:

```text
[hook | recall | src/compose.rs | 0 tok | 1ms]
  recalled: (none - silence)
  already_injected: #44

[hook | recall | src/main.rs | 79 tok | 3ms]
  recalled:
    - #45 [decision | src/gain.rs::query_invariants]
          Calibrate graft gain cold prefill speed strictly from real misses
  already_injected: #44, #54

[hook | sync | repo=graft | 21.8s]
```

A few details that add more color:
- Opening `src/compose.rs` had no unseen invariants, so Graft stayed silent in 1 millisecond.
- Opening `src/main.rs` took 3 milliseconds, followed the call graph one hop into `src/gain.rs`, and surfaced `#45` right before an edit, while keeping already-injected project rules (`#44`, `#54`) out of the way.
- Once the edits finished, the background `sync` hook updated the symbol index automatically without blocking the next prompt.

And `graft gain` summarizes the repo-level stats across those calls:

```text
Graft Gain (window: all, repo=graft)
  Context slice     6.3%          (8,003 / 126,347 repo tok · avg 3.0 / 26.0 chunks)
  KV tokens saved   101,310 tok   (25/38 hits, 65.8% hit rate · ~1m55s prefill saved)
  Invariants        2 active · 0 awaiting review
```

*(Those KV savings come from the local `libKVC` experiment, calibrated strictly against real measured cold runs on this machine rather than made-up baseline numbers, courtesy of invariant `#45` above.)*

---

## The Takeaway

Building this spec-first and actually benchmarking it instead of trusting vibes kept the project on track:

- **Patina** isn't about outsmarting a hand-curated prompt; it's about removing the manual `.md` maintenance that never gets done anyway.
- **Graft** isn't a Sourcegraph replacement; it's a guardrail for architectural decisions that live outside the source code, surfacing automatically right before an edit touches the wrong symbol.

Everything is open-source (MIT / Apache-2.0), and evolving as I dogfood it every day:
- [github.com/amodj/xp-db](https://github.com/amodj/xp-db)
- [github.com/amodj/patina](https://github.com/amodj/patina)
- [github.com/amodj/graft](https://github.com/amodj/graft)
