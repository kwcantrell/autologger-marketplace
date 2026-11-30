---
name: knowledge-graph
description: The full pipeline that makes a whole AutoLogger show — or every show of a team — searchable as a knowledge graph — conventions first, then one read per session for transcript cleanup, topics, events and a recap written as findable moments, then shared entity pages (in the team wiki for people, bits and topics that span shows), then a check with graph_entity and moments_search — so agents can find moments and clips by person, recurring bit or theme, across shows. Use when the user wants a knowledge graph, a RAG source, "make this show (or team) searchable for clips", or a show processed end to end including cleanup, topics and events. For recaps and shared wiki pages only (transcripts already clean), use detailed-wiki.
argument-hint: "<show or team name or id>"
---

# Build a show knowledge graph

The wiki *is* the graph: pages are entities, `[[links]]` relations, aliases alternate names, and
every citation a **moment** — a session range described by the sentence that cites it and tagged
with the page plus the pages linked in its **claim**: the text from the last `.`, `!`, `?` or `;`
up to the citation (in a list item with at most 3 citations, the whole item; in a paragraph with
one citation, everything up to the end of that citation's sentence — a link in a later sentence
does not tag it). A link tags only the citations after it in its clause, so in a sentence that
walks through several episodes give each part its own citation and separate the parts with `;`
or full stops. A list item is one story: put a comparison across episodes ("in Ep 12 … and again
in Ep 14 …") in a paragraph, or give each episode its own item — a short item citing two
episodes tags both with every link and comes back as a `story_spread` warning. `moments_search` and `graph_entity` serve it
live; `graph_export` and `/api/shows/<id>/export/*.jsonl|.jsonld` download it. Reference:
`/docs/agents/knowledge-graph` on the user's server.

**Two wiki layers.** Each show has its wiki (recaps and show-only pages), and its team has a
shared **team wiki** (`wiki_list {teamId}`, `wiki_upsert {teamId}`; teamId from `teams_list`)
for people, bits and topics that appear in **more than one show** — a host of two podcasts, a
network-wide running joke. A `[[Title]]` on any show page reaches the team page by title or alias
unless that show has its own page of that name, so recaps link team pages exactly like show pages.
A team page can link down to a show page (hub, recap, bit) by title too, when only one show of the
team has a page of that name.
Team pages can't be recaps and have no sessionId: cite with `[label](@<sessionId>:<start>-<end>)`,
or name the session by show code and episode, `[label](@HH-28:<start>-<end>)` (the save rewrites it
to the session id and lists it in `episodeRefs`; a later `wiki_patch` find uses the stored id). Any
page, show or team, may cite sessions of **any show of the team**: a guest's show page cites their
appearance on another show directly, as a moment, instead of a plain-text time. A show page can
also `[[link]]` another show's page when only that show uses the title. Each show's hub is
`kind: "hub"`. `wiki_move` promotes a show page to the team wiki (or back) keeping its
history. `moments_search {teamId}` and `graph_entity {teamId}` search every show of the team at
once; with `showId` they cover that show's sessions, its wiki and the team wiki.

**Needs the knowledge-graph tools** (`moments_search`, `graph_entity`). If the server's tool list
doesn't have them, say so and offer `detailed-wiki` instead.

For one session use `show-wiki`; for recaps and shared pages of an already-clean show,
`detailed-wiki`. This skill is the whole pipeline.

## 0. Plan and cost

`shows_list` → `sessions_list {showId}` (for a whole team: each show's). `teams_list` gives the
team; `wiki_list {teamId, include: "summary"}` lists the team wiki already there — reuse its
titles, never recreate them in a show. Skip sessions whose `transcriptStatus` isn't `done`
(transcribe them first, or leave them out) and say which. Note total audio hours and what exists:
`wiki_list {include: "summary"}` (existing recap titles and their aliases), `categories_list`.
YouTube comments sharpen the graph (audience-flagged moments, what viewers call each bit): check
with `comments_list {showId, limit: 1}`; when sessions imported from YouTube have none, offer
`media_importComments {sessionIds}` first (~20 s per video, one at a time for a team with a
YouTube sign-in; `maxComments: 500` is enough for a whole show; wait with `jobs_list kinds
["youtube_comments"]`).

Tell the user the plan and the cost before starting: about **120k agent tokens per hour of
audio** for stage 2 (cleanup + topics + events + recap from one read) plus ~250k per shared-pages
writer — e.g. 17 one-hour episodes ≈ 2M + 0.5M. Offer a lighter level for big shows (recaps and
topics only, or only named sessions). Make a notes folder in the scratchpad (`<scratchpad>/kg-notes/`).
Only notes files live at its top level (`conventions*.md`, `<sessionId>.md`); give **every agent
its own work folder** for drafts and helper scripts (`<notes>/w-<agent name>/`, e.g.
`w-<first sessionId>` or `w-team`) and say so in its brief — agents sharing one folder overwrite
each other's scripts and drafts mid-run.

## 1. Conventions — you, once, before any parallel work

Read one representative transcript (compact, `stampEverySec: 0`) and write
`<notes>/conventions.md`, which every later agent receives:

- **Speaker roster**: names for host(s) and recurring voices, only as the transcript supports
  them; fixed labels for the rest ("Producer", "Crew", "Clip", "Music", "Guest: <name>"). For
  named crew who speak from the booth, say how to recognise them (how the host addresses them,
  what they handle) so each session agent can rename their stretches instead of leaving
  "Producer 2".
- **Canonical names** of recurring segments/bits, people and running jokes, each with the
  misspellings heard (and, with comments, the names viewers use for them: `comments_list
  {showId, query}` per candidate) — these become shared page titles and aliases in stage 3; fix them now, and
  mark each **team** (heard in other shows of the team, or already a team page) or **show**.
  When the team has several shows, skim one transcript of each other show (or `search {query,
  kinds: ["transcript"]}` per name across the team) before deciding.
  Aliases also tag topics, events and transcript lines that mention them, so only specific names:
  no bare first names ("Tom" — a single name only when it is the one form said on air and nobody
  else in the team has it: "LeeAnn", "Nadav"), no generic words ("the show", "Producer", "the
  special"), no URLs,
  no mishearings, and no surname another page's title contains ("Kreischer" for Bert also tags
  every "LeeAnn Kreischer"). A mispronunciation that is itself the joke on air stays in the
  transcript and becomes an alias, not a rule.
- **The page list**: every shared page stage 3 will write, each with its layer: people, bits
  and topics that come up in two or more sessions (a one-episode guest has no page; that
  episode's recap is their page, and their name stays plain text). A team page
  needs real content (a story, an appearance) in two or more shows; a name-check elsewhere
  doesn't count, so a host of one show is that show's page even when other shows mention them.
  Links reach it all the same: a `[[Title]]` on any page of the team resolves to a team page or
  to a show page whose name only one show uses. Mark entries you could not confirm "(check)".
- **Show rules**: misheard show/host/site/sponsor names → `shows_update {transcriptRules}`;
  names said every episode → `keyTerms`. Match the full misheard name ("Ari Shaffer → Ari
  Shaffir"), never a bare surname or short word: "Shaffer → Shaffir" also rewrote a guest called
  Schaar and two unrelated words. Before saving a rule, `transcript_replace {rules, dryRun: true}`
  on every session of the show and read the samples. Then apply the saved rules to
  already-transcribed sessions with `transcript_replace` without `rules`. Search names across a
  team with `search {teamId, …}`.
- **Event buttons** (`categories_save`, keeping existing ones): for talk shows Segment, Story,
  Funny moment, Quote, Clip played, Ad read, Plug, Callback, Note.
- **Episode order**: when titles carry the on-air number but `episode`/`episodeDate` disagree,
  say which to trust; recaps use the trusted order.

## 2. Per session — one read (parallel)

Run the `session-document` agent, 2–4 sessions per agent, 4–6 agents at a time. Pass: showId; per
session its id, exact recap title, the existing recap's aliases (if any) and previous/next titles;
the conventions file; the fixed list of shared page titles it may link (stage 3 creates them all);
the notes folder and the agent's own work folder. Don't edit shared pages yet.

## 3. Shared pages

Where each page goes:
- **team wiki** (`wiki_upsert {teamId}`) — people, bits and topics marked team in the
  conventions, and any existing show page that turns out to span shows: promote it with
  `wiki_move {pageId, teamId}` (keeps id, history and every link) rather than copying it. A team
  page tells its story and lists its index **by show**, and says how the entity differs between
  shows;
- **show wiki** (`wiki_upsert {showId}`) — everything only this show has, and the show's hub.
  Creating a show page with a team page's title fails with conflict: edit the team page instead.

Writers stay disjoint across both layers: one writer owns the team pages, each show's writer its
show pages.

Follow `detailed-wiki` sections 2–3 (planning, disjoint writers, reading before writing,
`baseRevision`, fact checks), with these additions:

- create pages only for people, bits and topics in **two or more** sessions, titled per the
  conventions file. A writer who finds too little for a planned page drops it and reports it
  with every page that links it; one who finds a team page's content is all in one show reports
  that too, and the show's writer (or you, after the writers finish) writes it in that show's
  wiki — a planned page that other pages link is never just left unwritten; a topic page holds what its segment pages don't (e.g. *Air Travel* gathers
  airline talk outside *Flight Log* and links there for the segment's stories) — never two pages
  with the same items;
- **aliases: specific names only** — nicknames and real alternate spellings, including ones the
  transcript itself uses ("Skank Fest"). No generic words ("the show", "Producer"), no bare first
  names, no URLs or handles, no mishearings (those belong in show rules);
- **layout: `show-wiki` Shared page layout** — fixed `##` sections a site extracts by heading:
  `## Summary` (a person's bio, a bit's or topic's description, the hub's newcomer opening),
  the story told with the real lines (a person's `## Stories`, a bit's `## How it works` and
  `## The story`, a topic's `## The story`), `## Iconic moments` (one verbatim line each,
  `- **Title** — Speaker: "the line" [cite]`), then the complete, clock-labelled
  `## Appearances`. Team pages group the story and the index **by show** (`###`) where it
  differs between shows. The hub is `## Summary`, `## Iconic moments` (the best clips across
  its episodes), `## Episode guide` **once** (a table with summaries, segments and one citation
  per row), then format, schedule, sponsors and contact details said on air, segment debuts and
  dating clues. Fix every `layout` item a save returns;
- every cited sentence has its **own tight citation** (the stretch where it is said, usually
  under ~2 minutes; often a setup and a punchline range), `[[links]]` the other people and bits
  it names in that sentence (topics only where the sentence names them; `show-wiki`, "Links read
  as prose"), and **names its subject** ("Joe DeRosa says…", never
  "He…"); each moment once in the story and once as an index line;
- framing only as the transcript supports it (a crew member who chimes in is not a "co-host");
- writers work from the recaps and notes but **open `transcript_text` around every range they
  cite** to tighten it to the item and to check names and numbers — the notes' ranges are often
  segment-wide. One call per session: `{ranges: [{fromSec, toSec}, …], contextSec: 15, ends: true,
  format: "compact"}` (up to 20 ranges; `ends` prints where each segment ends, for the `to`).
- saves report `unresolvedLinks` as of that moment: sibling pages other writers are still saving
  show up there. They also return the page's own `tagWarnings` and `unheardLinks` (counts and
  the first 5): fix those right after the save instead of linting the whole wiki per page.
  `wiki_lint` at the end is the check that counts. To change only a page's aliases,
  `wiki_patch {pageId, aliases}` (no body needed);
- each writer also returns **recap corrections**: every recap sentence the transcript
  contradicted while they checked a range (session, the recap's words, what is said, the range),
  and mishearings and wrong speaker labels they saw. Writers don't edit recaps or transcripts;
  stage 4 does.

## 4. Verify

0. **Writers' findings first.** Work through the recap corrections the writers returned: open
   each range, relabel the transcript where the content settles the speaker, and fix the recap
   and every shared page that copied the claim (the writer may be wrong; the transcript decides).
   Write the pages the writers handed back (single-show entities) and turn links to dropped
   pages into plain text. On a large run give this to one agent per show group before the checks
   below.
1. `wiki_lint {showId}` per show and `wiki_lint {teamId}` → fix unresolved links, bad citations,
   orphans (a team page linked only from show pages is not an orphan) and `strayBrackets` (a
   nested or broken `[[link]]`) and `proseSeconds` (raw seconds written in prose: cite the
   moment instead). Review every `tagWarnings` block: a short list item whose
   citations are separate stories (`story_spread`) gets one item per story — but an item stating
   one recurring fact with a quote from each episode ("credits the network in all three
   episodes") is fine as it is; a table row whose link columns come before its citation
   (`row_columns`) gets the citation moved before them. Review every `unheardLinks` item too: a
   citation tagging a person who is neither named nor speaking in the cited range (a link that
   belongs to the neighbouring citation, a summary sentence citing the opening) — move the link
   or the citation, and lint again until `counts.unheardLinks` stops dropping (40 are listed per
   call). Both lists carry the block's raw `markdown` to copy into a `wiki_patch` find. An item
   checked and right as it is stays as it is; list those in your report. `untaggableNames` lists titles and aliases too short to tag topics and events (under 3
   characters, except capitals like "AI").
2. `graph_entities {showId}` per show and `graph_entities {teamId}` (every person, bit and topic
   in one call; pass `entities` for a chosen list): `moments` > 0 and the `sessions` match the
   notes. 0 moments means no cited sentence links that page — fix the pages that mention it.
   Compare each entity's `topics` + `events` with the total (`moments_search {kinds: ["topic",
   "event"], countOnly: true}`): one that tags a large share of them (a crew page on every
   event, the hub on everything) has a generic alias — remove it with `wiki_patch {pageId,
   aliases}`. Open `graph_entity` only for an entity that looks wrong (`related`, first moments).
3. Audience coverage (with comments): `comments_list {showId, groupBy: "hotspot", covered: true,
   limit: 10}` lists the show's top hotspots with the wiki citations that overlap each
   (`citations`, `coveredBy`); one with `citations: 0` goes into that session's recap, after a
   look at the transcript there.
4. `moments_search` spot checks: one entity, two entities, a theme query (for team entities
   also `{teamId}`: moments from more than one show); open three results'
   `startSec` with `transcript_text` to confirm the range. Fix pages, not queries.
5. Wide citations: `moments_search {showId, pages: [<shared page>], minDurationSec: 180}` lists a
   page's citations longer than ~3 minutes — segment-wide, not moments: split them into per-item
   citations. Also check
   that shared-page moments link other entities (their `entities` list more than the page
   itself), that no page repeats another page's items or tells a moment twice (once in the
   story, once as an index line), that every row of the hub's episode guide has a citation, and
   that index lines are full sentences with visible clock labels, one moment each.
6. Overreach: reread each story and opening statement against its citations — a thread is not a cause,
   repeated jokes are not an arc, and a name said a few seconds later settles who was meant.
   Check attributions too: for each quote credited to a person ("X says …") in the recaps'
   Iconic moments and on person pages, open the range (`transcript_text {ranges, ends: true}`) and
   compare the words and the speaker label. Where they disagree or don't settle it, or a name's
   spelling is unconfirmed, the sentence must say so in a reader's words (`show-wiki`,
   Citations) — fix confident guesses either way (one run credited a line to the host, another
   to the guest; the transcript settled neither). Then search every wiki for the tool's words on
   pages (`wiki_list {find: "transcri"}`, `"label"`, `"heard as"`) and reword what you find.
   Story headings: `moments_search {showId, kinds: ["citation"], minDurationSec: 180}` also lists
   headings that cite a whole story — cut each to the story's first beat.
7. Generic voices: per session, `transcript_find {patterns: [<crew names from the roster>],
   context: 2}` — where a name is said next to a "Producer 2"/"Speaker N" line, read it and rename
   that voice's stretch if the transcript settles who it is.
8. Leftover misheard names: `search {showId, kinds: ["transcript"]}` per misspelling in the
   conventions file.

## Report

Sessions processed (topics, events, recap citations each) and skipped, shared pages created or
updated (team wiki and show wiki separately, with pages moved to the team wiki), verification results (entities with moment counts; any with 0), open questions left in
pages, and how to use it: `graph_entity` / `moments_search` (`{teamId}` across shows; with `mergeGapSec` for
clips → `compilations_create`), `graph_export` or the `/api/shows/<showId>/export/` files for RAG and graph
databases. Undo: transcript, topic and event changes from each session's **Agents** tab; wiki
pages, show rules and event buttons from the show's **Changes** page, team pages from the team
wiki's changes (`changes_list {teamId}`), and page revisions.

If an AutoLogger tool was missing, failed, or cost far too many calls or tokens along the way — or
something was left for later — file it with the `report-issue` skill when the task is done and
list the issue links in your report.
