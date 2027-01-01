# AGENTS.md

Franco's own skills, installed in his projects with `npx skills add FrancoLedArg/skills`. Each one starts from an existing skill, its **original**, and is rewritten with the rules he works by. `UPSTREAM.md` lists the original of each skill. `explore` has none.

**Starting a session**: read `docs/plan.md`. It holds the next skill, the steps for each one and every decision so far. Keep it current: it is how the next session knows where things stand.

## Working with Franco

- Talk to him in Spanish: short sentences, common words, one idea per sentence. He is an engineer and wants to understand everything fully. Everything in the repo is in English.
- His questions, comments and preferred fixes are a conversation: answer and propose, then edit once he says to. Commit and push only on his word.
- When a decision is ready to be made, explain before asking: what the thing is, a small example, what the source says. Then the options and a recommendation, at most 4 questions a round.
- When he explores an idea or a doubt with `/explore`, ask the way that skill says: one open question, without options.
- He is here to learn why a skill is written the way it is, not only to receive the result.

## Writing a skill

- Before writing or changing a skill, this file or `docs/plan.md`, read the `writing-for-agents` skill in `skills/writing-for-agents/`.
- A skill here serves any project. What belongs to one stack goes in a skill for that stack; what belongs to one project stays in that project's `AGENTS.md` or `CODING_STANDARDS.md`.
- Skills work in any coding agent, not only Claude Code. Enforcement goes in checks and git hooks before a hook of one tool.
- To use a skill of this repo while working here, link it: `ln -s ../../skills/<name> .claude/skills/<name>`. A copy made with `npx skills add` would go out of date.
- A skill keeps the name of its original, because skills call each other by name. The setup skill and the map skill get new names.
- When a skill is reviewed or takes a change from its original, update its row in `UPSTREAM.md` in the same change.

## Reference material

`reference/` is on this computer only (gitignored, so a search that respects `.gitignore` skips it).

- The originals. `UPSTREAM.md` says where they are and how to get them on another computer.
- `reference/README.md`: what else is in the folder, and which notes show how Franco works for each skill. Read it before step 2 of "Each skill" in `docs/plan.md`. The projects it names stay out of the repo and its issues.
