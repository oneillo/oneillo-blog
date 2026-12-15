# Three safety nets

- Kind: Claude Code walk-through
- Address: https://oneillo.com/ai-setup/guides/three-safety-nets/
- Last updated: 2026-12-14

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/guides/three-safety-nets/.

Shows the three ways this setup undoes an agent's mistake: the Trash, local git history, and a cloud copy, and when each one helps.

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

- [How it's organized](https://oneillo.com/ai-setup/workspace/)
- [Workspace rules](https://oneillo.com/ai-setup/rules/workspace/)

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
