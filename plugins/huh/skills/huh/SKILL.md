---
name: huh
description: Explain what changed since the last time the user asked (or since the session started) in plain, everyday language, with previously/now comparisons for code changes. Also gives a timeline of the chat (what the user said, what was done). Use when the user says "huh", "explain simply", "explain the changes", "what changed", "what did you do", "catch me up", "in simple terms", or "timeline of this chat".
---

# Huh: explain simply

Tell the user what changed, in words anyone can follow. Only explain: do not edit files, run fixes or start new work.

## What to cover

Pick the range in this order:

1. **The user named a range or topic** ("since this morning", "only the login page"): use that.
2. **This skill already ran in this chat:** cover from that last run up to now, and nothing older. The user has already
   heard the older part, so repeating it hides what is new. Mention something older only if a new change makes no sense
   without it, in a few words.
3. **It has not run yet:** cover from the start of the session up to now.

"Now" means this very moment. Find the last run again each time and include everything after it, even if the chat has
moved on a lot, switched topic, been resumed later or been summarised. Do not reuse an earlier recap.

Within the range:

- Cover more than code: files made or deleted, settings changed, things installed or run, decisions made.
- Include what failed, was skipped or was not tested. The user relies on this to know where things really stand.
- If nothing changed, say so in one line.

## Timeline mode

When the user says "timeline" (`/huh timeline`), tell the story of the chat in order instead of grouping by
change. Cover the whole chat by default, because a timeline is for seeing the full path. If the user says "since last
time" or names a range, use that.

Repeat this pair for each request, oldest first:

1. **You said:** make the login page remember me
   - **What was done:** added a "stay signed in" option that lasts 30 days. Not tested on phones yet.
2. **You said:** the button looks off
   - **What was done:** moved it under the password box and made it bigger.

- Shorten what the user said to its main point, keeping their meaning and their own words where possible.
- Say what was really done. If it failed, was stopped or was only answered with no change, say that.
- Join small follow-ups ("yes", "ok go on") to the request they belong to.
- Add times only if they are really known.
- End with one line on where things stand now.

The rules on checking, simple language and "technical" apply here too. The Layout section is for the normal mode only.

## Check before explaining

Work from what really happened, not from memory or from the plan. For code, look at the actual changes (in a git repo:
`git status`, `git diff`, and `git log` for commits made in the range). Leave out changes that were there before or
that someone else made, or say clearly that they are not from this session. If the earlier part of the conversation is
no longer available, say which part you cannot see instead of guessing.

## How to write it

- Use short sentences and common words. Say what a change means for the user, not only what was edited.
- If a technical word is needed, explain it in a few words the first time.
- Mention file names only when they help the user find something.
- **Technical version:** only if the user asks for it ("technical", "in detail for a dev"). Then use proper terms, file
  paths and short code snippets. This applies to that one request; the next one is simple again.

## Layout

1. **First line:** the range covered, then the main result in one sentence. Example: "Since your last recap: the
   login page now remembers you."
2. **The changes,** most important first. Pick the shape that fits:
   - One or two changes: plain sentences.
   - Several separate items: bullet points.
   - Items compared on the same points: a table.
3. **If code changed,** show previously and now, describing what it does rather than how it is written:

   | What | Previously | Now |
   |---|---|---|
   | Login | You had to sign in on every visit | You stay signed in for 30 days |
   | Wrong password | The page froze | It shows a clear message |

   For something brand new, put "Did not exist" under Previously. For a single change, two short lines
   ("Previously: ... Now: ...") are enough.
4. **Still open:** anything unfinished, untested or waiting on the user. Skip this part if there is nothing.

Keep it short. Group tiny edits together instead of listing each one.
