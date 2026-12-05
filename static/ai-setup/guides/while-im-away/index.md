# How work runs while I'm away

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/while-im-away/
- Last updated: 2026-12-04

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/while-im-away/.

Shows how the keep-awake rule, the Relay skill, and the Heartbeat skill keep work going when nobody is at the computer, and how Orlando finds out what happened.

Work can keep going while Orlando is away because a few pieces each cover one job: staying awake, running a long plan, and running on a schedule.

## Staying awake

The Global rules say that when he steps away, or a job runs unattended, a session keeps the Mac awake without being asked. This Mac sleeps after one idle minute, so each session holds its own hold with `caffeinate` for as long as it works. When the work is done, it lets go and starts a short five-minute hold, so its last reply finishes. The same rules say to send a push notification when work is ready for him or blocked on him, but never for routine progress.

## Running a plan

The Relay skill runs a project's `roadmap.md`, cut into batches, without him at the computer. A fresh session leads one batch. It briefs up to three builders, merges their work, runs the project's checks, and has a fresh reviewer read the result. Then it delivers, writes up what happened, and starts the next session.

State lives in the roadmap, a context file, and git, not in any session's memory. So a power cut or a usage limit is not the end: starting again picks up the batch left running. Decisions that are his sit in the roadmap with a recommendation, and the session follows it unless he has answered. Each session also keeps the Mac awake for as long as it lives.

He steers from the Controls at the top of the roadmap. Setting Relay to off, or naming a batch to stop after, ends the relay cleanly.

## Running on a schedule

The Heartbeat skill adds jobs that run on a timer. Each job is one file with a `when` setting, such as every 30 minutes or daily at a set time. A job can also have a `check`, a cheap command that says whether there is work. Only if there is does a capped agent session start, so a quiet day costs almost nothing.

One job is a relay watchdog. If a relay is on and its lead has gone away, the watchdog restarts it. That is what keeps a long plan moving overnight.

## Finding out what happened

When he comes back, he has three places to look:

- The roadmap's Log has what each finished batch did, what was left, and what he should try by hand.
- `--status` on the relay shows each batch and whether a lead is running.
- `heartbeat log` shows the latest scheduled runs, and `heartbeat doctor` says whether the heartbeat is working.

## The pieces it joins

- [Relay](https://oneillo.com/ai-setup/skills/relay/)
- [Heartbeat](https://oneillo.com/ai-setup/skills/heartbeat/)
- [Global rules](https://oneillo.com/ai-setup/rules/global/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
