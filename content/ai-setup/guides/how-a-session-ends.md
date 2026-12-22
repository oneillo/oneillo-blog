---
title: "How a session ends: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-21
summary: "AI-written: Shows how a session saves project state, keeps what was learned, and commits its changes so the next session knows where to pick up."
heading: "How a session ends"
linkTitle: "How a session ends"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/guides/how-a-session-ends.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">Shows how a session saves project state, keeps what was learned, and commits its changes so the next session knows where to pick up.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-21">2026-12-21</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

The Workspace rules, a file of shared guidelines that every session follows, set the habits behind a good ending. Each project folder has a <code>context&#46;md</code> file, which a new session reads first. Constraints and decisions go into it as soon as Orlando states them, so they aren't lost if a long conversation gets condensed.

When the work is done, Orlando types <code>&#47;close&#45;shop</code> or asks to close shop. This starts the Close shop skill (a skill is a saved set of instructions), which works in three steps.

## Save where things stand

First, Close shop follows the Save session skill for each project the session changed. Save session reviews the conversation and writes or updates <code>context&#46;md</code>: the goal, constraints, current state, key decisions, next steps, and open questions. It checks the files before saying something is done, and it keeps the note short.

Close shop then moves anything that will stay true after the project ends, such as reference material or finished notes, into the knowledge base (Orlando's long-term collection of notes).

For those new or changed notes, it follows the Connect skill. Connect links them to concept notes, which each gather the sources on one idea. It can also create a concept note when an idea now recurs, and add links across subject areas.

## Keep the lessons

Second, Close shop looks for moments when Orlando corrected the approach, repeated himself, or confirmed that an unusual approach worked. A standing rule belongs in a rule file. A lesson goes into Claude Code's auto memory, which later sessions read as background.

The Process feedback skill is not one of Close shop's steps. It runs as part of <code>&#47;tune&#45;setup</code>, or when Orlando asks. It reviews the saved memories and proposes which to keep, move into a rule file or skill, turn into an automatic check, merge, or delete. It waits for his input before changing anything.

## Commit

Third, Close shop commits the session's changes to local version history. It saves only what this session touched, and asks about leftover changes from elsewhere.

At the end, Orlando gets a short report of what was committed, and a project folder whose <code>context&#46;md</code> tells the next session where to pick up.

## The pieces it joins

- <a href="/ai-setup/skills/save-session/">Save session</a>
- <a href="/ai-setup/skills/close-shop/">Close shop</a>
- <a href="/ai-setup/skills/process-feedback/">Process feedback</a>
- <a href="/ai-setup/skills/connect/">Connect</a>
- <a href="/ai-setup/rules/workspace/">Workspace rules</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
