---
name: notlive
description: Build for a product that has no real users yet, so the best final design wins over backward compatibility. No legacy shims, deprecated aliases or old-format fallbacks, and leftovers of the old way get removed, without losing features. Use when the user says "not live", "app isn't live yet", "no backward compatibility", "no legacy", "fresh app", "greenfield", "pre-launch", or asks to clean out legacy code before launch.
---

# Not live

Nobody depends on this product yet. Changing something now is cheap; after launch the same change needs a migration,
a warning period and support. So build it the way it should end up, and do not carry the old way along.

## How to use it

- `/notlive <task>`: do the task this way.
- `/notlive`: work this way for the rest of the chat.
- `/notlive clean`: find compatibility leftovers and remove them. Add `report` to only list them.

## Check that it is true

"Not live" is about real users and real data, not about the code. Look for signs that something is already in use: a
published package, a public API other people call, a production database with real records, a sister app that shares
the code. If you find one, say what it is and ask about that part only. Carry on with the rest.

Often only part of a product is live. Then this skill covers the part that is not.

## What you are free to do

- Rename, move, merge or delete code, routes, settings, columns and tables.
- Change function signatures, API shapes and file formats, and update every place that uses them in the same change.
- Replace a weak structure instead of working around it, when the task touches it.

Freedom is not a reason to grow the task. Improve what the task touches. If something bigger elsewhere looks wrong,
mention it and leave it.

## What to leave out

- Old names kept as aliases, re-exports or wrappers.
- Code that accepts both the old and the new format.
- "Deprecated" notes, version switches and feature flags that only exist to keep the old way running.
- Redirects from old addresses that no one has ever visited.
- Migrations that carry old data across, when that data is only test data. Use the project's normal way to change the
  schema, and update the seed data to match.

## What does not change

- **Features stay.** Removing old code must not remove something the product can do. A feature that looks old is still
  a feature: ask before dropping one.
- **Quality stays.** Security, permission checks, input checks, error handling, accessibility and tests matter just as
  much. A fallback for a failed network call is error handling, not legacy.
- **Outside rules stay.** Other companies' APIs, web standards, and supported browsers or systems still need support.
- **Data needs a yes.** Being free to change code is not permission to wipe a database, delete files or reset an
  environment. Name what would be lost and ask first, even when it looks like test data.
- **Git history stays.** Do not commit, push or rewrite history unless the user asks.

## Finish the job

A half-removed old way is worse than either version, because the next reader cannot tell which one is real. After the
change, search for the old names and formats in code, tests, docs, comments, settings, seed data and translations, and
fix what is left. Then run the project's own checks (types, lint, tests, build).

## Clean mode

1. Search for: `legacy`, `deprecated`, `compat`, `backward`, `old`, `v1`, `fallback`, `shim`, `alias`, `temporary`, and
   TODOs about removing something. Also look for unused exports, and for two ways of doing the same thing.
2. Read each hit in context. Many are fine: a word match alone is not proof. Check who uses it before calling it dead.
3. Sort them into **remove** (only serves the old way), **keep** (real feature, error handling or outside rule) and
   **ask** (cannot tell, or real data involved).
4. Remove the first group in small steps, running the checks as you go. With `report`, stop after the list.

## Tell the user

Keep it short:

- What is simpler now, and what was removed.
- Anything they must do on their side, such as resetting a local database or renaming a setting.
- What was kept on purpose, and what still needs their answer.
- Which checks ran and what they said.
