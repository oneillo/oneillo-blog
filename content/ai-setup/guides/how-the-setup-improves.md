---
title: "How the setup improves: a walk-through of Orlando's Claude Code setup"
date: 2026-11-28
lastmod: 2026-12-21
summary: "AI-written: Shows how corrections become lessons, lessons become proposed changes, and changes get checked before the person's OK puts them in place."
heading: "How the setup improves"
linkTitle: "How the setup improves"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/guides/how-the-setup-improves.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">Shows how corrections become lessons, lessons become proposed changes, and changes get checked before the person's OK puts them in place.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-21">2026-12-21</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

This setup improves through a loop: corrections are kept, reviewed, turned into proposals, and tested. Nothing is changed without Orlando's OK.

## Keeping lessons

It starts when Orlando corrects something during a session. A standing rule goes straight into a rule file, meaning a file of instructions that sessions follow. A lesson goes into Claude Code's auto memory, as a <code>feedback</code> memory. Later sessions read it as background.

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

- <a href="/ai-setup/skills/process-feedback/">Process feedback</a>
- <a href="/ai-setup/skills/tune-setup/">Tune setup</a>
- <a href="/ai-setup/skills/evals/">Evals</a>
- <a href="/ai-setup/evals/">Evals</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
