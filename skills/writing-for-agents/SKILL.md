---
name: writing-for-agents
description: Rules for writing instructions that agents follow. Use when writing, changing or reviewing a skill, an AGENTS.md or CLAUDE.md, coding standards, or another document that tells agents how to work.
---

# Writing for agents

The reader is an agent that acts on the text. Its intelligence is for solving the task, not for guessing what a rule means. A person must also be able to audit the text: read a rule and say exactly what it asks for.

When the document is a skill, also read [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md). It says how to set who can start the skill, how one skill calls another, and when to split a skill in two.

## Ask the user first

The user settles what the document asks for. A question is open when:

- the text needs something the user has not said, such as a number, the reason for a rule, which of several things replaces a banned one, or what a decision must hand back;
- you can't tell what an existing rule asks for;
- you can't tell whether the user settled something or wants the agent to work it out.

**When the user can answer, ask before you write.** Put every open question in one message. For each one, give the options and the one you recommend. Change no file until the user has answered them all.

**When nobody can answer**, such as in a subagent or in a run without a person, write only what is settled. Leave out each rule with an open question, and hand the questions back to whoever started you.

## Rules, decisions and checks

Each instruction is one of these three. Facts, reasons and pointers go next to the instruction they help with.

**A rule** is something the user has settled. Write it so that two different models read it and do the same thing. Say:

- what to do;
- when to do it;
- how to know it is done;
- the problem it prevents, in one line, when the rule does not show it.

| Leaves room to interpret | Says what to do |
| --- | --- |
| Keep helpers to a minimum. | Write code where it is used. Create a function when a second place needs the same code. |
| Review the changes well. | Read every changed file. For each broken rule of `CODING_STANDARDS.md`, report the file, the line and the rule. |

**A decision** is something the user wants the agent to work out during the task. Start it with "Decide", so that it does not read like an unclear rule. Say:

- what the agent must decide;
- the limits it must respect;
- what it must hand back, such as one answer, or two options and a recommendation.

> Decide how to split the feature into tickets. Each ticket must work without the ones after it. Give the user two options and recommend one.

**A check** is a script, a lint rule, a test or a git hook that finds the mistake and stops the work. An agent can ignore a text, but it can't get past a failing check. When a check already finds the mistake, write no rule. When a new check could find it, propose the check to the user in place of the rule. Build it when the user says yes. Write the rule as text when the user says no.

## Words

- **Describe the situation first, then give the order.** "When an action receives an ID, look for the row first. If there is none, return an error."
- **Name the real thing**: "code", "test", "file", "the agent that reviews". A sentence such as "a piece must earn its place" makes the reader guess what a piece is.
- **Use common words and short sentences**, with one idea in each.
- **Use a technical term when it is the real name of the thing**, such as "migration" or "root cause". When the project invented the term, say what it means in one sentence the first time. After a term, still say what to do.
- **Add a short example** when the rule describes a kind of thing instead of naming it.
- **Name a file to copy** when the project already has code or a document that follows the rule well. Give its path and say what to copy from it: "`src/data/orders.ts` is the example for a list: the permission first, then the filter, then the queries."
- **Say what to do, instead of what to avoid.** Write a ban ("never", "do not") only when doing it once causes harm that is hard to undo, such as lost data or a leaked secret. Put the right action next to it: "Apply migrations with `pnpm db:migrate`. Never use `drizzle-kit push`: it can delete data."

## Where each text goes

The **main file** is the one the agent opens first: `AGENTS.md` for the whole project, `SKILL.md` in a skill, `CODING_STANDARDS.md` for the standards.

- **What every task needs** goes in the main file.
- **What only some tasks need** goes in another file, with a pointer in the main file.
- **A rule, its limits and its exceptions** go together, under one heading.
- **Each rule is written in one place.** Other documents point to it, so that a change is one edit.

A **pointer** is a line that names a document and says when to read it. The agent decides from that line alone whether to open the document. Write what the document holds and each case that needs it: "`docs/running-the-app.md`: how to start the app, its database and its tests. Read it before you run any of them."

`AGENTS.md` and `CLAUDE.md` are loaded in every session, and they take attention from every task. Put there only pointers and what every session needs.

When the agent must do actions in order, write them as numbered **steps**. End each step with a result that someone else could verify. With an end such as "understand the code", the agent stops too early. Make the result cover everything: "every changed table is listed", not "list the changes".

## What to leave out

- **What the agent does without being told**, such as "write clean code".
- **What one look at the project shows**, such as the scripts in `package.json`. A copy goes out of date. Write what the project does not show: a habit, the reason for a choice, a trap.
- **What is no longer true.**
- **What does not help with the document's job.**

Delete the whole sentence. When only half of a sentence is wrong, rewrite it.

## Changing a document

Sentences added one at a time end up repeating each other, and the section gets hard to follow. So when you change a section:

1. Read the whole section and list its rules.
2. Rewrite the section as one text, with the change in it.
3. Find each rule of your list in the new text. Tell the user about every rule you removed or whose meaning changed.

## Test the text

You know what you meant, so you can't see what the text leaves out. Test a new document, and each rule or decision whose meaning you changed. A change of wording that keeps the meaning needs no test.

1. Write one concrete case for each, and the action you expect. A decision passes when the agent decides what you asked, respects the limits and hands back what you asked for. Two agents may choose differently and both pass.
2. Start two agents with a fresh context, on two different models. When only one model is available, use it for both and tell the user. Give each agent the document, the files it points to and the cases, without the actions you expect. Ask what exactly it would do in each case, and which sentences can be read in two ways.
3. Compare the answers with the actions you expected. Rewrite each rule or decision where an answer differs, and each sentence whose second reading leads to a different action.
4. Test what you rewrote again, with fresh agents.

The text is done when both agents give the expected action in every case and step 3 leaves nothing to rewrite.
