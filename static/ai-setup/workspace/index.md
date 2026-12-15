# How it's organized

- Kind: Claude Code workspace
- Address: https://oneillo.com/ai-setup/workspace/
- Last updated: 2026-12-14
- Also changed: 2026-12-04, 2026-11-28, 2026-11-27, 2026-11-22

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/workspace/.

How Orlando's AI workspace is organized: its folders, the knowledge base, version history, backups, and Python scripts.

This page explains how one person organizes a Claude Code workspace: one folder for everything, a knowledge base, git history, a cloud backup, and uv for Python.

## The workspace

One folder holds everything. It has the knowledge base, projects sorted by area in dated folders that each have a context file, and finished tools that are in regular use. It also has a scratch folder for throwaway files. The scratch folder is swept every day, so nothing vital goes in it, and the originals always live in a project folder.

## The knowledge base

The knowledge base is a notes vault with a few simple parts:

- It is split into areas, and each area has a hub note.
- Concept notes link to their sources.
- A scratch folder holds notes for the owner to review.
- Agents start from the vault's rules file and its index.
- When a project closes, anything that will stay true moves into the vault.

## Version history with git

The workspace, the Claude Code config folder, and the vault are each a local git repo with no remote. Agents do all the git work. There is a commit at the end of each session, and a checkpoint before any bulk change such as moving, renaming, or deleting many files. Undoing means restoring the specific files that changed. The reason: any change an agent makes can be seen and undone.

## Backups

The reason, in his words: "If an agent ever accidentally removes a file completely, I can generally recover it from the cloud storage's recycle bin online."

The backup is one of three safety nets:

1. Deletes go to the Trash, so a mistake can be recovered.
2. Local version history through git shows and undoes every change.
3. A copy in cloud storage, which keeps deleted files in its recycle bin for a while.

His cloud storage is OneDrive. A timer runs the backup every 30 minutes. It copies the workspace (`~/ai/`), the Claude Code config (`~/.claude/`), and the blog. Git history is saved as one file per repo, so the backup never has to copy thousands of small git files one by one. The backup also deletes only a few files per run, so a mistake cannot empty the cloud copy quickly.

A private GitHub repo or something similar is another way to do it. It has one catch: it has no recycle bin for a file deleted between commits, so it needs frequent automatic commits.

A restore on a new or wiped computer works in plain steps:

1. Sign in to the cloud storage and let the backup folder download fully.
2. Install the tools the setup needs and sign in to GitHub.
3. Copy the workspace and the config folder back from the backup.
4. Unpack each repo's saved history over its restored files, so every repo has its commits again.
5. Reconnect the notes vault and rebuild any notes that are missing from its history.
6. Restore the environment: shell settings, installed packages, and links to scripts.
7. Check that every repo answers and that Claude Code loads its agents and skills.
8. Run a dry run to see what the backup would delete, and turn the timer on last, so a half-restored computer never wipes the backup.

## Python with uv

Every script runs with `uv run` and declares its Python version and packages at its top. There are no virtual environments and no `pip`. The reasons: a script carries what it needs, nothing is installed system-wide, there is nothing to set up or clean up, and an agent can write and run a one-off script safely. An example of the header:

```
# /// script
# requires-python = ">=3.12"
# dependencies = ["requests"]
# ///
```

The same rules appear as text on the [Global rules](https://oneillo.com/ai-setup/rules/global/) and [Workspace rules](https://oneillo.com/ai-setup/rules/workspace/) pages.

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
