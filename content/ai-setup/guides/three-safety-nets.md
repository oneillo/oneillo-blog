---
title: "Three safety nets: a walk-through of Orlando's Claude Code setup"
date: 2026-11-24
lastmod: 2026-12-04
summary: "AI-written: Shows the three ways an agent's mistake can be undone, from the Trash to git history to the cloud copy, and when each one helps."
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

<div class="post-description">Shows the three ways an agent's mistake can be undone, from the Trash to git history to the cloud copy, and when each one helps.</div>

<p class="ai-setup-label">Written by AI from Orlando's setup. Last updated <time datetime="2026-12-04">2026-12-04</time>. <a href="/ai-setup/#how-this-section-is-made">How this is made</a>.</p>

Agents make mistakes. Orlando's setup assumes they will, so it has three safety nets, each one wider than the last. The Workspace rules (the shared rules every agent follows) and the page on how the workspace is organized describe them. Here is how they fit together.

## Net one: the Trash

When an agent deletes a file, it moves the file to the Trash instead of removing it for good. This is the smallest net. It helps when a file was deleted by mistake and nothing else has gone wrong. To get the file back, open the Trash and move it out.

## Net two: local version history

The workspace, the Claude Code config folder, and the notes vault are each a local git repo. Agents do all the git work. A session ends with a commit. Before any bulk change, such as moving or renaming many files, the agent commits a checkpoint first.

This net helps when a change was wrong but the file still exists, or when many files changed at once. Every change can be seen and undone. To undo something, an agent restores the specific files from history. It does not reset the whole repo.

The repos have no remote, so this history lives on the same computer as the files.

## Net three: the cloud copy

The largest net is a copy in cloud storage. A script runs every 30 minutes and mirrors the workspace, the config folder, and the blog's folder. It skips scratch files, built apps, packages that can be downloaded again, and anything that holds a key or a token. Each git repo is packed into one bundle file, refreshed only when its history has changed. The script also limits how many deletions one run may make, so a single mistake can't empty the backup.

This net helps when a file is gone completely. In Orlando's words, he can generally recover it from the cloud storage's recycle bin online.

It also covers the worst case, a new or wiped computer. Restoring takes several steps:

1. Sign in and wait for the backup to finish downloading.
2. Install the tools.
3. Copy the folders back, without deleting anything.
4. Unpack each git bundle to put the history back.
5. Check that every repo answers.
6. Do a dry run of the backup, and turn the timer back on only when its list of deletions is next to empty.

Keys and tokens are never in the backup, so each one is made again after a restore.

## Which net to use

Start small. Check the Trash first, then ask an agent to restore files from git history. Use the cloud copy last.

## The pieces it joins

- <a href="/ai-setup/workspace/">How it's organized</a>
- <a href="/ai-setup/rules/workspace/">Workspace rules</a>

<nav class="page-foot">

<a href="/ai-setup/">Back to AI Setup</a>

<a href="https://www.linkedin.com/in/oneillo/" target="_blank" rel="noopener">Borrowed something? Tell me how it went</a>

Text: <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener">CC BY 4.0</a>. Scripts: <a href="https://opensource.org/license/mit" target="_blank" rel="license noopener">MIT</a>.

</nav>
