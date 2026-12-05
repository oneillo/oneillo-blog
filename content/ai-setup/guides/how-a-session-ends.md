---
title: "How a session ends: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-04
summary: "AI-written: Shows how a session saves where a project stands, files what will last, turns corrections into lessons, and commits before it ends."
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

<div class="post-description">Shows how a session saves where a project stands, files what will last, turns corrections into lessons, and commits before it ends.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-04">2026-12-04</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

A working session should not end with its lessons trapped in the chat. This setup closes a session in a set order, so the next one can start clean.

The habits behind this come from the Workspace rules, which every agent follows. They cover when to ask, where files go, how git history is kept, and how feedback is logged. The skills below put those habits into steps.

## Save where the project stands

The Save session skill runs first, with <code>&#47;save&#45;session</code>. It finds the project folder the session worked on, then writes or updates a <code>context&#46;md</code> file at its root. That file holds the goal, the constraints, the current state, the key decisions, the next steps, and the open questions.

If the file already exists, the skill reads it and merges, so earlier decisions are kept. It checks the files before it says anything is done, and it keeps the text short, because a future session reads it at the start.

## Wrap up the session

The Close shop skill, run with <code>&#47;close&#45;shop</code>, does the wrap-up in three steps. Step one runs Save session for each project the session changed. Then it moves anything that will stay true after the project ends into the knowledge base, checks it, and notes the move in <code>context&#46;md</code>.

Step two checks that corrections from the session are saved as feedback memories. Step three commits the session's changes in each local git repo, only the files this session touched.

## Link what was added

The Connect skill runs from Close shop for the notes it added. It links each new note to the concept notes it discusses. It creates a concept note only when an idea recurs across at least two sources. It also adds links between areas when the connection is real.

## Turn corrections into lasting lessons

The Process feedback skill, run with <code>&#47;process&#45;feedback</code>, comes later. It reads every saved memory and suggests one action for each. A memory might stay, move into a rules file, an agent, or a skill, become a hook, merge with another, or be deleted. Nothing changes until Orlando agrees.

## What you get

A project folder with a current <code>context&#46;md</code>, durable knowledge filed and linked, corrections saved, and the changes committed. The next session reads that file first and knows where to pick up.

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
