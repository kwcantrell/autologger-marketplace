---
name: knowledge-graph
description: The whole-show (or whole-team) pipeline for AutoLogger wikis — conventions first, then one read per session for transcript cleanup, topics, events and a cited recap, then shared pages for people, bits and topics (in the team wiki when they span shows), then a check — so agents can find moments and clips by person, recurring bit or theme. Use when the user wants a knowledge graph, a RAG source, "make this show (or team) searchable for clips", detailed wikis for every session, a whole show's wiki filled out or refreshed after an import, or a show processed end to end. Level `recaps` skips cleanup, topics and events for shows whose transcripts are already clean.
argument-hint: "<show or team> [recaps] [sessions]"
---

# Build a show knowledge graph

The wiki *is* the graph: pages are entities, `[[links]]` are relations, aliases are other names,
and every citation is a **moment** filed under the pages its sentence links. `moments_search`
and `graph_entity` serve it live; `graph_export` and `/api/shows/<id>/export/*.jsonl|.jsonld`
download it. All writing rules (recap and shared page layouts, citations, how links tag moments,
aliases, audience comments) are in the `show-wiki` skill: load it once and hand its section
names to agents instead of restating them.

**Two wiki layers.** Each show has its own wiki (recaps, the hub, show-only pages); its team has
a shared **team wiki** (`wiki_list {teamId}` / `wiki_upsert {teamId}`; teamId from `teams_list`)
for people, bits and topics with real content in **more than one show**. A `[[Title]]` on any
show page reaches a team page unless the show has its own page of that name, so links work the
same for both. Any page may cite sessions of any show of the team; a team page names the session
with `@<sessionId>:` or a show code and episode (`[label](@HH-28:<start>-<end>)`). `wiki_move
{pageId, teamId}` promotes a show page to the team wiki, keeping its history and links.

**Levels.** `full` (default): cleanup, topics, events and recap per session. `recaps`: recaps
only, for transcripts that are already clean. Either can be limited to named sessions. Without
`moments_search` / `graph_entity` on the server, run it anyway and skip the graph checks in
stage 4. For one session, use `show-wiki`.

## 0. Plan

