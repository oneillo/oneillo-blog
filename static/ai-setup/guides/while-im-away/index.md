# How work runs while I'm away

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/while-im-away/
- Last updated: 2026-12-13

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/while-im-away/.

Shows how the keep-awake rule, the Relay skill, and the Heartbeat skill keep work going while you are away, and how you see what happened.

Work can keep going while nobody sits at the Mac. Three pieces make that happen, and each does a different job.

## Keeping the Mac awake

The Global rules say what to do first. When Orlando steps away, works over Remote Control, or a job runs unattended, a session keeps the Mac awake without being asked. It does this with `caffeinate -ims`, either around one long job or in the background for as long as the session lives. The display may sleep. When the work is done, the session stops its own hold. The rules also say never to switch off the heartbeat's keep-awake in the middle of a turn.

## Running a plan with the Relay skill

The Relay skill runs a project's `roadmap.md` while Orlando is away. The roadmap is cut into batches. A fresh Claude Code session, called a lead, takes one batch. It briefs builders, merges their work, runs the project's checks, and has a fresh reviewer read the result. Then it delivers, writes up what happened, starts the next lead, and ends.

Each batch gets a new session because state lives in `roadmap.md`, `context.md`, and git, not in a session's memory. A relay that stops partway, from a power cut or a usage limit, picks up from those files.

The roadmap's Controls decide whether the relay is on, and Orlando can change them at any time. Each lead also starts its own keep-awake hold, so the Mac stays up for as long as that lead runs.

## Scheduled work with the Heartbeat skill

The Heartbeat skill manages jobs that run on a schedule. Each job is a small file with a `when`, an optional free `check` that says whether there is any work, and a checklist for the agent. If the check finds nothing, no agent starts. The Heartbeat skill can also switch keep-awake on or off, so jobs and the relay watchdog keep running while Orlando is away.

The relay watchdog is one such job. It watches relay folders and restarts a relay that is on when its lead has gone away.

## Finding out what happened

The roadmap's Log holds what each finished batch did, and git holds the work itself. `start-lead.sh <project folder> --status` shows each batch's status and whether a lead is running. For scheduled jobs, `heartbeat status` shows each job's last and next run, `heartbeat log` shows the latest runs, and `heartbeat doctor` names anything that needs attention.

## The pieces it joins

- [Relay](https://oneillo.com/ai-setup/skills/relay/)
- [Heartbeat](https://oneillo.com/ai-setup/skills/heartbeat/)
- [Global rules](https://oneillo.com/ai-setup/rules/global/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
