---
title: "How work runs while I'm away: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-04
summary: "AI-written: Shows how the keep-awake rule, the Relay skill, and the Heartbeat skill keep work going when nobody is at the computer, and how Orlando finds out what happened."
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

<div class="post-description">Shows how the keep-awake rule, the Relay skill, and the Heartbeat skill keep work going when nobody is at the computer, and how Orlando finds out what happened.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-04">2026-12-04</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

Work can keep going while Orlando is away because a few pieces each cover one job: staying awake, running a long plan, and running on a schedule.

## Staying awake

The Global rules say that when he steps away, or a job runs unattended, a session keeps the Mac awake without being asked. This Mac sleeps after one idle minute, so each session holds its own hold with <code>caffeinate</code> for as long as it works. When the work is done, it lets go and starts a short five-minute hold, so its last reply finishes. The same rules say to send a push notification when work is ready for him or blocked on him, but never for routine progress.

## Running a plan

The Relay skill runs a project's <code>roadmap&#46;md</code>, cut into batches, without him at the computer. A fresh session leads one batch. It briefs up to three builders, merges their work, runs the project's checks, and has a fresh reviewer read the result. Then it delivers, writes up what happened, and starts the next session.

State lives in the roadmap, a context file, and git, not in any session's memory. So a power cut or a usage limit is not the end: starting again picks up the batch left running. Decisions that are his sit in the roadmap with a recommendation, and the session follows it unless he has answered. Each session also keeps the Mac awake for as long as it lives.

He steers from the Controls at the top of the roadmap. Setting Relay to off, or naming a batch to stop after, ends the relay cleanly.

## Running on a schedule

The Heartbeat skill adds jobs that run on a timer. Each job is one file with a <code>when</code> setting, such as every 30 minutes or daily at a set time. A job can also have a <code>check</code>, a cheap command that says whether there is work. Only if there is does a capped agent session start, so a quiet day costs almost nothing.

One job is a relay watchdog. If a relay is on and its lead has gone away, the watchdog restarts it. That is what keeps a long plan moving overnight.

## Finding out what happened

When he comes back, he has three places to look:

- The roadmap's Log has what each finished batch did, what was left, and what he should try by hand.
- <code>&#45;&#45;status</code> on the relay shows each batch and whether a lead is running.
- <code>heartbeat log</code> shows the latest scheduled runs, and <code>heartbeat doctor</code> says whether the heartbeat is working.

## The pieces it joins

- <a href="/ai-setup/skills/relay/">Relay</a>
- <a href="/ai-setup/skills/heartbeat/">Heartbeat</a>
- <a href="/ai-setup/rules/global/">Global rules</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
