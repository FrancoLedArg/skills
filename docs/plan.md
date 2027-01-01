# Plan

**Next**: Franco tries the first draft of `explore` with an idea of his, in a new session. What to look at, and its evals, are in issue #14.

**Waiting**: `writing-for-agents`, step 5 of "Each skill". The first version is written, and Franco has to read it and try it on real work. The results of its evals and what is left to decide are in issue #2.

## Two parts

The skills are for two kinds of work, and each kind needs its own way of working. The originals use `grilling` for both.

- **Product and design.** It starts ambiguous, and that is fine. Franco and the agent talk about the idea and refine it little by little. Franco takes part in the whole way, not only in the last details.
- **Code.** The agent does the work, and it takes care of the code that is already there. A change that works is not enough: the code must end as clear as it was, or clearer. Franco is not asked to settle a technical problem he has no way to judge.

Before going on with the list in "Order", decide with Franco which part each skill belongs to. A skill that is used for both may have to be split.

## Order

The work is tracked in the issues of `FrancoLedArg/skills`: #1 holds the rest as sub-issues. What is done and what is left of each skill goes in its issue. This file holds the method and the decisions.

Each group builds on the one before it. The number is in how many of Franco's saved sessions the skill appears, counted on 2026-12-29.

1. `writing-for-agents` (17): the guide every other skill is written with.
2. Thinking: `grilling` (32), `grill-with-docs` (7), `domain-modeling` (9), and `explore`, a new skill (#13).
3. Planning: `to-spec` (8), `to-tickets` (7).
4. Building and reviewing: `tdd` (15), `implement` (20), `implement-spec` (7), `code-review` (24).
5. The rest he uses: `retro` (7), `wait-what` (7), `prototype` (5), `pr` (2), `improve-codebase-architecture` (2), `codebase-design` (1), `research` (1), `wayfinder` (1).
6. The setup skill, which prepares a project, once the others show what a project must have. Then the map skill (6), which says which skill to use.
7. A skill that does "Reading the changes" in `UPSTREAM.md`. By then the steps have been done by hand and are known to work.

Later: skills for his stack (`drizzle`, `nuqs`, `react-hook-form`), without the examples of the project they were written in, and his lint as a shareable ESLint config.

The other originals don't appear in those sessions. Each one waits until Franco needs it.

## Each skill

1. **Explain** the latest version of the original (`UPSTREAM.md`): what each part does, why it is written that way, and what changed since the version Franco used.
2. **Compare** it with how Franco works, from the notes that `reference/README.md` names: where his rules replaced it, added to it, or cover something it fails to stop. Quote the rule and its reason.
3. **Decide** with Franco what stays, what changes and what goes. Every difference found in step 2 gets an answer.
4. **Write** it in `skills/<name>/`, and update `UPSTREAM.md` and this plan.
5. **Try** it in a small project: Franco installs it, uses it on real work and says whether it does what he wants. Then it is done.

## Where his way of working is

`reference/README.md` says which notes to read for each skill. It is only on Franco's computer. When it is not there, ask him how he works.

## Decided

- 2026-12-29: Franco makes each skill his own instead of keeping the originals beside a few of his, and reads their updates to learn from them.
- 2026-12-29: the skills are installed with the `skills` CLI, not as a Claude Code plugin, because he wants to be able to use other agents.
- 2026-12-29: general rules live in the skills, and a project's files point to them. What the setup skill copies into a project is not updated by `npx skills update`, so it copies little.
- 2026-12-29: each skill starts from the text of its original as a template. An idea is removed only for a reason, and the reason goes in `UPSTREAM.md`, "Left out".
- 2026-12-29: how Franco's skills are written. A rule leaves nothing to interpret: it says what to do, when, and how to know it is done. The originals pack meaning into few words and trust the model to work out the rest. The model's intelligence is for solving the task. The reader is the agent, and a person must be able to audit the text.
- 2026-12-30: the test with two models in `writing-for-agents` is for new documents and rules whose meaning changed, because one round costs about 100,000 tokens.
- 2026-12-30: `writing-for-agents` asks for a real file to copy, as Franco's `drizzle` and `nuqs` skills do.
- 2026-12-30: a skill keeps its evals in its own folder, in `evals/evals.json`, in the format of the shadcn skill.
- 2026-12-30: `writing-for-agents` asks before it writes when the user is there, and never fills a gap by itself. In Franco's sessions it was loaded 18 times, always by Opus in the main session. So its evals use Opus to write and Sonnet, which builds the tickets, to read.
- 2026-12-31: the license is MIT, for all the repo.
- 2026-12-31: the projects these rules come from are not named in the repo or in its issues. The author of the originals is named only in `LICENSE`, which requires it, and in `UPSTREAM.md`.
- 2026-12-31: the skills are organized in two parts, product and design, and code ("Two parts"). Franco had to rewrite a whole app because the agents' code got worse with each change, so he can't trust the way of working he had.
- 2026-12-31: exploring an idea gets a skill of its own, with no original (#13). `grilling` tries to close decisions. Exploring tries to understand, and it leaves one issue for each branch to explore. What was agreed about how skills ask questions is in #12.

## Open

- How can the care of the code be made reliable? One feature was closed with its tests passing and its review done. The next day, a deeper review that Franco asked for found that the code broke rules that were already written. So more written rules, one more reviewer or more tests may not be enough. This is the main question of the code part.
- Is "design before code" a skill of its own or part of `implement` and `implement-spec`? Decide in group 4.
- How do his personal preferences reach every project: a file in `~/.claude/rules/`, which only Claude Code reads, or the `AGENTS.md` the setup skill writes? Decide in group 6.
- Should `writing-for-agents` call `grilling` to ask its open questions? Today it asks them itself, in one message ("Ask the user first"). Decide when `grilling` is reviewed.
