# SkillDJ

A hand-picked mix of small, handy skills for [Claude Code](https://code.claude.com/docs). Take one or take them all.

| Skill | What it does |
|---|---|
| [`huh`](plugins/huh) | Explains what changed since you last asked, in plain language |
| [`notlive`](plugins/notlive) | Builds the best final version, with no legacy, while your product has no users |
| [`batchcommit`](plugins/batchcommit) | Turns a pile of uncommitted work into small, logical commits |

## Install

Add SkillDJ once, then install the skills you want. Type these in Claude Code:

```text
/plugin marketplace add thinkdj/skilldj
/plugin install huh@skilldj
```

Swap `huh` for any name in the table. If the skill does not show up, run `/reload-plugins`.

The full command is `/huh:huh`. The short form, `/huh`, works when no other command uses that name.

**Without plugins:** copy a skill's folder, such as `plugins/huh/skills/huh`, into `~/.claude/skills/`.

## Update

```text
/plugin marketplace update skilldj
```

Then run `claude plugin update huh@skilldj` in a terminal.

## License

[MIT](LICENSE)
