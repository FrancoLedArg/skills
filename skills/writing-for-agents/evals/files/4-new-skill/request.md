I want a skill called `plan-release`. I am the only one who starts it, by typing its name. We use Claude Code and Codex.

It reads the closed tickets since the last release tag and writes `docs/releases/<version>.md`.

- It works out by itself how to group the tickets into sections, but anything that breaks the API always goes in the first section. I want to see two ways of grouping them and which one it prefers before it writes the file.
- Every ticket has to be in the file. Last time it left out three.
- It must not create the tag. I create it by hand, because the tag starts the deploy.
- Somebody has to approve the text before it is published. We have not agreed who.
