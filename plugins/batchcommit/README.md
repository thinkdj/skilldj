# batchcommit

Turns a pile of uncommitted work into a clean series of commits, one per feature, with messages in your repo's own style.
It shows the plan first, names every file it commits, leaves secrets and build output out, and tells you how to undo.

| Type this | What it does |
|---|---|
| `/batchcommit` | Groups whole files and commits them |
| `/batchcommit split` | Also splits one file across several commits |
| `/batchcommit plan` | Shows the plan and commits nothing |
| `/batchcommit now` | Uses the current time instead of file times |

By default, the author date comes from when the files were last changed. It never pushes unless you ask.

## Install

Type this in Claude Code:

```text
/plugin install batchcommit --marketplace thinkdj/skilldj
```
