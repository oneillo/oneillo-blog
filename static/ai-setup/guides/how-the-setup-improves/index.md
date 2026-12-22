# How the setup improves

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/how-the-setup-improves/
- Last updated: 2026-12-21

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/how-the-setup-improves/.

Shows how corrections become lessons, lessons become proposed changes, and changes get checked before the person's OK puts them in place.

This setup improves through a loop: corrections are kept, reviewed, turned into proposals, and tested. Nothing is changed without Orlando's OK.

## Keeping lessons

It starts when Orlando corrects something during a session. A standing rule goes straight into a rule file, meaning a file of instructions that sessions follow. A lesson goes into Claude Code's auto memory, as a `feedback` memory. Later sessions read it as background.

## Reviewing them

Those memories would pile up, and every line in the memory index loads in every session. The Process feedback skill (a skill is a saved set of instructions for a task) keeps that in check. It reads the memory files and picks one action for each one it would change: merge it, delete it, or promote it somewhere stronger, such as a rule file, an agent definition, a skill, or a hook (an automatic check). The rest stay as memories. It shows the proposed changes and waits for Orlando's input before touching anything.

## Proposing changes

The Tune setup skill takes a wider view, and runs the memory review as part of it. It reads Anthropic's current guidance, keeps a file of lessons from this setup, and checks the rules, skills, agents, and other parts against both. It also questions past decisions, so removing things counts as much as adding them. What comes out is a ranked list of proposals, each with what to change, why, the expected effect, and the risk. Nothing changes until Orlando approves specific ones.

## Checking a change

Once a change to an agent, its model or effort, or an instruction file has been decided on, the Evals skill can check it when Orlando asks. It never goes looking for changes itself. It drafts test cases, makes the changed version as a separate copy that isn't live, and gives the cost before running.

It runs the check with the Evals tool, which checks that a change to an AI agent is no worse than the current one, using blind comparisons by three AI judges and a one-page verdict. The skill then hands Orlando that page as it is.

## The OK

The verdict does not replace anything. Orlando decides, in his own words, whether the new version takes over. Until then, the current one stays.

## The pieces it joins

- [Process feedback](https://oneillo.com/ai-setup/skills/process-feedback/)
- [Tune setup](https://oneillo.com/ai-setup/skills/tune-setup/)
- [Evals](https://oneillo.com/ai-setup/skills/evals/)
- [Evals](https://oneillo.com/ai-setup/evals/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
