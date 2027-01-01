# Upstream

Where each skill comes from in [mattpocock/skills](https://github.com/mattpocock/skills), and the last commit of his whose changes were read for it.

Franco worked with his skills as they were at `4ae2317` (2026-10-31), except `implement`, which he edited. A skill with no commit under "Read up to" is not reviewed yet: start from his latest version, and show Franco what changed since `4ae2317`.

| Skill | Matt's folder | Read up to |
| --- | --- | --- |
| `writing-for-agents` | `skills/productivity/writing-for-agents` | `558baad` |
| `grilling` | `skills/productivity/grilling` | |
| `grill-with-docs` | `skills/engineering/grill-with-docs` | |
| `domain-modeling` | `skills/engineering/domain-modeling` | |
| `to-spec` | `skills/engineering/to-spec` | |
| `to-tickets` | `skills/engineering/to-tickets` | |
| `tdd` | `skills/engineering/tdd` | |
| `implement` | `skills/engineering/implement` | |
| `implement-spec` | `skills/engineering/implement-spec` | |
| `code-review` | `skills/engineering/code-review` | |
| `retro` | `skills/engineering/retro` | |
| `wait-what` | `skills/productivity/wait-what` | |
| `prototype` | `skills/engineering/prototype` | |
| `research` | `skills/engineering/research` | |
| `pr` | `skills/engineering/pr` | |
| `codebase-design` | `skills/engineering/codebase-design` | |
| `improve-codebase-architecture` | `skills/engineering/improve-codebase-architecture` | |
| `wayfinder` | `skills/engineering/wayfinder` | |
| new name to pick | `skills/engineering/setup-matt-pocock-skills` | |
| new name to pick | `skills/engineering/ask-matt` | |

`explore` has no original. It was written from Franco's conversations (#13). `wayfinder` is the closest one: when it changes, look for ideas that serve `explore`.

## Reading the changes

The clone is in `reference/matt-skills/`, which git ignores. On another computer: `git clone https://github.com/mattpocock/skills reference/matt-skills`.

1. `git -C reference/matt-skills pull --ff-only`
2. For each skill, list what is new since its commit: `git -C reference/matt-skills log -p <commit>..HEAD -- <folder>`. A folder that is gone was renamed or removed: `git -C reference/matt-skills log --stat -- <folder>` shows which.
3. Explain each change to Franco: what it does and the problem it solves (the commit or its pull request often says). He adopts it, adapts it or leaves it.
4. Set "Read up to" to the commit read, also when nothing was taken, and add what was left and why under **Left out**.

## Left out

**`writing-for-agents`**

- Leading words, as a technique to save words: a term that replaces the instruction leaves the agent to guess it, and a person can't audit it. Known terms stay as names.
- The names of Matt's theory (context load, cognitive load, information hierarchy, legwork, sediment, sprawl): what they ask for is written as rules.
