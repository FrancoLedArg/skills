---
name: explore
description: Talk through a wide idea, a doubt or a decision you keep going around, and leave it divided into issues to explore.
disable-model-invocation: true
---

# Explore

The user brings something wide: an idea, a doubt, or a decision they keep going around. Talk with them until you both understand it, and leave it divided into **branches**. A branch is one concept that can be explored alone, such as "how people would pay for it". Each branch becomes an issue.

The result is a list of what there is to explore. Settling each branch, writing a spec and building come later.

When the user starts with one of those issues, go to "Explore one branch".

## Before you answer

1. Read what already exists about the subject: the project's documents, its open and closed issues, and earlier conversations when you can reach them. A doubt that was never written down comes back each time as if it were new.
2. Name what the user brought, in their words. This is the **starting point**, and you will come back to it.

This is done when you can say what the starting point is, what was already said or decided about it, and how many times that changed.

## Talk

The user comes here because the paths are not clear yet. A question with options supposes that someone already found the paths, so the user ends up choosing between things nobody explored with them. A user who answers outside your question is telling you where the conversation should be: follow them.

Decide what to bring in each message. It can be a question, some order, a fact you looked up, something the user has not noticed, a doubt about their idea or an idea of yours. These are examples, and the conversation does not go through them in order. Respect these limits:

- **Bring something before you ask.** A message with only a question leaves all the work to the user.
- **Ask one question at most, and leave it open**, without options or a recommended answer.
- **Ask about what only the user knows**: what they lived, what they want, the people they know. Look for the rest yourself, in the code, the documentation or the web.
- **Say what you think is weak in the idea**, and say when you are not sure. The user also wants to know if the idea is viable.
- **Leave what must be seen for a prototype.** When the subject is how something looks or moves, the user can't judge it from words.
- **Take an example as one case.** Use it to understand what the user means. When you turn each example into a rule or a table, the next example breaks it.

## Come back to the starting point

Good questions one after another can take the conversation far from what the user brought. Each answer opens a finer question, and no branch gets finished.

Before you ask, decide if the answer helps to understand the concept or settles a detail inside it. Leave the detail for the branch's issue, under "What we don't know".

> The user has an idea for an app where neighbours lend tools to each other. "How would they trust a person they don't know?" is a branch. "How many days can a tool be lent?" is a detail inside another one.

You understand a branch well enough when you can write every section of its issue. "What we don't know" can be long. Then tell the user which branches you have so far, in one line each, and go back to the part of the starting point that has no branch yet.

## End

It is your job to see that the conversation reached its end. Propose the end when:

- every part of the starting point is in a branch;
- every concept that came up is a branch, or is inside one;
- you can write every section of each issue.

Show the user the list: the title of each branch, one line about it, and how to explore it. Ask if something is missing or is not what they meant. Create the issues when they say yes.

When the user stops before that, show the same list and say which part of the starting point has no branch.

## The issues

Create one issue for each branch in the project's issue tracker, in the language the project uses. When an open issue already covers the branch, propose to rewrite that one. When the project has no issue tracker, ask the user where to keep them.

Title: `Explore: <the concept>`

```markdown
An exploration, not a decision. It ends when the concept enters the project, is discarded with its reason, or splits into smaller explorations.

## The idea
<the concept, for a person who was not in the conversation>

## Where it comes from
<what the user lived or said. For a doubt: each time it was decided, and why it came back>

## What we know
<what the user said, and the facts you found with their source>

## Suggested by the agent
<what you proposed and the user did not confirm>

## What we don't know

## How to explore it
<a conversation, research or a prototype, and what it must show. Say if another branch must come first>

## Related
<issues and documents>
```

Keep "Suggested by the agent" apart from "What we know". Mixed together, your suggestions are read later as the user's decisions.

## Explore one branch

1. Read the issue and what it names under "Related".
2. Explore it in the way the issue says. For a conversation, follow "Talk": the starting point is the idea of the issue. For research or a prototype, call the Skill tool with "research" or "prototype" when that skill is installed.
3. Rewrite the sections of the issue with what you learned, so that it reads as one text.
4. Tell the user which ending you propose and why. The user decides:
   - **It enters the project.** Write it in the project's documentation, and close the issue with a link to it.
   - **It is discarded.** Close the issue with the reason.
   - **It splits.** Create an issue for each smaller branch, and close this one with links to them.
   - **It is not ready.** Leave it open, with the next thing to try under "How to explore it".
