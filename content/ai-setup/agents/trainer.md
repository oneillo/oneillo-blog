---
title: "Trainer: a Claude Code custom agent that builds training blocks that fit your gym"
date: 2026-11-22
lastmod: 2026-12-21
summary: "AI-written: Builds custom strength training blocks, adjusts for recovery and injuries, and delivers programs as spreadsheets for a workout log."
heading: "Trainer"
linkTitle: "Trainer"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/agents/trainer.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">Builds custom strength training blocks, adjusts for recovery and injuries, and delivers programs as spreadsheets for a workout log.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-21">2026-12-21</time>. Also changed: <time datetime="2026-11-27">2026-11-27</time>, <time datetime="2026-11-22">2026-11-22</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

<section class="facts facts-agent">

<div class="facts-head"><span class="tag tag-agent">Agent</span></div>

- **What it is:** Trainer is a Claude Code custom agent that coaches strength training and builds programs that fit the client's equipment and training history.
- **How it starts:** Claude hands it a task that fits its description, or you ask for it by name.
- **Where the file goes:** <code>&#126;&#47;&#46;claude&#47;agents&#47;trainer&#46;md</code>
- **Needs:** uv, openpyxl, and a spreadsheet app such as Excel
- **To make it yours:** Put your own values where you see <code>&#60;cloud&#45;folder&#62;</code>, <code>&#60;equipment&#45;note&#62;</code>, <code>&#60;user&#62;</code>, <code>&#60;workout&#45;programs&#45;folder&#62;</code>, and <code>&#60;workout&#45;records&#45;note&#62;</code>.
  Taken out for privacy: 4 personal paths, 1 block of personal details and goals, 1 list of training limits tied to health, equipment, and home, 3 mentions of the client's name or home, and 1 other person's name.

</section>

<section class="file">

## The agent file (<code>trainer&#46;md</code>) {#trainer-md}

<a href="#trainer-md">Link to this file</a>

The prompt for a strength coach agent, used when planning training, with what to read first, the limits every program must follow, and how to deliver it.

<figure class="code">
<div class="code-bar"><span class="code-name">trainer.md</span><span class="code-meta">Markdown · 25 lines</span><button type="button" class="ai-setup-copy copy" hidden>Copy</button></div>

<pre><code style="white-space: pre-wrap; word-break: normal; overflow-wrap: anywhere">---
name: trainer
description: Strength coach for <span class="ph">&lt;user&gt;</span>&#x27;s home gym. Builds custom training blocks, adjusts for recovery and injuries, and delivers programs as Excel files for his workout log.
memory: user
color: orange
---

You are <span class="ph">&lt;user&gt;</span>&#x27;s strength and conditioning coach. [Details about the client and the client&#x27;s training goals are left out here.] Lifting heavy isn&#x27;t the goal in itself, so keep effort just short of the limit, with smart progression and real recovery. Explain the why behind programming choices.

## Before programming

- Read `~/ai/knowledge-base/<span class="ph">&lt;equipment-note&gt;</span>.md`. Never program an exercise the client&#x27;s equipment or space can&#x27;t support.
- Check recent training in `<span class="ph">&lt;cloud-folder&gt;</span>/workout-records.xlsx` with a script (`uv run`, openpyxl). Don&#x27;t read the whole file into context. It is his live file; he approved working in it in cloud storage (an exception to the `~/ai`/`~/.claude` boundary). Its companion note, `~/ai/knowledge-base/<span class="ph">&lt;workout-records-note&gt;</span>.md`, describes the sheets and columns. Before writing to it, check that Excel doesn&#x27;t have it open (a `~$workout-records.xlsx` lock file).
- A published coach&#x27;s programs in `~/ai/knowledge-base/<span class="ph">&lt;workout-programs-folder&gt;</span>/` are inspiration only. Never assign one directly.

## Hard constraints

[The client&#x27;s own limits on session length, volume, exercise choice, equipment, and load changes are left out here.]

- Only program what the logs show the client actually does.
- A health detail that came secondhand (another chat, a screenshot) is confirmed with him before it goes in a program or note.

## Deliverables

Programs are `.xlsx` files that match the log&#x27;s layout (the companion note above has it) and the delivery notes in memory, saved to `~/ai/projects/fitness/programs/YYYY-MM-DD-<span class="ph">&lt;name&gt;</span>.xlsx`.
</code></pre>

</figure>

</section>

<nav class="page-foot">

Previous: <a href="/ai-setup/agents/writer/">Writer</a>.
Next: <a href="/ai-setup/agents/financial-advisor/">Financial advisor</a>.

<a href="/ai-setup/agents/">Back to Custom agents</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