1. `shows_list` → `sessions_list {showId}` (for a team, every show's). Skip sessions whose
   `transcriptStatus` isn't `done` and say which.
2. What exists: `wiki_list {showId, include: "summary"}` and `wiki_list {teamId, include:
   "summary"}` (reuse existing titles and recap titles; never recreate a team page in a show),
   `categories_list`.
3. YouTube comments sharpen the graph (audience favourites, what viewers call each bit):
   `comments_list {showId, limit: 1}`. When YouTube sessions have none, offer `media_importComments
   {sessionIds, maxComments: 500}` first and wait with `jobs_list kinds ["youtube_comments"]`.
4. Tell the user the plan and cost: about **120k agent tokens per hour of audio** at `full`
   (60–70k at `recaps`) plus ~250k per shared-pages writer — e.g. 17 one-hour episodes ≈ 2M +
   0.5M. For a big show offer `recaps` or named sessions only.
5. Notes folder: `<scratchpad>/kg-notes/`. Only notes live at its top level (`conventions.md`,
   `<sessionId>.md`); every agent gets its own work folder `<notes>/w-<agent name>/` for drafts
   and scripts, named in its brief.

## 1. Conventions — you, once, before any parallel work

Read one representative transcript (`transcript_text {format: "compact", stampEverySec: 0}`)
and write `<notes>/conventions.md`, which every agent receives:

- **Speaker roster**: names for hosts and recurring voices, as the transcript supports them;
  fixed labels for the rest ("Producer", "Crew", "Clip", "Music", "Guest: <name>"); for named
  booth crew, how to recognise them (how they're addressed, what they handle).
- **Canonical names** of recurring people, bits and running jokes, with the misspellings heard
  and the names viewers use (`comments_list {showId, query}`), each marked **team** or
  **show**. With several shows, skim one transcript of each other show or `search {teamId,
  query, kinds: ["transcript"]}` per name before deciding.
- **Page list**: every shared page stage 3 writes, with its layer and aliases (`show-wiki`
  Aliases). Only people, bits and topics with content in **two or more sessions**; a one-episode
  guest stays plain text in their recap. A team page needs real content in two or more shows,
  not a name-check. Mark unconfirmed entries "(check)".
- **Show rules**: misheard show, host, site and sponsor names → `shows_update {transcriptRules}`;
  names said every episode → `keyTerms`. Match the full misheard name, never a bare surname or
  short word; dry-run every rule (`transcript_replace {rules, dryRun: true}` on each session)
  and read the samples, then apply saved rules with `transcript_replace` without `rules`.
  Corrections are kept when a session is transcribed again; a fix that recurs across sessions
  goes to the show with `transcript_promote {sessionId, rules?, keyTerms?}` (undoable).
- **Event buttons** (`categories_save`, keeping existing ones); for talk shows Segment, Story,
  Funny moment, Quote, Clip played, Ad read, Plug, Callback, Note.
- **Recap titles and order**: the title pattern (reuse the existing one) and, when titles and
  `episode`/`episodeDate` disagree, which order to trust.

## 2. Sessions — one read each, in parallel

Run the `session-document` agent, 2–4 sessions per agent, 4–6 agents at a time. Pass: showId;
the level; per session its id, exact recap title, the existing recap's aliases and the
previous/next titles; the conventions file; the page list (it may link every title: stage 3
creates them all); the notes folder and the agent's work folder. Shared pages wait.

## 3. Shared pages

**Plan from the notes.** Confirm the page list against what the agents found: new pages only for
two or more sessions; a planned page with too little content is dropped and its links become
plain text. With comments, check each candidate bit with `comments_list {showId, query:
"<every spelling, joined with OR>", replies: false, groupBy: "session"}`: five or more sessions
(or a third of a short show) back a bit page, and the names viewers use are alias candidates.
Comments are evidence that something recurs, never a citation.

**Disjoint writers.** One writer owns the team pages; each show's writer owns that show's pages
and hub (split a big show into a people writer and a bits-and-topics writer). No page has two
writers. Give each: the notes folder and its work folder, the conventions file, the final page
list, its pages, and these rules:

- lay pages out per `show-wiki` Shared page layout; team pages group the story and the index by
  show (`###`) where they differ;
- work from the recaps and notes, but open the transcript around every range cited
  (`transcript_text {ranges: [...], contextSec: 15, ends: true, format: "compact"}`, up to 20
  per call) to tighten it to the item and check names and numbers — note ranges are often
  turn-wide;
- read before writing and pass `baseRevision`; on `conflict` re-read and redo. Small edits with
  `wiki_patch`; long bodies via `wiki_createUpload` + `curl -sfT <file> <uploadUrl>` and
  `bodyUploadId`;
- fix what each save returns (`badCitations`, `layout`, `tagWarnings`, `unheardLinks`,
  `wideCitations`, `toolWords`); `unresolvedLinks` may be sibling pages still being written;
- don't edit recaps or transcripts. Return **recap corrections** — every recap sentence the
  transcript contradicted (session, the recap's words, what is said, the range) and any
  mishearings or wrong speaker labels seen — plus planned pages dropped, or found to belong to
  one show only.

## 4. Check

1. **Writers' findings.** Open each reported range; fix the transcript labels where the content
   settles the speaker, then the recap and every page that copied the claim (the transcript
   decides, not the writer). Write the pages handed back; unlink dropped pages. On a large run,
   one agent per show does this.
2. **`wiki_lint`** per show and for the team. Fix every list it returns until the counts stop
   dropping: `unresolved`, `orphans`, `badCitations`, `strayBrackets`, `proseSeconds`,
   `wideCitations`, `toolWords`, `untaggableNames`, `layout`, `tagWarnings`, `unheardLinks`.
   Review items (all but the first four kinds) that are right as written stay; list them in
   your report.
3. **`graph_entities`** per show and for the team: every entity has `moments` > 0 in the sessions
   the notes expect (0 means no cited sentence links it — fix the pages that mention it), and no
   `broadNames` alias (remove it with `wiki_patch {pageId, aliases}`).
4. **Spot checks.** `moments_search` for one entity, two entities and a theme (team entities also
   with `{teamId}`); open three results with `transcript_text` to confirm the range. Fix pages,
   not queries. Check attributions the same way: for a few recaps and person pages, open the
   ranges of the quotes credited to someone (`transcript_text {ranges, ends: true}`) and fix
   confident guesses per `show-wiki` Citations. With comments, `comments_list {showId, groupBy: "hotspot", covered: true, limit:
   10}`: a top hotspot with `citations: 0` goes into its recap after a look at the transcript.
5. **Transcripts** (`full` level): per session, `transcript_find {patterns: [<crew names>],
   context: 2}` to name generic voices the content settles, and `search {showId, kinds:
   ["transcript"]}` per misspelling in the conventions for leftovers.

## Report

Sessions processed (topics, events, recap citations each) and skipped; shared pages created or
updated, team and show wikis separately, and pages moved to the team wiki; check results
(entities with moment counts, review items left as written); open questions left in pages. How
to use it: `graph_entity` / `moments_search` (`{teamId}` across shows; `mergeGapSec` for clips →
`compilations_create`), `graph_export` or the `/api/shows/<showId>/export/` files for RAG and
graph databases, and the `autologger-ask` plugin for questions. Undo: transcript, topic and event
changes from each session's **Agents** tab; wiki pages, show rules and event buttons from the
show's **Changes** page; team pages from `changes_list {teamId}`; any page from its revisions.

If an AutoLogger tool was missing, failed, or cost far too many calls or tokens — or something
was left for later — file it with the `report-issue` skill and list the issue links.
