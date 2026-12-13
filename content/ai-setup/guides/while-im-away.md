---
title: "How work runs while I'm away: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-13
summary: "AI-written: Shows how the keep-awake rule, the Relay skill, and the Heartbeat skill keep work going while you are away, and how you see what happened."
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

<div class="post-description">Shows how the keep-awake rule, the Relay skill, and the Heartbeat skill keep work going while you are away, and how you see what happened.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-13">2026-12-13</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

Work can keep going while nobody sits at the Mac. Three pieces make that happen, and each does a different job.

## Keeping the Mac awake

The Global rules say what to do first. When Orlando steps away, works over Remote Control, or a job runs unattended, a session keeps the Mac awake without being asked. It does this with <code>caffeinate &#45;ims</code>, either around one long job or in the background for as long as the session lives. The display may sleep. When the work is done, the session stops its own hold. The rules also say never to switch off the heartbeat's keep-awake in the middle of a turn.

## Running a plan with the Relay skill

The Relay skill runs a project's <code>roadmap&#46;md</code> while Orlando is away. The roadmap is cut into batches. A fresh Claude Code session, called a lead, takes one batch. It briefs builders, merges their work, runs the project's checks, and has a fresh reviewer read the result. Then it delivers, writes up what happened, starts the next lead, and ends.

Each batch gets a new session because state lives in <code>roadmap&#46;md</code>, <code>context&#46;md</code>, and git, not in a session's memory. A relay that stops partway, from a power cut or a usage limit, picks up from those files.

The roadmap's Controls decide whether the relay is on, and Orlando can change them at any time. Each lead also starts its own keep-awake hold, so the Mac stays up for as long as that lead runs.

## Scheduled work with the Heartbeat skill

The Heartbeat skill manages jobs that run on a schedule. Each job is a small file with a <code>when</code>, an optional free <code>check</code> that says whether there is any work, and a checklist for the agent. If the check finds nothing, no agent starts. The Heartbeat skill can also switch keep-awake on or off, so jobs and the relay watchdog keep running while Orlando is away.

The relay watchdog is one such job. It watches relay folders and restarts a relay that is on when its lead has gone away.

## Finding out what happened

The roadmap's Log holds what each finished batch did, and git holds the work itself. <code>start&#45;lead&#46;sh &#60;project folder&#62; &#45;&#45;status</code> shows each batch's status and whether a lead is running. For scheduled jobs, <code>heartbeat status</code> shows each job's last and next run, <code>heartbeat log</code> shows the latest runs, and <code>heartbeat doctor</code> names anything that needs attention.

## The pieces it joins

- <a href="/ai-setup/skills/relay/">Relay</a>
- <a href="/ai-setup/skills/heartbeat/">Heartbeat</a>
- <a href="/ai-setup/rules/global/">Global rules</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
