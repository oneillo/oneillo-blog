---
title: "Three safety nets: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-14
summary: "AI-written: Shows the three ways this setup undoes an agent's mistake: the Trash, local git history, and a cloud copy, and when each one helps."
heading: "Three safety nets"
linkTitle: "Three safety nets"
author: "Orlando O'Neill"
images: ["/ai-setup/cards/guides/three-safety-nets.png"]
ShowReadingTime: false
ShowShareButtons: false
disableShare: true
ShowPostNavLinks: false
ShowBreadCrumbs: true
ShowWordCount: false
hideMeta: true
madeBy: "setup-share"
---

<div class="post-description">Shows the three ways this setup undoes an agent's mistake: the Trash, local git history, and a cloud copy, and when each one helps.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-14">2026-12-14</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

Agents make mistakes. This setup assumes that, and keeps three safety nets under the work. They run from the smallest fix to the largest. The Workspace rules and the "How it's organized" page describe them.

## The Trash

The Workspace rules tell every agent to delete by moving files to the Trash, not by removing them for good. An agent that deletes the wrong file has not destroyed it. The file sits in the Trash.

This is the net for a single file removed by mistake. To get it back, open the Trash and bring the file back. The one exception is the scratch folder, where agents may remove files directly. Nothing vital lives there, and the originals are in a project folder.

## Local version history

The workspace, the Claude Code config folder, and the notes vault are each a local git repo. Agents do all the git work. They commit at the end of each session. Before any bulk change, such as moving, renaming, or deleting many files, they commit a checkpoint first.

This is the net for changes that are wrong but not gone: an edit that broke something, or a large reshuffle. Every change can be seen and undone. To undo one, confirm with Orlando first. Then restore the specific files that changed. The rules say not to reset the whole repo.

## The cloud copy

The third net is a copy in cloud storage, which keeps deleted files in its recycle bin for a while. Orlando uses OneDrive. A timer runs the backup every 30 minutes. It copies the workspace, the Claude Code config, and the blog. Each repo's git history is saved as one file, so the backup never copies thousands of small git files one by one. The backup also deletes only a few files per run, so a mistake cannot empty the cloud copy quickly.

This is the net for the worst cases: a file removed completely, or a wiped computer. In his words, he can generally recover a removed file from the recycle bin online. For a whole computer, a restore follows a plan:

1. Sign in and let the backup download.
2. Install the tools and sign in to GitHub.
3. Copy the workspace and config back.
4. Unpack each repo's saved history.
5. Check that everything loads.
6. Turn the backup timer on last, so a half-restored computer never wipes the backup.

Together, the three nets mean a mistake can be undone at a size that fits it.

## The pieces it joins

- <a href="/ai-setup/workspace/">How it's organized</a>
- <a href="/ai-setup/rules/workspace/">Workspace rules</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
