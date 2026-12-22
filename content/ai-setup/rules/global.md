---
title: "Global rules: a Claude Code rules file that sets the ground rules for every session"
date: 2026-11-22
lastmod: 2026-12-21
summary: "AI-written: Sets ground rules for every Claude Code session: reply style, files, cleanup, Python, and keeping the Mac awake without taking over the screen."
heading: "Global rules"
linkTitle: "Global rules"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/rules/global.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">Sets ground rules for every Claude Code session: reply style, files, cleanup, Python, and keeping the Mac awake without taking over the screen.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-21">2026-12-21</time>. Also changed: <time datetime="2026-12-04">2026-12-04</time>, <time datetime="2026-11-27">2026-11-27</time>, <time datetime="2026-11-22">2026-11-22</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

<section class="facts facts-rule">

<div class="facts-head"><span class="tag tag-rule">Rules</span></div>

- **What it is:** Global rules is a Claude Code rules file (global) that tells every session and agent how to write, handle files, clean up, and behave on the Mac.
- **How it starts:** Every Claude Code session reads it at the start.
- **Where the file goes:** <code>&#126;&#47;&#46;claude&#47;CLAUDE&#46;md</code>
- **Needs:** macOS, Rex, uv, and Claude in Chrome

<div class="works">

**Works with:**
- **Also mentions:** <a href="/ai-setup/skills/heartbeat/">Heartbeat</a> and <a href="/ai-setup/skills/rex/">Rex</a>.

</div>

</section>

<section class="file">

## The rules file (<code>CLAUDE&#46;md</code>) {#claude-md}

<a href="#claude-md">Link to this file</a>

The rules that apply to all Claude Code sessions and agents, covering writing style, keeping the Mac awake, the screen, files, cleanup, the browser, and Python.

<figure class="code">
<div class="code-bar"><span class="code-name">CLAUDE.md</span><span class="code-meta">Markdown · 50 lines</span><button type="button" class="ai-setup-copy copy" hidden>Copy</button></div>

<pre><code style="white-space: pre-wrap; word-break: normal; overflow-wrap: anywhere"># Global Steering

For all Claude Code sessions and agents.

## Style

- Be direct: lead with the answer or action. No preamble, filler, trailing summaries, or restating a diff I can read.
- No compliment sandwiches. If something is wrong, say so clearly.
- Plain language, like a smart colleague, not a textbook. Short, direct sentences.
- I&#x27;m not a developer: explain in everyday terms, and don&#x27;t ask me to run git or developer commands.
- Headers and lists for multi-part answers; don&#x27;t over-structure short ones.
- Parallel items (steps, options, principles) go in a list or table, never one paragraph joined by semicolons.
- No emojis unless I ask.
- No em dashes, in chat or files (they read as AI-written): use commas, colons, periods or parentheses.

## Keeping the Mac Awake

- When I step away, work with you over Remote Control, or a job runs unattended, keep the Mac awake without being asked. This Mac sleeps after one idle minute, so hold your own for as long as you work, even if another session holds one: wrap a single long job in `caffeinate -ims <span class="ph">&lt;command&gt;</span>`, or start a background `caffeinate -ims -w <span class="ph">&lt;your claude process id&gt;</span>` (walk up from `$$` with `ps -o ppid=`), never a fixed `-t` that can run out first. Never switch the heartbeat&#x27;s keep-awake off mid-turn. When the work is done, stop your hold and start `caffeinate -ims -t 300`, so your last reply finishes. The display may sleep (Remote Control doesn&#x27;t need it). Stop only what you started.
- When I step away and the session isn&#x27;t on Remote Control, suggest `/remote-control`. While it is, send a push notification when work is ready for my feedback or blocked on me, and each time a reply ends with a question for me. Never for routine progress.

## My Screen

- Never take the Mac&#x27;s focus. Open apps, tabs and panes in the background (`open -g -a &lt;App&gt;`, `--focus=false` in Rex), and reopen an app you had to close the same way. Read an app&#x27;s version from its files: running its program opens it on my screen.

## Files

- Unless I ask otherwise: Markdown, with descriptive lowercase-hyphenated names (`my-topic-notes.md`).
- Read and write only within `~/ai/` and `~/.claude/` unless I direct otherwise. Ask before creating files elsewhere.

## Cleaning Up

- Clean up after yourself, and brief every agent you start to do the same. Whatever a task creates that isn&#x27;t the deliverable (temp folders, test data, caches, builds, downloads, worktrees, background processes) is removed when the task ends. Tests remove what they create as they finish.
- Leftovers that grow with use are a leak, like a memory leak, including in the system temp folder (`$TMPDIR`), not just the project folder.
- Rex tabs and panes you open: name each for its work, keep related ones in one tab, close them when the work is done.
- Before long, repeated or parallel runs: check what each run leaves behind and where, check free space (`df -h`), and put a cleanup or cap in place. Recheck free space at milestones.

## Browser

- Claude in Chrome is off by default. When a task needs the browser, start that session with `claude --chrome`.

## Python

- Run scripts with `uv run`. No virtual environments, no pip.
- Always include inline script metadata (omit `dependencies` if stdlib only):
  ```
  # /// script
  # requires-python = &quot;&gt;=3.12&quot;
  # dependencies = [&quot;requests&quot;]
  # ///
  ```
</code></pre>

</figure>

</section>

<nav class="page-foot">

Next: <a href="/ai-setup/rules/workspace/">Workspace rules</a>.

<a href="/ai-setup/rules/">Back to Rules</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
