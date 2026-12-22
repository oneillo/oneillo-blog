# How it's organized

- Kind: Claude Code workspace
- Address: https://oneillo.com/ai-setup/workspace/
- Last updated: 2026-12-21
- Also changed: 2026-12-14, 2026-12-04, 2026-11-28, 2026-11-27, 2026-11-22

> AI-written and cleaned from one person's working setup. Placeholders in angle brackets are not real values: ask your user for theirs. The newest version is at https://oneillo.com/ai-setup/workspace/.

How Orlando's AI workspace is organized: its folders, the knowledge base, version history, backups, and Python scripts.

This page explains how the whole setup fits together: where work lives, how notes are kept, and how changes can be seen, undone, and recovered. It is meant for someone building their own.

## The workspace

One folder, `~/ai/`, holds everything:

- **The knowledge base:** lasting notes, linked into the folder.
- **Projects:** sorted by area, with a dated folder for each distinct piece of work. Each project folder has a context file that records its goal, constraints, and decisions, so a new session can pick up where the last one stopped. Finished projects move to a completed folder within their area.
- **Tools:** finished, reusable tools. A tool in regular use moves here from its project and keeps being improved.
- **A scratch folder:** for throwaway files. It is swept daily, removing what has been untouched for seven days, and never holds anything vital.

Two rules files guide the sessions: a global one for every Claude Code session, and a workspace one for work inside this folder.

## The knowledge base

The knowledge base is an Obsidian vault with a simple shape:

- It is split into areas, and each area has a hub note.
- Concept notes link back to their sources.
- It has its own scratch folder for notes to review.
- Agents start from its rules file and its index.
- When a project closes, the facts that will stay true move into it.

## Version history with git

The workspace, the Claude Code config folder (`~/.claude/`), and the vault are local git repos with no remote. Agents do all the git work.

- There is a commit at the end of each session.
- There is a checkpoint before a bulk change, such as moving, renaming, or deleting many files.
- Undoing means restoring the affected files, not resetting the whole repo.

Why: any change an agent makes can be seen and undone.

## Backups

The reason, in his words: "If an agent ever accidentally removes a file completely, I can generally recover it from the cloud storage's recycle bin online."

The backup is one of three safety nets:

1. **The Trash:** agents delete to the Trash, so a mistake can be taken back. Only the throwaway scratch folder is an exception.
2. **Local version history:** git keeps earlier versions of the files.
3. **The cloud copy:** a copy in OneDrive, with its online recycle bin.

**What gets backed up.** A script runs every 30 minutes on a timer and copies `~/ai/`, `~/.claude/`, and the blog's folder to OneDrive. Throwaway files, rebuildable things such as installed packages, and session transcripts are left out. Git history goes up as one bundle file per repo, refreshed at most once a day when it has changed. A single run deletes only a limited number of files from the copy, and a failing backup raises a notification.

**How a restore works.** To build your own, write these steps down where an agent can follow them with you:

1. Sign in to your cloud storage and wait until the backup has fully downloaded.
2. Install the tools the setup needs.
3. Copy the folders back without deleting anything.
4. Put each repo's history back from its bundle file.
5. Bring back the notes vault and reconnect it to the workspace and its history.
6. Restore the settings, apps, and connections that live outside those folders. Make any access keys again if they were left out of the backup.
7. Check that every repo answers, then do a dry run to see what the backup would delete.
8. Turn the backup timer on last. A backup that mirrors deletions, started on a half-restored computer, would begin deleting the good copy to match.

A private GitHub repo or similar is another way to back up, with one catch: it has no recycle bin for a file deleted between commits, so it needs frequent automatic commits.

## Python with uv

Every script runs with `uv run` and declares its Python version and packages at its top, with no virtual environments and no `pip`. A made-up example of the header:

```
# /// script
# requires-python = ">=3.12"
# dependencies = ["requests"]
# ///
```

Why: a script carries what it needs, nothing is installed system-wide, there is nothing to set up or clean up, and an agent can write and run a one-off script safely.

The same rules appear as text on the [Global rules](https://oneillo.com/ai-setup/rules/global/) and [Workspace rules](https://oneillo.com/ai-setup/rules/workspace/) pages.

[Back to AI Setup](https://oneillo.com/ai-setup/)

[Borrowed something? Tell me how it went](https://www.linkedin.com/in/oneillo/)

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts: [MIT](https://opensource.org/license/mit).
