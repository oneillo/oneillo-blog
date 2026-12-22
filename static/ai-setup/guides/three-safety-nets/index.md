# Three safety nets

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/three-safety-nets/
- Last updated: 2026-12-21

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/three-safety-nets/.

Explains how the Trash, local version history, and a cloud copy let you undo an agent's mistake, and when each one helps.

Agents make changes to files, and some of those changes can be wrong. Two pages of Orlando's setup, "How it's organized" and the Workspace rules (the guidelines every session in his workspace follows), describe three ways to get things back.

## 1. The Trash

This is the smallest net. It helps when an agent has deleted a file. The Workspace rules say to delete with `trash`, not `rm` (the command that removes a file without using the Trash), so the file can be brought back from the Trash.

The exception is throwaway scratch space, where nothing vital belongs. Originals live in project folders.

## 2. Local version history

This net helps when a file was changed, moved, or deleted and you want an earlier version. It uses git, a tool that keeps a history of saved snapshots, called commits. The workspace, the Claude Code settings folder, and the notes vault each keep their own history on the computer. Agents do all the git work.

Sessions commit their finished work before they end. They also commit a checkpoint before a bulk change, such as renaming many files.

To get something back:

1. Ask an agent to undo the change.
2. Confirm what should be undone.
3. The agent restores only the affected files, without resetting the whole history.

## 3. The cloud copy

This is the largest net. A script runs every 30 minutes and copies the workspace, the Claude Code settings, and the blog's folder to OneDrive. Some things are left out, such as throwaway files and session transcripts. The git history goes up too, refreshed at most once a day when it has changed.

It helps in two cases. If a file has been removed completely, you can generally recover it from the cloud storage's online recycle bin. If you need to rebuild the setup, the steps are:

1. Sign in and wait until the backup has fully downloaded.
2. Install the tools the setup needs.
3. Copy the folders back without deleting anything.
4. Restore each history, then reconnect the notes vault.
5. Restore settings, apps, and connections kept elsewhere.
6. Check every history, then do a dry run to see what the backup would delete.
7. Turn the backup timer on last.

That order matters. The backup mirrors deletions, so starting it on a half-restored computer would begin deleting the good copy.

## The pieces it joins

- [How it's organized](https://oneillo.com/ai-setup/workspace/)
- [Workspace rules](https://oneillo.com/ai-setup/rules/workspace/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
