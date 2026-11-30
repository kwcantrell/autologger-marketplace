---
name: detailed-wiki
description: Build or rebuild a detailed, cited wiki for a whole AutoLogger show (or a batch of sessions) — an in-depth recap per session where every segment, story and quote cites the session range it comes from, then the show-wide pages (host, recurring people, guests, bits, topics and a hub with an episode guide) updated from those recaps. Use when the user asks for "detailed wikis for each session", to document or fill out a whole show's wiki, or to refresh it after importing many episodes. For the full pipeline including transcript cleanup, topics, events and a searchable knowledge graph, use knowledge-graph.
argument-hint: "<show> [sessions]"
---

# Detailed show wiki

For one session at a time, `show-wiki` is enough. This skill handles a whole show: it reads every
transcript in full, writes detailed cited recaps in parallel, then merges what they found into the
shared pages in one careful pass. Every save is a wiki revision the user can restore; tell them so.

## 0. Scope and plan

1. `shows_list` → `showId`; `sessions_list` for the show (or the sessions the user named). Skip
   sessions whose transcript isn't done (`transcriptStatus`) and say which. Transcripts are read
   once with `transcript_text` `{format: "compact", stampEverySec: 0}` and times taken from the
   per-segment `[@seconds]` stamps (no second pass in lines format). No segments? The text says why (the
   `transcript_text` description lists each case); an empty transcript with status `done` is
   final: skip that session and say so.
2. `wiki_list` with `include: "summary"` (page through `nextOffset`): note existing recap titles
   (kind `session`, tied to `sessionId`), people, topics, bits and question pages, with exact titles
   — for the show and for its team wiki (`wiki_list {teamId}`; teamId from `teams_list`), whose
   pages show pages link by title as if they were the show's.
3. Decide the recap title pattern now (reuse the existing one, e.g. `Ep 4: <Guest>`), so recaps can
   link previous/next and the hub can list them.
4. Tell the user the plan and the cost before starting: N sessions, ~K agents, and roughly 60–70k
   agent tokens per hour of audio for recaps plus ~250k per shared-pages agent (19 one-hour
   episodes ≈ 1.3M + 0.5M). For a large show offer a lighter level: shorter recaps (rundown and best
   moments only) or only the sessions they name.
5. Create a notes folder for this run (e.g. `<scratchpad>/wiki-notes/`) and give every agent its
   own work folder in it for drafts and scripts (`<notes>/w-<agent name>/`); recap agents write their
   notes there, one file per session.

## 1. Recaps — in parallel

Run the `session-recap` agent once per session, several per message (about 4–6 at a time; for big
shows give one agent 3–4 sessions). Pass each: showId, sessionId(s), the exact recap title(s),
previous/next recap titles, the list of existing page titles it may link, and the notes folder. Each
agent reads the whole transcript, rewrites only its recap, writes **notes for shared pages** (with
citations) to `<notes folder>/<sessionId>.md` and returns only a short summary. Don't edit shared
pages yet.

## 2. Plan the shared pages

From the notes, decide:
- updates to existing pages: the host(s), recurring people, guests, bits, topics, the hub;
- **new pages** only for people, topics and bits that come up in **two or more** sessions; fix their
  exact titles and kinds now (e.g. "Tom's weight" topic, "Joe Rogan" person, "Be funny!" bit);
- **running bits, checked against the audience** (when the show's sessions have YouTube
  comments). For each candidate bit, `comments_list {showId, query: "<name or phrase>", replies:
  false, groupBy: "session"}` with every spelling (`show-wiki` Audience comments; `OR` joins
  spellings in one query): count the **sessions** it comes up in (`total`), not the comments. Five or more sessions (or a third of a short show) back a bit page;
  the names viewers use for it are alias candidates. Then look for bits no notes mention: read the
  show's most-liked top-level comments (`comments_list {showId, replies: false, limit: 200}`) for
  segment names, catchphrases and nicknames that keep coming up, and check each with `search`
  (`kinds: ["transcript", "topic"]`) before it becomes a candidate. Ignore generic words ("cool
  guy" as plain praise), sign-offs one commenter repeats, and timestamp-list comments. A sponsor
  is a bit only when the show itself jokes about the read, not when only viewers do. Comments
  are evidence for what recurs, never a citation: pages cite transcript ranges;
- which of them belong in the **team wiki** (they also appear in other shows of the team, or a
  team page exists): update those there (`wiki_upsert {teamId}`), add this show's items under a
  heading for the show, and promote show pages that span shows with `wiki_move {pageId, teamId}`.

## 3. Shared pages — disjoint agents

Writers of shared pages must never edit the same page. Split them, for example:
- **show-wide agent**: host and recurring people, bits, topics, the hub, and creating every new page;
- **guest agent**: one page per guest (who they are as said on the show, highlights from their
  episode, mentions in other episodes found with `search`, links to topic pages).

Give both the notes folder, the fixed list of new page titles (both may link them) and these rules:
read before writing; keep titles, aliases and voice; lay pages out per `autologger:show-wiki`
Shared page layout (story with the real lines, best-of, then a clock-labelled index); convert bare timecodes to citations; never invent facts;
`wiki_patch` for small edits (its result lists `unresolvedLinks`, like `wiki_upsert`'s; an edit
with `all: true` replaces every occurrence outside existing links and citation labels, e.g. to
link each mention of a name at once; `wiki_list {find}` returns the raw Markdown lines holding a
text, to copy an exact `find` without reading whole pages); long bodies drafted in local files go
up with `wiki_createUpload` + `curl -sfT <file> <uploadUrl>` and `bodyUploadId`; `baseRevision` (the revision you read) on every edit of an
existing page, and on `conflict` re-read and redo rather than overwrite; check every fact against the recap or `transcript_text` before saving
— drop what can't be confirmed rather than keep it.

The hub page (`kind: "hub"`, one per show), in the fixed sections of Shared page layout:
`## Summary` (a newcomer's opening), `## Iconic moments` (the best clips across episodes),
`## Episode guide` (a table, `[[recap]]` + one line each), then sections linking recurring
people, topics, bits and question pages. Every page keeps its kind's fixed `##` sections; fix
the `layout` items a save returns.

## Citations (all pages)

Follow the Citations section of the `show-wiki` skill (load it); recaps label citations with
the start time, `[HH:MM:SS](@<startSec>-<endSec>)`. For progress, `wiki_list` with `citesSession`, `countOnly: true` and `limit: 1` gives `total`
(citing pages) and `citationTotal` per session without pulling every range.

## Accuracy

Agents tend to fill gaps from memory. Require that every paragraph is checked against
`transcript_text` before saving, that speakers are attributed by content (diarization can merge or
swap speakers), and that names not in the transcript are left out. A `[[link]]` to a page that
doesn't exist is reported as a candidate page, not silently deleted.

## 4. Check and report

`wiki_lint` for the show: fix `unresolved` links, `badCitations` and `orphans` (link orphans from
the hub or a topic). Report: recaps rewritten (with citation counts), shared pages updated, new
pages created, anything skipped. Mention the user can now ask questions with the `autologger-ask`
plugin, whose answers cite these pages' sessions, and that every save can be restored from the
page's revisions or undone from the show's **Changes** page.

If an AutoLogger tool was missing, failed, or cost far too many calls, file it with the
`report-issue` skill when done.
