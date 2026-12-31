# Skill mechanics

What changes when the document is a skill. The rules for the text itself are in [`SKILL.md`](SKILL.md).

## Who can start the skill

Choose one of the two for each skill.

| | The agent can start it | Only the user can start it |
| --- | --- | --- |
| Who starts it | The agent, another skill, or the user | The user, by typing its name |
| Choose it when | The agent must find it without help, or another skill calls it | It is only ever started by hand |
| What it costs | Its description is loaded in every session | The user has to remember that it exists |
| `description` | What the skill does, then "Use when" and each case that needs it | One line for a person, without "Use when" |
| Claude Code | Nothing to add | `disable-model-invocation: true` in the frontmatter |
| Codex | No `policy` in `agents/openai.yaml` | `allow_implicit_invocation: false` under `policy` in `agents/openai.yaml` |

The frontmatter is the block between the two `---` lines that open `SKILL.md`.

When only the user can start the skill, set it for Claude Code and for Codex, so that both behave the same.

Every skill has an `agents/openai.yaml` in its folder. This is the one of a skill that only the user can start:

```yaml
interface:
  display_name: "Implement"
  short_description: "Build work from a spec or tickets"
policy:
  allow_implicit_invocation: false
```

## Writing the description

This is for a skill that the agent can start. The agent decides from the description alone whether to load it.

- Name each case once. "Build a form" and "create a form" are the same case.
- Use the words the user types when they need the skill.
- Say what the skill is for, and leave how it works to the body.

## Calling another skill

- Write the call as an order: `Call the Skill tool with "grilling"`. A name alone, such as `/grilling`, may be read as a mention.
- The tool takes one skill in each call. For two skills, write: `Call the Skill tool twice, for "grilling" and "domain-modeling"`.
- A skill can call only the skills that the agent can start. For one that only the user can start, write: "Tell the user to run `/setup`".
- When two skills need the same rules, put the rules in a third skill that the agent can start, and call it from both. A link to a file of another skill breaks when only one of them is installed.

## When to split a skill

Keep one skill unless one of these is true:

- Another skill, or the agent by itself, needs only some of its rules.
- You saw the agent rush a step to reach the next ones. Move the next steps to another file, and tell the agent to start a subagent that reads that file and does them. The first agent then never sees them.

## A map of the skills

When the user says they can't remember which skill to use, propose one more skill that only the user can start. It lists the others and says when to use each.
