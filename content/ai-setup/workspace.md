---
title: "How it's organized: Orlando's Claude Code workspace"
date: 2026-11-22
lastmod: 2026-12-04
summary: "AI-written: how Orlando's AI workspace is organized: its folders, the knowledge base, version history, backups, and Python scripts."
heading: "How it's organized"
linkTitle: "How it's organized"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/workspace.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">How Orlando's AI workspace is organized: its folders, the knowledge base, version history, backups, and Python scripts.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-04">2026-12-04</time>. Also changed: <time datetime="2026-11-28">2026-11-28</time>, <time datetime="2026-11-27">2026-11-27</time>, <time datetime="2026-11-22">2026-11-22</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

This page explains how Orlando organizes his Claude Code workspace, in plain words, for someone who wants to build their own: folders, notes, git history, backups, and Python scripts.

## The workspace

One folder holds everything. It has the knowledge base, projects sorted by area in dated folders that each have a context file, finished tools, and a scratch folder. The scratch folder is swept daily and never holds anything vital: originals always live in a project folder.

## The knowledge base

The knowledge base is a vault of notes that is organized in areas. Each area has a hub note, and concept notes link to their sources. A scratch folder inside it holds notes he should review. Agents start from the vault's rules file and its index, and they read only what the task needs. When a project closes, the facts that will stay true move into the vault.

## Version history with git

The workspace, the Claude Code config folder, and the vault are each a local git repo with no remote. Agents do all the git work. A session ends with a commit, and a checkpoint is committed before any bulk change, such as moving or renaming many files. To undo something, an agent restores the specific files. Why: any change an agent makes can be seen and undone.

## Backups

In his words: "If an agent ever accidentally removes a file completely, I can generally recover it from the cloud storage's recycle bin online."

The backup is one of three safety nets:

1. Deletes go to the Trash, not away for good.
2. Local version history in git.
3. A copy in the cloud.

His cloud copy goes to OneDrive. A script runs every 30 minutes on a timer. It mirrors the workspace folder (<code>&#126;&#47;ai&#47;</code>) and the Claude Code config folder (<code>&#126;&#47;&#46;claude&#47;</code>), plus his blog's folder. It leaves out scratch files, built apps, packages that can be downloaded again, and anything that holds a key or a token. Git history is not copied file by file. Each repo is packed into a single bundle file that is refreshed only when its history has changed. The script also limits how many deletions one run may make, so one mistake can't empty the backup at once.

A private GitHub repo or similar is another way to do this, with one catch: it has no recycle bin for a file deleted between commits, so it needs frequent automatic commits.

A restore on a new or wiped computer works in these steps:

1. Sign in to the computer's account, the cloud storage, and the notes vault's own sync, and wait for the backup to finish downloading.
2. Install the tools: a package manager, Claude Code, uv, and the notes app. Sign in to GitHub.
3. Copy the workspace folder and the Claude Code config folder back from the cloud copy, without deleting anything.
4. Unpack each git bundle to put the history back under its files, then line up each repo with its files.
5. Reconnect the vault to the workspace, and check that its history answers.
6. Restore the environment from the saved snapshot: shell settings, tool links, and the list of connected servers.
7. Check that every git repo answers.
8. Do a dry run of the backup, which lists what a real run would delete. The list should be next to empty. If it is long, the restore is incomplete.
9. Only then turn the backup timer back on. The backup mirrors with deletions, so loading it on a half-restored computer would start deleting the backup to match.

Keys and tokens are never in the backup. Make each again after a restore.

## Python with uv

Every script runs with <code>uv run</code> and declares its Python version and packages at its top. There are no virtual environments and no <code>pip</code>. Why: a script carries what it needs, nothing is installed system-wide, there is nothing to set up or clean up, and an agent can write and run a one-off script safely. This made-up example shows the header:

<pre><code style="white-space: pre-wrap; word-break: normal; overflow-wrap: anywhere"># /// script
# requires-python = &quot;&gt;=3.12&quot;
# dependencies = [&quot;requests&quot;]
# ///
</code></pre>

The same rules appear as text on the <a href="/ai-setup/rules/global/">Global rules</a> and <a href="/ai-setup/rules/workspace/">Workspace rules</a> pages.

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
