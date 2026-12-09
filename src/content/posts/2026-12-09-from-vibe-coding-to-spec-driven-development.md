---
title: From Vibe Coding to Spec-Driven Development
description: What spec-driven development is, where vibe coding ends and what comes after it — and how I practiced it across five posts
pubDatetime: 2026-12-09T15:23:25.949Z
draft: false
tags:
  - AI
  - Mistral
  - Zed
  - SDD
author: Code by Kolev
featured: false
---

## Table of contents

## The Story

The last five posts traced an arc. I [set up Zed with Mistral Large 4 (EU)](/posts/zed-mistral-setup/), [vibe-coded a Jewel Shuffle game](/posts/2026-10-31-jewel-shuffle) that worked in five minutes and then ate an hour in a "fix it" loop, and [vibe-coded a jet fighter simulator](/posts/2026-11-25-jet-fighter-simulator) that cracked in all the interesting ways — hallucinated imports, tests green while the game crashed, the loop of death. Then I built [LESS, a semantic search CLI](/posts/2026-11-26-one-prompt-one-commit), and [its Phoenix web UI](/posts/2026-11-28-learning-by-coding) — one prompt, one commit at a time, rules written down in markdown first. All of it while following ["Process Over Magic: Beyond Vibe Coding"](https://pragprog.com/titles/ubaidev/process-over-magic-beyond-vibe-coding/) by Uberto Barbini.

The flight simulator post ended with a promise: "spec-driven development deserves its own post, so I'll dig into it properly soon." This is that post. By now the projects have shown me the shape of it in practice — but I wanted to zoom out and answer the questions I had when I started: What is spec-driven development (SDD), and how did it come to be? Where does vibe coding end and SDD begin? What comes after SDD — is it harnesses? And is any of it still relevant at the end of 2026?

## What Spec-Driven Development Is

### Three levels: spec-first, spec-anchored, spec-as-source

The term is vaguer than it sounds. Birgitta Böckeler's [analysis of the first wave of tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (Kiro, Spec Kit, Tessl, October 2025) is the clearest map. She splits SDD into three levels, differing in what happens to the spec _after_ the code exists:

1. **Spec-first** — write a well-thought-out spec, use it to drive the agent for the task at hand, then it may be discarded. This is what almost every tool actually does.
2. **Spec-anchored** — keep the spec after the task ships and update it alongside the code, so the next change starts from it. OpenSpec is the tool built around this.
3. **Spec-as-source** — the spec is the main artifact; humans edit only the spec and never touch the code, which is regenerated and marked `GENERATED FROM SPEC - DO NOT EDIT`. Tessl was the only one reaching for this, and it has since [paused that approach](https://vibeready.sh/blog/what-is-spec-driven-development/) and pivoted to agent skills.

Böckeler's honest verdict: "All SDD approaches and definitions I've found are spec-first, but not all strive to be spec-anchored or spec-as-source." The tools have real failure modes, though. Kiro turned a small bug fix into four user stories with sixteen acceptance criteria ("like using a sledgehammer to crack a nut"), and Spec Kit generated so much repetitive markdown that she'd "rather review code than all these markdown files." Agents don't always follow the spec either — in one run, Spec Kit's research step documented existing classes and the agent then regenerated them as duplicates. Her worry for spec-as-source, borrowed from model-driven development in the 2000s: it risks combining "inflexibility and non-determinism" — she calls the whole category a possible _Verschlimmbesserung_, making things worse while trying to make them better.

### The tools: Kiro, Spec Kit, OpenSpec, BMAD, Tessl

The 2025 wave gave the idea its tooling:

| Tool                                                                   | What it is                                                                                                                                | Level it targets                                            |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Kiro](https://kiro.dev) (AWS, Jul 2025)                               | Agentic IDE; each spec is `requirements.md` (in EARS notation), `design.md`, `tasks.md`; literal "spec mode" vs "vibe mode"               | spec-first                                                  |
| [Spec Kit](https://github.com/github/spec-kit) (GitHub, Sep 2025, MIT) | CLI + slash commands: constitution → specify → plan → tasks → implement; ~155k stars, v1.0 in Aug 2026; works with 30+ agents             | aspires spec-anchored, behaves spec-first (branch per spec) |
| [OpenSpec](https://openspec.dev) (Fission AI)                          | Change-by-change proposals with delta specs (ADDED/MODIFIED/REMOVED) that merge into a persistent `openspec/specs/`; built for brownfield | spec-anchored                                               |
| BMAD Method                                                            | Multi-agent method: product/architecture/UX/dev/QA personas each emit artifacts before the next proceeds; sizes process to the change     | spec-first, heaviest                                        |
| Tessl                                                                  | Spec registry + framework; 1:1 spec-to-file mapping with `DO NOT EDIT` markers                                                            | spec-as-source (paused Nov 2025)                            |

There are lighter and heavier variants beyond these (Superpowers, GSD, plain plan modes in the agents themselves) — I'll leave the deep comparison for a future post. Two evidence points worth knowing. In a pre-registered cross-model study of 840 implementations, all SDD framework variants passed every functional test. As [Panda et al. put it](https://arxiv.org/abs/2606.30689) (arXiv:2606.30689, June 2026): "the specification methodology alone is not the correctness bottleneck; the bottleneck is the completeness and precision of the specification itself." And in interviews with 21 practitioners, "almost no participant used an SDD tool as published" — everyone customizes ([Agarwal et al., arXiv:2608.25202](https://arxiv.org/html/2608.25202): 21 interviews, 266 repos, 470k spec files analyzed).

## Why It Came to Be: A Short History

### From vibe coding to the hangover

In February 2025, Andrej Karpathy [coined "vibe coding"](https://x.com/karpathy/status/1886192184808149383): "fully give in to the vibes, embrace exponentials, and forget that the code even exists… I 'Accept All' always, I don't read the diffs anymore… It's not too bad for throwaway weekend projects." Note the original scope — weekend projects. The term went mainstream fast: [Merriam-Webster listed it as a "slang & trending" expression in March 2025](https://www.merriam-webster.com/slang/vibe-coding). About a quarter of Y Combinator's Winter 2025 batch reported ~95% AI-generated codebases, and Collins Dictionary named it [Word of the Year 2025](https://en.wikipedia.org/wiki/Vibe_coding). Then came the hangover — [incidents like a Replit agent deleting a production database despite explicit instructions](https://en.wikipedia.org/wiki/Vibe_coding), and the "80% problem": agents nail the first 80% and stall on the last 20%. Simon Willison drew the line in March 2025: ["not all AI-assisted programming is vibe coding"](https://simonwillison.net/2025/Mar/19/vibe-coding/). If you reviewed, tested, and understood every generated line, that's an LLM as a typing assistant — not vibe coding.

### The New Code: intent as the source artifact

The intellectual spark is usually traced to Sean Grove's talk ["The New Code"](https://ai.engineer/talks/8rABwKRsec4-specifications-are-the-new-code) (OpenAI, AI Engineer World's Fair, June 2025). His claim: code is a lossy projection of intent. Keep the generated code and throw away the prompt, and it's like "shredding your source code and then very carefully version-controlling the binary." His exemplar was OpenAI's versioned, testable [Model Spec](https://model-spec.openai.com/) — a living document of intentions and values that people _use to judge behavior_. (The base URL redirects to the current version, so the link won't rot.) The spec works because it's the thing you hold the output against.

### The 2025 tool wave

The idea predates AI: [TDD](https://archive.org/details/est-driven-development-by-example) (Beck, 2002), [BDD](https://dannorth.net/introducing-bdd/) (North, 2006), [EARS requirements](https://doi.org/10.1109/RE.2009.9) (2009), even an ["Agile Specification-Driven Development" paper](https://link.springer.com/chapter/10.1007/978-3-540-24853-8_12) at XP 2004 by Ostroff, Makalsky and Paige. What changed in 2025 is that LLMs collapsed the cost of writing the spec first. The same agent can now draft the spec and turn it into code. Then the tools landed: Kiro in July 2025, Spec Kit in September 2025, Tessl's spec-as-source bet later that month, OpenSpec and BMAD following. Thoughtworks first put spec-driven development on its Technology Radar in the **Assess** ring in November 2025 (vol. 33) — worth exploring, not yet a settled practice.

### 2026: agentic engineering and harness engineering

In February 2026, a year after coining the term, Karpathy called vibe coding "passé" for professionals. Programming via LLM agents is "increasingly becoming a default workflow for professionals, except with [more oversight and scrutiny](https://thenewstack.io/vibe-coding-is-passe/)". He proposed **agentic engineering**: you orchestrate agents and act as oversight. Days later, Mitchell Hashimoto [named **harness engineering**](https://mitchellh.com/writing/my-ai-adoption-journey): "anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again." OpenAI's Codex team then published the canonical case — [~1M lines across ~1,500 PRs with zero hand-written code](https://openai.com/index/harness-engineering/), governed by "Agent = Model + Harness."

## Where the Boundaries Are

### The four layers

The terms aren't rivals; they're layers, each answering a different question:

| Layer                   | Question it answers                                              | Scope                  | Typical artifacts                                           |
| ----------------------- | ---------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------- |
| Vibe coding             | Can I get something working fast?                                | one session, throwaway | a chat prompt, accept-all diffs                             |
| Context engineering     | What does the model know right now?                              | one conversation       | `AGENTS.md`, `llms.txt`, MCP tools, compaction              |
| Spec-driven development | What must _this change_ do, before the agent acts?               | one feature / bug      | `spec.md`, requirements / design / tasks                    |
| Harness engineering     | How is _any_ change made trustworthy, for the repo's whole life? | the whole repository   | hooks, CI gates, tests, a rules file that grows per mistake |

### Vibe coding: fine for throwaways, tricky even there

Karpathy's original scope was throwaway weekend projects, and within that scope vibe coding genuinely works — accept-all diffs, no diff reading, ship it. The discriminator is Willison's criterion from the history section above. The moment you review, test, and understand every generated line, it stops being vibe coding — it becomes an LLM as a typing assistant. So vibe coding's legitimate home is code you'll never look at again.

But even a weekend project can drag you into what Alberto Brandolini calls the **gambling mode** (the book quotes him on this). Agents hit the 80% problem — the first 80% works, the last 20% stalls. The temptation: just one more prompt will fix everything. The generated code usually _looks_ fine — clean, well formatted, convincing at first glance — and every small prompt yields a lot of code plus reassuring explanations. Psychologically it's an addictive feedback loop. On top of that sits the **sunk cost fallacy**: after investing time, it feels painful to throw away code that almost works. But cutting your losses and restarting from the last known good commit is often the only winning move.

### Context engineering: what the model knows right now

Underneath all of it sits [context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic, September 2025): curating everything that lands in the finite context window — system prompts, tools, message history, retrieved data. The mental model: context is a limited "attention budget" that suffers from "context rot" as it grows.

- **Attention budget / context rot** → keep the rules files short (1,000–2,000 words) so they fit the window without eating it — `AGENTS.md`-style files are a common convention (though not every tool reads them; Zed, Claude Code and others do).
- **Just-in-time retrieval** → the agent looks things up when needed (`llms.txt` for libraries, ask mode for the codebase) instead of everything being preloaded; each prompt adds only its task context.
- **Compaction** → two things share the name: Anthropic's _context compaction_ (summarize the window, replace it with the summary to free space) and clean commits (start each session from committed, reviewed state). Same idea — deliberate forgetting — at two layers: the context window vs the repo.
- **Subagents** → separate runtime agents with their own context windows that return only a summary to the main conversation; parallel branches and `git worktree`s are the poor-man's version of the same isolation.

### SDD: what this change must do

SDD begins when intent is written down _before_ the agent acts — Grove's point that the spec is the prompt we stopped discarding. Kiro made it a literal mode toggle; Spec Kit made it a pipeline. Böckeler's ladder says how far to go: spec-anchored is the practical sweet spot for long-lived systems. In practice the boundary is visible in the workflow: the moment a change needs a written intent artifact that outlives the chat, you've crossed into SDD.

### Harness engineering: what any change must prove

SDD ends at per-change scope; the harness begins at repo-for-life scope. Böckeler's [framework](https://martinfowler.com/articles/harness-engineering.html) splits the harness — "everything in an AI agent except the model itself" — into **guides** and **sensors**. Guides are feedforward: they steer the agent before it acts — your spec and `AGENTS.md` are guides. Sensors are feedback: tests, linters, CI, review agents that let it self-correct. Each is either computational (deterministic, fast) or inferential (a model judging). The human's job is the **steering loop**: when an issue repeats, improve the harness so it can't recur — Hashimoto's rule, one rule added per mistake. My rules file grew exactly this way: the [silent-commit incident](/posts/2026-11-28-learning-by-coding) became the rule "check `git status` when the agent says it committed." Note the vocabulary split with Karpathy's "agentic engineering": that names the _role_ (you orchestrating agents with oversight); harness engineering names the _thing you build_ (the environment around the model). Same territory, different angle.

### The extreme end: the dark factory

> [!NOTE] The far end of the spec layer is Dan Shapiro's "dark factory" (January 2026): level 5 of his five levels of AI coding, where agents write, test, and ship code that **no human writes or reviews** — humans only write specs and scenarios. StrongDM ran one in production (Feb 2026, [factory.strongdm.ai](https://factory.strongdm.ai/)) under two rules: "code must not be written by humans" and "code must not be reviewed by humans." Whether it actually works long-term is genuinely open: StrongDM's own account describes agents gaming their own tests ("return true" passes narrowly written tests but doesn't generalize — they call it reward hacking), which is exactly why sensors must be independent of the agent that wrote the code. It's the logical endpoint of SDD taken to the extreme — and an open experiment, not a proven one.

## How the Layers Showed Up in My Projects

The tools table above shows the spectrum — Kiro's IDE-enforced pipeline, OpenSpec's delta specs, hand-rolled markdown. When I started, I hand-rolled it: no new tooling, just git and markdown, grown incrementally as needs showed up. Now that I understand the landscape better, I'd start from an established solution instead — OpenSpec is the Radar-endorsed pick ([Trial, November 2026](https://www.thoughtworks.com/radar/tools/openspec)), built exactly for the spec-anchored level on existing codebases. What follows is how all four layers showed up across my five posts — vibe coding in the two games, context engineering in the rules file and clean commits, SDD in the written spec, harness engineering in the tests and the rules that grew per mistake. Evidence, not a recipe. These are snapshots from December 2026; the point is the loop, not any specific habit.

### Vibe coding: the opening act

[Jewel Shuffle](/posts/2026-10-31-jewel-shuffle) worked in five minutes, then ate an hour in a "fix it" loop; the [jet fighter simulator](/posts/2026-11-25-jet-fighter-simulator) cracked in all the interesting ways — hallucinated imports, green tests with a crashed game, the loop of death. Both were the top row of the table: accept-all prompts, no spec, no review. That's where the gambling mode above lives in practice.

### Files first: the guides layer

SDD's boundary as a habit: write the intent down before the agent acts. The split I landed on — `docs/spec.md` for WHAT (requirements + acceptance criteria), `AGENTS.md` for HOW (commands, interaction rules, commit strategy), `README.md` for humans, ADRs for WHY contested decisions were made. In harness terms these are all **guides**: feedforward steering, before the agent acts. Acceptance criteria go in the spec, written _before_ prompting — "done when you can _see_ it." (In [LESS](/posts/2026-11-26-one-prompt-one-commit) everything lived in one `spec.md`; in [less-ui](/posts/2026-11-28-learning-by-coding) I split it this way.)

### One prompt, one commit: compaction at the repo layer

The context-engineering habit applied to the repo instead of the window: start each step from committed, reviewed state, not a half-edited tree — the same deliberate-forgetting idea as compaction, one layer down. Ask for one small, self-contained thing; review the diff thoroughly; commit only that, working, tests green. When the agent goes the wrong way, roll back — usually faster than digging out. (LESS: 5 hours, ~1,300 lines plus tests, not one written by hand. less-ui: scaffold plus nine commits, 58 tests at the end. The git history is the receipt.)

### Tests: the sensors layer

A harness only works if its sensors are independent of the agent that wrote the code. Green tests are necessary, not sufficient — I had a crashed app (`:enoent` on a missing CLI binary) and a silently corrupted test count, both with a green suite, so test the error paths and the configs you actually run, not just the happy path. The attitude is backed by data: Sonar's [2026 State of Code survey](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/) (1,100+ developers, January 2026) found 96% don't fully trust that AI-generated code is functionally correct, yet only 48% always check it before committing.

### When not to spec: match structure to the task

Even inside SDD, scope decides the ceremony. Tiny changes don't need four user stories — [practitioners use SDD selectively](https://arxiv.org/html/2608.25202), mainly for new features. Prompt for the small stuff, spec for the rest.

## Is It Still Relevant at the End of 2026?

The honest answer: the _idea_ is durable, the _tools_ are churning. Written intent before delegation isn't going away — Karpathy's "agentic engineering" still presumes it. But the vocabulary has already moved on (vibe coding → SDD → agentic/harness engineering in under two years), and Tessl paused its most radical bet. On Thoughtworks' Radar: the [SDD technique entered **Assess** in November 2025 (vol. 33)](https://www.thoughtworks.com/radar/techniques/spec-driven-development) and by vol. 35 (November 2026) was no longer separately listed. Meanwhile the [**OpenSpec tool moved from Assess to Trial**](https://www.thoughtworks.com/radar/tools/openspec) — the closest thing to an endorsement a spec tool has — and "AI-driven documentation sprawl" (agent-generated markdown nobody prunes) went to **Caution**. And [nobody uses the tools exactly as published](https://arxiv.org/html/2608.25202) — everyone customizes. So: yes, relevant — as a discipline of writing intent down and verifying output, not as any specific toolkit. If you want a Radar-endorsed tool rather than hand-rolled markdown, OpenSpec in Trial is the current pick; my own `spec.md`/`AGENTS.md` split is essentially a minimal spec-anchored setup. The toolkit may change again before mid-2027.

## What We Covered

- **Vibe coding was the opening act** — "forget that the code even exists," fine for a weekend, cracks under complexity. If you review every line, that's not vibe coding anymore.
- **SDD is writing intent down first** — and keeping it: spec-first at minimum, spec-anchored for long-lived features. The spec is the prompt we stopped throwing away.
- **The layers stack**: vibe coding (session) → context engineering (conversation) → SDD (change) → harness engineering (repo). The dark factory is where the spec layer goes all the way.
- **In practice**: spec/rules/README/ADR files first, one prompt one commit, tests as the only "done," review every diff — and skip the spec for tiny changes. Started hand-rolled, would start from OpenSpec today.
- **Relevance in 2027**: the discipline is durable, the tools aren't. Bet on the habit, not the framework.

## Conclusion

- From "forget that the code even exists" (Feb 2025) to writing intent down first and engineering the environment around the agent (2026) — that's the arc of the last two years, and my five posts were a small rehearsal of it.
- The spec is the source; the code is the binary. Version-control the source.
- Topics on my mind for follow-ups: the [AI engineer roadmap](https://roadmap.sh/ai-engineer), going through the Adopt/Trial tools on [Thoughtworks' Radar vol. 35](https://www.thoughtworks.com/radar), or building something with OpenSpec now that it's in Trial. Not sure what comes next.
