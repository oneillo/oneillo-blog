# How work runs while I'm away

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/while-im-away/
- Last updated: 2026-12-21

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/while-im-away/.

Shows how the Mac stays awake, how planned and scheduled work starts and keeps going, and how to see what happened when you come back.

Work can carry on while Orlando is away from his Mac. Three pieces cover it: the Global rules, the Relay skill, and the Heartbeat skill. A skill is a set of instructions Claude Code follows for a particular kind of job.

## Keeping the Mac awake

The Global rules apply to every Claude Code session and agent. When Orlando steps away, works with a session from his phone over Remote Control, or leaves a job running unattended, the session must keep the Mac awake without being asked. It holds that only while it works. The screen may still turn off.

## Running a plan

The Relay skill handles a long work list. Orlando first agrees to a plan, written in a file called `roadmap.md` and cut into batches. A fresh session, called the lead, takes one batch. It hands items to builder agents, merges their work, runs the project's checks, and has a fresh reviewer read the result. It delivers the work if the roadmap allows that without asking, writes it up, and starts the next lead.

Progress lives in the project's files and version history, not in any session's memory, so a stopped batch can be picked up later. Decisions don't wait for Orlando: the lead follows the recommendation in the roadmap unless he has answered. The script that starts each lead also keeps the Mac awake for as long as that lead runs.

## Running on a schedule

The Heartbeat skill manages a scheduler on the Mac. Orlando asks for something to run regularly, and it becomes a job. A job can have a free check that looks for work before any agent session starts. A keep-awake switch lets scheduled jobs run while he is away.

The two connect through a watchdog job. If it watches a relay that is switched on and the lead has gone away, it can start a fresh one once usage limits allow.

## Coming back

- **During the work:** relay leads normally run with Remote Control on, so Orlando can watch and steer from his phone. A session on Remote Control sends a push notification when something is ready for him or blocked on him.
- **After a relay:** the roadmap's Log says what each batch built, what was left and why, which calls were made for him, and what to try by hand.
- **For scheduled jobs:** the scheduler can show the latest runs, each job's last and next run, and whether anything needs him.

## The pieces it joins

- [Relay](https://oneillo.com/ai-setup/skills/relay/)
- [Heartbeat](https://oneillo.com/ai-setup/skills/heartbeat/)
- [Global rules](https://oneillo.com/ai-setup/rules/global/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
