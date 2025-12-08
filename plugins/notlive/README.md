# notlive

Your product has no real users yet, so there is nothing to stay compatible with. `notlive` tells Claude to build the best
final version and leave out old names, old formats and other leftovers. Features, security and tests stay, and it asks
before wiping any data.

| Type this | What it does |
|---|---|
| `/notlive <task>` | Does the task this way |
| `/notlive` | Works this way for the rest of the chat |
| `/notlive clean` | Finds and removes compatibility leftovers |
| `/notlive clean report` | Only lists them |

If something looks live already, such as a published package, it tells you and asks first.

## Install

Type this in Claude Code:

```text
/plugin install notlive --marketplace thinkdj/skilldj
```
