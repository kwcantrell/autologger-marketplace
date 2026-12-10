---
name: log-moments
description: Find moments in an AutoLogger session transcript (laughs, ad reads, guest intros, quotable lines, mistakes, anything the user names) and log them as timecoded events using the show's event buttons. Use when the user asks to "log", "mark", "tag" or "find and log" moments in a session.
argument-hint: "[what to log] [session]"
---

# Log moments as events

Operators normally log events live with hotkeys. This skill fills in what they missed, after the
fact, from the transcript.

## Steps

1. Resolve the session (`sessions_list` / `sessions_get`). Note `frameRate` and
   `transcriptStatus`; without a transcript, stop and say why. `sessions_get` also lists the
   show's event buttons as `categories` — no `categories_list` call needed. Prefer an existing
   button whose name fits what the user wants to log and pass its name as `category`. Only use a
   free `category` name when nothing fits, and tell the user you did (free labels show in grey).
   - `dropdown` buttons take a `value` from their `options`.
   - `toggle` buttons take `value` = the button's `onLabel` or `offLabel`.
2. `events_list` (`{ id, atSec, category, message }` per event by default) — skip moments the
   operator already logged (same category within ~10 s). `atSec` is seconds on the transcript's
   scale.
3. Read `transcript_text` once with `{format: "compact", stampEverySec: 0}` (page long sessions
   with ~25-minute `fromSec`/`toSec` windows) — every turn and sentence start has a `[@seconds]` stamp, so
   no second pass in lines format. No turns? The text says why (the `transcript_text` description lists each case and what to do); an empty transcript with status `done` is final: skip the session. Pick the moments.
   Be selective: an editor wants the moments that matter, not every chuckle.
4. Log them in one call with `events_createMany`, each with `atSec` taken from the nearest
   `[@seconds]` stamp and a short `message` quoting or describing the moment. It returns
   `{ ids, freeLabels }`: any `freeLabels` entry is a name that matched no button — fix a typo
   with `events_updateMany`, or mention the free label if it was intended. To correct events
   afterwards (message, time, button), use one `events_updateMany` call instead of many
   `events_update` calls.

## Report back

A table of time (HH:MM:SS), button, message. Mention that every event is tagged as created by the
agent and can be undone from the session's **Agents** tab.

If an AutoLogger tool was missing, failed, or cost far too many calls or tokens along the way — or
something was left for later — file it with the `report-issue` skill when the task is done and
list the issue links in your report.
