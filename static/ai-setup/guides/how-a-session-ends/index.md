# How a session ends

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/how-a-session-ends/
- Last updated: 2026-12-04

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/how-a-session-ends/.

Shows how a session saves where a project stands, files what will last, turns corrections into lessons, and commits before it ends.

A working session should not end with its lessons trapped in the chat. This setup closes a session in a set order, so the next one can start clean.

The habits behind this come from the Workspace rules, which every agent follows. They cover when to ask, where files go, how git history is kept, and how feedback is logged. The skills below put those habits into steps.

## Save where the project stands

The Save session skill runs first, with `/save-session`. It finds the project folder the session worked on, then writes or updates a `context.md` file at its root. That file holds the goal, the constraints, the current state, the key decisions, the next steps, and the open questions.

If the file already exists, the skill reads it and merges, so earlier decisions are kept. It checks the files before it says anything is done, and it keeps the text short, because a future session reads it at the start.

## Wrap up the session

The Close shop skill, run with `/close-shop`, does the wrap-up in three steps. Step one runs Save session for each project the session changed. Then it moves anything that will stay true after the project ends into the knowledge base, checks it, and notes the move in `context.md`.

Step two checks that corrections from the session are saved as feedback memories. Step three commits the session's changes in each local git repo, only the files this session touched.

## Link what was added

The Connect skill runs from Close shop for the notes it added. It links each new note to the concept notes it discusses. It creates a concept note only when an idea recurs across at least two sources. It also adds links between areas when the connection is real.

## Turn corrections into lasting lessons

The Process feedback skill, run with `/process-feedback`, comes later. It reads every saved memory and suggests one action for each. A memory might stay, move into a rules file, an agent, or a skill, become a hook, merge with another, or be deleted. Nothing changes until Orlando agrees.

## What you get

A project folder with a current `context.md`, durable knowledge filed and linked, corrections saved, and the changes committed. The next session reads that file first and knows where to pick up.

## The pieces it joins

- [Save session](https://oneillo.com/ai-setup/skills/save-session/)
- [Close shop](https://oneillo.com/ai-setup/skills/close-shop/)
- [Process feedback](https://oneillo.com/ai-setup/skills/process-feedback/)
- [Connect](https://oneillo.com/ai-setup/skills/connect/)
- [Workspace rules](https://oneillo.com/ai-setup/rules/workspace/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
