---
title: "How work runs while I'm away: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-21
summary: "AI-written: Shows how the Mac stays awake, how planned and scheduled work starts and keeps going, and how to see what happened when you come back."
heading: "How work runs while I'm away"
linkTitle: "How work runs while I'm away"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/guides/while-im-away.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">Shows how the Mac stays awake, how planned and scheduled work starts and keeps going, and how to see what happened when you come back.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-21">2026-12-21</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

Work can carry on while Orlando is away from his Mac. Three pieces cover it: the Global rules, the Relay skill, and the Heartbeat skill. A skill is a set of instructions Claude Code follows for a particular kind of job.

## Keeping the Mac awake

The Global rules apply to every Claude Code session and agent. When Orlando steps away, works with a session from his phone over Remote Control, or leaves a job running unattended, the session must keep the Mac awake without being asked. It holds that only while it works. The screen may still turn off.

## Running a plan

The Relay skill handles a long work list. Orlando first agrees to a plan, written in a file called <code>roadmap&#46;md</code> and cut into batches. A fresh session, called the lead, takes one batch. It hands items to builder agents, merges their work, runs the project's checks, and has a fresh reviewer read the result. It delivers the work if the roadmap allows that without asking, writes it up, and starts the next lead.

Progress lives in the project's files and version history, not in any session's memory, so a stopped batch can be picked up later. Decisions don't wait for Orlando: the lead follows the recommendation in the roadmap unless he has answered. The script that starts each lead also keeps the Mac awake for as long as that lead runs.

## Running on a schedule

The Heartbeat skill manages a scheduler on the Mac. Orlando asks for something to run regularly, and it becomes a job. A job can have a free check that looks for work before any agent session starts. A keep-awake switch lets scheduled jobs run while he is away.

The two connect through a watchdog job. If it watches a relay that is switched on and the lead has gone away, it can start a fresh one once usage limits allow.

## Coming back

- **During the work:** relay leads normally run with Remote Control on, so Orlando can watch and steer from his phone. A session on Remote Control sends a push notification when something is ready for him or blocked on him.
- **After a relay:** the roadmap's Log says what each batch built, what was left and why, which calls were made for him, and what to try by hand.
- **For scheduled jobs:** the scheduler can show the latest runs, each job's last and next run, and whether anything needs him.

## The pieces it joins

- <a href="/ai-setup/skills/relay/">Relay</a>
- <a href="/ai-setup/skills/heartbeat/">Heartbeat</a>
- <a href="/ai-setup/rules/global/">Global rules</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
