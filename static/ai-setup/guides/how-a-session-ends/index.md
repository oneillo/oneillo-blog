# How a session ends

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/how-a-session-ends/
- Last updated: 2026-12-21

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/how-a-session-ends/.

Shows how a session saves project state, keeps what was learned, and commits its changes so the next session knows where to pick up.

The Workspace rules, a file of shared guidelines that every session follows, set the habits behind a good ending. Each project folder has a `context.md` file, which a new session reads first. Constraints and decisions go into it as soon as Orlando states them, so they aren't lost if a long conversation gets condensed.

When the work is done, Orlando types `/close-shop` or asks to close shop. This starts the Close shop skill (a skill is a saved set of instructions), which works in three steps.

## Save where things stand

First, Close shop follows the Save session skill for each project the session changed. Save session reviews the conversation and writes or updates `context.md`: the goal, constraints, current state, key decisions, next steps, and open questions. It checks the files before saying something is done, and it keeps the note short.

Close shop then moves anything that will stay true after the project ends, such as reference material or finished notes, into the knowledge base (Orlando's long-term collection of notes).

For those new or changed notes, it follows the Connect skill. Connect links them to concept notes, which each gather the sources on one idea. It can also create a concept note when an idea now recurs, and add links across subject areas.

## Keep the lessons

Second, Close shop looks for moments when Orlando corrected the approach, repeated himself, or confirmed that an unusual approach worked. A standing rule belongs in a rule file. A lesson goes into Claude Code's auto memory, which later sessions read as background.

The Process feedback skill is not one of Close shop's steps. It runs as part of `/tune-setup`, or when Orlando asks. It reviews the saved memories and proposes which to keep, move into a rule file or skill, turn into an automatic check, merge, or delete. It waits for his input before changing anything.

## Commit

Third, Close shop commits the session's changes to local version history. It saves only what this session touched, and asks about leftover changes from elsewhere.

At the end, Orlando gets a short report of what was committed, and a project folder whose `context.md` tells the next session where to pick up.

## The pieces it joins

- [Save session](https://oneillo.com/ai-setup/skills/save-session/)
- [Close shop](https://oneillo.com/ai-setup/skills/close-shop/)
- [Process feedback](https://oneillo.com/ai-setup/skills/process-feedback/)
- [Connect](https://oneillo.com/ai-setup/skills/connect/)
- [Workspace rules](https://oneillo.com/ai-setup/rules/workspace/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
