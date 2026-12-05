# How the setup improves

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/how-the-setup-improves/
- Last updated: 2026-12-04

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/how-the-setup-improves/.

Shows how corrections become lessons, reviewed and turned into setup changes, then checked against the current version before Orlando's OK puts them in place.

This setup is meant to get better over time without getting worse. It does that with a loop. Each step hands something to the next, and nothing changes until Orlando says so.

## Corrections become lessons

It starts in ordinary sessions. When Orlando corrects Claude, the correction is saved as a `feedback` memory. It applies from the next session on its own. Over time these memories pile up, and every memory index line loads in every session, so they need a review.

## The Process feedback skill reviews them

The Process feedback skill, started with `/process-feedback`, reads every saved memory, both the workspace's and each agent's. For each one, it suggests a single action. The memory can stay where it is, move into a rules file, an agent definition, or a skill, become a hook, merge with a similar memory, or be deleted. It leans toward the narrowest place that fully covers the lesson, and toward merging and deleting, because every line costs context.

It shows only the memories it would change and waits for Orlando's input before it touches anything. Then it applies what was agreed.

## The Tune setup skill turns lessons into changes

The Tune setup skill, started with `/tune-setup`, runs the memory review as part of its work. It also researches current Anthropic guidance and checks the rules, skills, and agents against it. It then writes a page of proposals, ranked by value. Each one says what to change, why, the expected effect, and the risk. It changes nothing itself.

## The Evals skill checks a change

Once Orlando and a session have decided on a specific change, the Evals skill checks it. It never looks for changes on its own. The Evals tool has the current version and the changed version answer the same cases. A blind panel of three AI judges compares the answers. Orlando gets a one-page verdict on whether the change is no worse than what runs now.

## Orlando's OK

The checks never replace anything. Whatever the verdict, the change goes in only when Orlando says so in his own words. Until then, the current version keeps running.

## The pieces it joins

- [Process feedback](https://oneillo.com/ai-setup/skills/process-feedback/)
- [Tune setup](https://oneillo.com/ai-setup/skills/tune-setup/)
- [Evals](https://oneillo.com/ai-setup/skills/evals/)
- [Evals](https://oneillo.com/ai-setup/evals/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
