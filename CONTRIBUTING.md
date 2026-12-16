# Contributing

pio-plan-ner is a personal project and a learning project. The owner designs
the architecture and writes the documentation by hand, to understand every
part of the app and to be able to debug it without AI help. The rules below
protect that goal.

## Language and naming

- File names, folder names, identifiers, code comments and commit messages
  are in English.
- Keep comments short and technical. Explain why, not what.
- Avoid filler and marketing words ("robust", "seamless", "leverage",
  "comprehensive") and emoji in code and docs.

## Use of AI tools in this repository

AI tools are allowed, but only inside clear limits.

### Allowed

- Asking AI to explain code, concepts, errors or documentation.
- Asking AI to review your own code or design and point out problems.
- Asking AI questions while you write the code yourself.

### Allowed only on your explicit request

An AI agent may change files only after you give it a direct instruction
such as "Write code", "Create file X" or "Edit file X". This rule is also
written for the agents themselves in `AGENTS.md` and `CLAUDE.md`. Do not
remove or weaken those files.

When you do ask an AI to write code:

- ask for one small, clearly described change at a time
- read and understand every line before you commit it; if you cannot explain
  a line, do not commit it
- you are responsible for the code, not the tool

### Git actions are for humans only

Only a human may commit, create pull requests or merge. AI tools may not
run any git action that writes (add, commit, push, pull, fetch, merge,
rebase, reset, branch or tag changes, stash), and may not create, approve
or merge pull requests, even when asked. They may run read-only commands
such as `git status`, `git log` and `git diff`, explain which commands to
run, and help you understand and resolve merge conflicts. You run the
commands.

- Do not ask an AI tool to commit, push, open a pull request or merge for you.
- Do not use tool features that do this automatically (auto-commit,
  auto-merge, "ship" or similar commands, bots that open pull requests).
- Commits must not contain AI attribution such as `Co-Authored-By` trailers
  for AI tools. You wrote the commit and you are responsible for it.

### Not allowed

- Letting an agent work on its own in this repository (autonomous or
  "auto-accept" modes, background agents that edit files without a direct
  instruction for each task).
- Letting an AI tool commit, push, open or merge pull requests.
- AI-generated content in `docs/`. The documentation is written by hand.
  AI may review it and comment on it, but not write it.
- Committing AI output you have not read.
- Pasting secrets, keys or personal data into AI tools.

### Pull requests

If a pull request contains code written with AI help, say so in the
description and name the parts. This makes review and later debugging easier.
