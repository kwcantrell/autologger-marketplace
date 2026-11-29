---
name: transcript-cleanup
description: Fix systematic mistakes in a machine transcript of an AutoLogger session — misheard terms and names, mangled numbers and math, generic or wrong speaker labels — and record what was changed. Use when the user asks to clean up, correct or proofread a transcript, when a transcript has repeated errors (e.g. "doctor" for "dr"), or before generating topics, events or recaps from a technical talk or interview.
argument-hint: "[session] [known errors, e.g. \"doctor\" should be \"dr\"]"
---

# Clean up a session transcript

Prevention first (`shows_update`, before importing): `smartFormat: false` for technical talk,
`keyTerms` only for names said in every session (guest names go on the session's own `keyTerms`
— show-wide guest names bleed into other episodes), and `transcriptRules` for fixes that recur.
Rules (`{ find, replace, regex?, wholeWord?, caseSensitive?, preserveCase? }`, run in order)
apply to every transcription and re-transcription; the job result counts their replacements.
Literal case-insensitive rules keep the match's capitalisation by default ("Doctor" → "Dr" at a
sentence start); set `preserveCase: false` to insert `replace` exactly as written.

Errors are usually **systematic**: fix patterns, not single words.

## Steps

1. `sessions_get` — `transcriptStatus` must be `done`. Read the transcript once with
   `transcript_text` `{format: "compact", stampEverySec: 0}` (same-speaker lines merged, a
   `[@seconds]` stamp per segment, which is also that segment's ref for the edit tools) — no second
   pass in lines format. "(transcript is empty: no speech detected)" is final: nothing to clean. The
   result's `totalSegments` and `durationSec` tell you how to page: about 25-minute windows
   (`fromSec`/`toSec`) for hour-long sessions; pages don't overlap. A page that would pass
   `maxChars` (40000 by default) stops early: read on from its `nextFromSec`.
2. **Speakers.** Rename `Speaker 1`, `Speaker 2`, … with `transcript_renameSpeaker` once the
   transcript says who they are; never guess a name it doesn't support. Promos, intro stings and
   music get their own label for just that stretch: `transcript_renameSpeaker` with
   `fromSec`/`toSec` (and no `from` to relabel everyone in the range, e.g. "Promo" for 0–47 s). Clips
   or songs played inside the show get "Clip" / "Music"; an unnamed third voice, "Producer".
   **Merged voices:** diarization sometimes puts two people under one label (two hosts, a
   producer and phone callers). Relabel only the stretches the text settles (a name said, a reply
   to a question, "I" statements only one of them can make) — many stretches in one call with
   `transcript_renameSpeaker {ranges: [{fromSec, toSec, to, from?}, …]}` (add `dryRun: true`
   first to see every line it would relabel) — and leave the rest generic. Never assign long stretches by guess, and say in the notes which attribution is
   uncertain. Afterwards, `transcript_find {speakers: ["Speaker 1", …]}` lists every line still
   under a generic label.
   A line holding two voices: `transcript_splitSegment` with `atText` (the phrase where the second
   speaker starts; prefer it — imported transcripts have interpolated word timings, so `atSec` is
   approximate there) or `atSec`, then rename the new piece. To find them, run `transcript_find` with
   `suspect: true` (`countOnly: true` first for the numbers): it lists turns where a question is
   followed by 20+ more words (`reasons: ["question"]`, `matches` = the question — split right
   after it, `speaker` = the other person) and turns over 60 s (`"long"`). Many hits are
   rhetorical questions — read each one before splitting. Sessions transcribed since the speaker
   fix split most of these automatically; for older ones with many mixed lines,
   `media_retranscribe` is cheaper than splitting by hand (it replaces manual edits — do it first).
3. **List the error patterns** before editing, each with an example and a count
   (`transcript_find` with `countOnly: true` gives per-pattern counts in one call; with `showId` or
   `teamId` instead of `sessionId` it counts every session at once — without `countOnly` it
   returns up to 50 lines grouped by session — and with `speakers` per speaker). Plain patterns
   match inside words ("Bert" in "liberty"): pass `wholeWord: true` for names. Typical:
   - names and brands misheard as common words or as **other key terms** ("Rotten Tom Segura",
     D'Angelo → "Deion Sanders"): search the key terms themselves to spot bleed — the transcribe
     job's result (`jobs_list`) also names key terms glued to other words ("LeeAnnemi");
   - smart formatting: spoken numbers turned into clock times ("four fifty" lb → "04:50",
     regex `\m[0-9]{2}:[0-9]{2}\M`), sponsor URLs glued together;
   - technical talk: "dr" → "doctor", "dsdt", "x2" for "x squared", "onex", "ms" for meters.
4. **Find the lines.** One `transcript_find` call with all patterns (`patterns: [...]`,
   `wholeWord: true` for whole words, `regex: true` for PostgreSQL syntax — regex syntax in a
   plain pattern is refused). The result is `{ total, lines }`; each line lists `matches` and
   `patternIndexes`; `context: 1` adds neighbours; `idsOnly: true` returns just
   `{ id, startSec, speaker }`.
5. **Fix systematic patterns with rules.** `transcript_replace` with `rules` and `dryRun: true`
   returns counts per rule plus 5 trimmed samples (to write every case of a word one exact way,
   e.g. HIMSS/himss → Hims, use one rule with `preserveCase: false`; and, for `caseSensitive` rules,
   `caseNearMisses`: the same words in another case, which the rule skips); review, then run it
   again without `dryRun`. A rule can't tell a quoted mistake (a host mocking the
   mispronunciation) from a real one: look at the samples and leave those stretches out with
   `fromSec`/`toSec`.
   Don't pass `compact: false` — the full before/after of every line can be tens of KB on a long
   session. Add rules that will recur to the show with `shows_update`
   (`transcriptRules`, the full ordered list). Guest-specific fixes stay on the session.
6. **Fix one-off lines** with one `transcript_updateSegments` call (returns `{ updated, ids }`).
   For a word or name inside a line send `{ segmentId, find, replace }` (exact, once in that
   segment); `{ segmentId, text }` replaces the **whole** segment, so send all of it — dropping
   most of a segment's words is refused unless you add `force: true`. segmentId is a segment's `@seconds` start from your
   `transcript_text` read (`"@183.4"`; the edit tools take it with `sessionId`) or an id from
   `transcript_find` (`idsOnly`). Prefer the refs over `transcript_text` `ids: true`, which
   multiplies the output.
   - Write numbers and math **as spoken** ("x squared", "dy dx"), consistently across a show.
   - Fix only clear errors; don't rephrase. If unsure, leave the line and list it.
   - Unchanged words keep their timings, so prefer small edits over rewriting lines.
   - Out-of-order or wrongly split lines: `transcript_mergeSegments` / `transcript_splitSegment`.
   - Don't use `transcript_import` for corrections: `mode: "replace"` overwrites the whole
     transcript, manual fixes included. It is only for bringing in an external transcript (SRT,
     VTT, JSON) or restoring one; it returns a `groupId` (`changes_revertGroup` undoes it, including
     a recording's transcribed status), operators can also import a file themselves with
     **Import transcript…** in the Transcript tab, and
     show transcript rules aren't applied on import — run `transcript_replace` afterwards.
7. **Re-check** with the same `transcript_find` patterns (`countOnly: true`).
8. **Leave a trace.** One `Note` event per pattern family (what, how many lines, time range,
   "corrected by hand") with `events_createMany`. Fix a wrong note later with `events_updateMany`.

## Report back

A table of pattern → replacement → lines fixed → time range, the rules saved on the show, the
speaker renames and splits, and lines you left alone because you weren't sure. Each edit is in the
change log and can be undone from the session's **Agents** tab; a bulk call (a speaker rename,
a `transcript_replace`, a batch of `transcript_updateSegments`) is one group there — "Undo all", or
`changes_revertGroup` with its `groupId` from `changes_list` (also on the show's **Changes** page).
To see where a replace changed a word, and how, `changes_list {sessionId, text: "<word>"}` lists
those edits with the text before and after.

If an AutoLogger tool was missing, failed, or cost far too many calls or tokens along the way — or
something was left for later — file it with the `report-issue` skill when the task is done and
list the issue links in your report.
