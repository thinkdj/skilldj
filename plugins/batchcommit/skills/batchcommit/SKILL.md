---
name: batchcommit
description: Turn a pile of uncommitted work into a clean series of small, logical git commits, grouped by feature, with clear messages in the repo's own style. Can split one file across several commits. Use when the user says "batch commit", "commit in batches", "split this into commits", "commit in chunks", or has many unrelated changes to commit.
---

# Batch commit

Read all the uncommitted work, group it by what it does, and commit it one group at a time, so each commit tells one
story and can be reviewed or undone alone.

## Options

Combine as needed:

- **(nothing)**: split by whole files, then commit.
- **`split`**: also split single files when they hold changes for more than one feature.
- **`plan`**: show the plan and stop. Commit nothing.
- **`now`**: use the current time for every commit (see Dates).

Words such as "only the login work" or "leave the docs out" limit what gets committed.

## Rules

- **The repo's rules win.** Read its AGENTS.md, CLAUDE.md or CONTRIBUTING file first. The user's own commit
  preferences, including whether to add co-author lines, also win over this file.
- **Commit only what belongs.** Never `git add -A` or `git add .`; name each file. Leave out secrets (`.env*`, keys,
  tokens), build output, temp files and large binaries that are not plainly part of the work, and say so.
- **Only add commits.** No amend, rebase, force push or `--no-verify`. Push only if the user asks.
- **Every commit should work alone.** Do not leave the project broken halfway if a different split avoids it.
- **Do not change the work.** Files on disk should be the same after as before. If you spot a bug, report it instead
  of fixing it here.

## 1. Look

1. `git status` and `git log -10`. Note the current commit id, so the user can go back.
2. Stop and ask if a merge, rebase or cherry-pick is in progress, there are conflicts, or no branch is checked out.
3. If some changes are already staged, the user may have grouped them on purpose. Treat them as the first batch
   unless told otherwise.
4. Read every change: `git diff HEAD` per file, and new files in full. Get the list of new files from
   `git status --porcelain -uall`.
5. Check for commit hooks (husky, lint-staged, pre-commit). They may reformat files or run tests on each commit.

## 2. Plan

- Group by purpose, not by file type. A page, its styles and its test go together.
- Put foundations first (schema, shared helpers), then what uses them, then docs.
- A file with changes from two features goes with the one it mostly belongs to. With `split`, divide it.
- Prefer a few meaningful commits over many tiny ones. If everything is really one change, make one commit.

Show the plan: each title with its files. Then go on, unless something is unclear, such as a file you cannot place or
work that looks half done or made by someone else. Leave that uncommitted and list it at the end.

## 3. Commit each batch

1. Stage only that batch: `git add -- "<file>"`. This also stages deleted files. For a rename, add the old and new
   path.
2. Check with `git diff --cached --stat` that nothing else is staged.
3. Write the message to a temp file outside the repo (UTF-8, no BOM) and run `git commit -F "<file>"`. This avoids
   quoting problems in every shell.
4. If a hook fails, stop and show the error. Do not skip the hook.

**Messages:** copy the style of the last 10 commits: prefixes or none, length, line wrapping, language. If there is no
clear style, use a plain title under 72 characters, then an empty line, then what changed and why. The empty line
matters: without it git joins the first paragraph to the title.

## Splitting one file (`split`)

Build the version of the file this batch needs and stage that, without touching the real file:

1. If the file is new, run `git add -N -- "<file>"` first and start from an empty temp file outside the repo.
   Otherwise run `git checkout-index --temp -- "<file>"`. It writes the staged version to a temp file in the top
   folder of the repo and prints its name.
2. Edit the temp file so it holds only this batch's changes. Keep its line endings: on Windows, `sed -i` in Git Bash
   and `>` in PowerShell can change every line. If step 5 shows the whole file as changed, this is why, so redo it.
3. From the top folder of the repo, run `git hash-object -w --path="<file>" "<temp file>"`. It prints an id.
4. `git update-index --cacheinfo <mode>,<id>,<file>`. Get the mode from `git ls-files -s -- "<file>"`.
5. Delete the temp file. Check `git diff --cached -- "<file>"` shows this batch's lines and `git diff -- "<file>"`
   shows the rest.

For the file's last batch, use a normal `git add`, so the final version matches the file on disk exactly.

Hooks that reformat staged files can pull the unstaged half into the commit. After committing a split file, compare
`git show HEAD -- "<file>"` with what you staged. If they differ, stop and tell the user.

## Dates

Git keeps two dates: when the work was written (author date) and when it was committed (committer date). Set only the
first, from real file times, and leave the second alone, so the history stays honest.

- Author date of a batch: the newest last-modified time among its files, with the local time zone.
- Use the current time instead if that time is older than the previous commit, is in the future, or cannot be trusted,
  for example right after a clone, a checkout or a formatter run. Deleted files have no time, so use the others.
- Never invent or spread out times.

Pass it as `git commit --date="<ISO time>" -F "<file>"`. With `now`, leave `--date` out.

## 4. Report

- The new commits: `git log --format="%h %ad %s" --date=iso -n <count>`.
- What is still uncommitted, and why.
- Checks that ran, or that none did.
- How to undo: `git reset --mixed <starting commit id>` removes the new commits and keeps all the work on disk.
