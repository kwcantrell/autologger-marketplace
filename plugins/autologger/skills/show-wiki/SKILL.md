---
name: show-wiki
description: Write a session recap and keep an AutoLogger show wiki up to date — people, recurring bits and topics, linked with [[Title]]. Use when the user asks to update the wiki, write a recap, or document who/what appeared in an episode.
argument-hint: "[session]"
---

# Update the show wiki

Each show has a wiki of Markdown pages: `person`, `topic`, `bit` (recurring segments and running
jokes), `session` (one recap per session) and `question` (an answered question — the show's
knowledge base, written by the `autologger-ask` plugin). Pages link to each other with `[[Title]]`
or `[[Title|label]]`; aliases also match. The show's team also has a shared **team wiki**
(`wiki_list {teamId}`; teamId from `teams_list`) for people, bits and topics that span its shows:
a `[[Title]]` on a show page reaches a team page when the show has no page of that name, so link
team pages like any other and edit them with `wiki_upsert {teamId}` / `wiki_patch` — never create
a show page with a team page's title (that save fails with conflict).

The wiki is a knowledge base: back facts with **citations** (see Citations below).

This skill is also the rulebook every AutoLogger wiki writer follows: Recap layout, Shared page
layout, Citations, How links tag moments, Aliases and Audience comments below. For a whole show or
many sessions at once, use the `knowledge-graph` skill (its `recaps` level when the transcripts
are already clean).

## Steps

1. Resolve the session; `sessions_get` gives `showId`.
2. Read the source: `transcript_text` once with `{format: "compact", stampEverySec: 0}` (paged
   for long sessions; cite times from the per-segment `[@seconds]` stamps, no second pass in lines
   format), `topics_list`, `events_list` (both return compact rows by default). No segments? The text says why (the `transcript_text` description lists each case and what to do); an empty transcript with status `done` is final: skip the session.
3. Read the wiki before writing: `wiki_list` for the show returns `{ pages, total, nextOffset }`
   (50 per page by default, `limit` up to 200; pass `offset: nextOffset` until it is null).
   `include: "summary"` adds each page's first paragraph; `include: "body"` the full text (large —
   filter by `kind` and page it) — one call instead of a `wiki_get` per page. Do the same for
   the team wiki (`wiki_list {teamId, include: "summary"}`) so you reuse its titles. Then `wiki_get` the
   pages you will change. Update existing pages — `wiki_upsert` without
   `pageId` matches by title or alias, so reuse the exact existing title.
4. Recap page: `wiki_upsert` with `kind: "session"` and `sessionId` (returns
   `{ id, title, kind, revision, unresolvedLinks, citationCount, badCitations, clampedCitations }`
   instead of echoing the page; `wiki_patch` returns the same). For a detailed recap follow
   Recap layout below; a quick one is Summary, Iconic moments and `[[links]]` to
   people and bits. If the session already has a recap (often a detailed one from
   `knowledge-graph`), don't replace it with a short one: add to it with `wiki_patch` and
   `baseRevision`, keeping its structure. `bodyMd` is
   raw Markdown stored as sent — don't JSON-escape quotes or newlines inside it.
5. People and bits: add what this session revealed (new facts, callbacks, quotes) under a dated
   heading, each with a citation, and link back to the recap. Create a page only for someone or something that will
   matter again; keep facts grounded in the transcript — never invent biography.
6. Keep each page's existing structure and tone; don't rewrite what you didn't need to change.
   For a one-line fix or an addition use `wiki_patch` (`edits: [{ find, replace }]` — each `find`
   must match exactly once — and/or `append`, which needs no `wiki_get` first) instead of
   resending the whole body. When you edit a
   page you read earlier, pass `baseRevision` (its `revision` from `wiki_get` / `wiki_list`): if
   someone saved it since, you get `conflict` and nothing is saved — re-read it, redo your edit on
   the current text and retry with the new revision, so you never overwrite their change. Every save is
   a revision the operator can restore; wiki changes can also be undone from the show's **Changes**
   page (`changes_list` with `sessionId: null` lists show-level changes, `entity` filters by kind,
   `clientName` to one agent or Companion deck; `shows_get` lists the show's `mcpClients` and
   `companionDevices`).
7. Fix citations as each save reports them (see Citations), and links too: every `wiki_upsert` /
   `wiki_patch` result lists `unresolvedLinks` — `[[links]]` in that page with no matching page
   yet. Create those pages or fix the titles as you go, or leave a link dim on purpose and say so.
   The result also lists the page's own `tagWarnings` and `unheardLinks` when it has some (links
   that tag a citation they are not about; see `wiki_lint`): fix them with `wiki_patch` now.
   Run `wiki_lint` for the show only after a larger batch of edits, for what single saves don't
   show: pages nothing links to (`orphans`) and older broken links or citations.

## Recap layout

The layout every detailed recap follows (`knowledge-graph`'s `session-document` agent points
here). A recap is written for a fan who
missed the episode, and each cited sentence is also a search moment, so it serves both. Its
`##` sections are **fixed**, in this order, because a site is filled from them by heading (an
episode page's description from Summary, its featured stories from Main stories, clips and the
home hero from Iconic moments); other `##` sections may sit between them. Saves and `wiki_lint`
list departures as `layout`. The episode's topics and events already chapter it minute by
minute and are searchable on their own: don't repeat them as a full rundown.

```
**Show:** [[Show]] · **Episode:** 884 (2026-11-05) · **Host:** [[Host]] · **Guest:** Name

## Summary
<What the episode was, 3–5 sentences for a fan deciding whether to watch: who is on, the
premise, the mood, the story everyone will talk about. No citations.>

## Main stories
### <A story, titled specifically: "Sam Tripoli's taser fight league", not "Segment 3"> [00:59:19](@3559-3575)
<2–6 sentences telling it: the set-up, what happened, the line that landed (quoted), how the
room reacted. Every specific claim cites its range.>

### … (4–8 stories per episode: the ones a fan would retell)

## Iconic moments
- **<Two to five word title>** — [[Speaker]]: "<the line as said, one to three sentences>" [00:23:05](@1385-1404)
- … (6–12: the clips a fan would share)

## Running bits and callbacks
- <recurring bits, catchphrases, callbacks to other episodes, with [[links]] and citations>

## Also in this episode
- [00:12:36](@756-817) **<Two to four word label.>** <one full sentence per moment the stories
  don't cover, in running order, naming who and what: smaller stories, side remarks, clips
  played — nothing clip-worthy missing>

## Sponsors and plugs
- [00:10:39](@639-715) **<Brand.>** <who reads it, the code and URL as said, the offer>

← [[previous recap]] · [[next recap]] →
```

- **Iconic moments are clips, word for word.** Each item is one line in exactly the form
  `- **Title** — Speaker: "the line" [cite]`: a short title a fan would put on the clip, who says
  it (a `[[link]]` when they have a page, else the name as said; "one of the hosts" when it
  isn't clear), the words as said (copied from the transcript, trimmed with "…", at most
  three sentences), and one citation of just that line (under ~30 s, at most 90). Quote last:
  the citation right after the closing quote mark, so the moment's text is the whole line. No
  paraphrase, no commentary after the quote; a back-and-forth is two items or one quote with
  " — " between speakers. Choose for a fan: the biggest laughs, the lines viewers quote in the
  comments (the strongest confirmed hotspots belong here), the guest's best line, the surprise.
- **Summary is for a fan.** It says why the episode is worth watching, in plain words; the
  stories carry the detail.
- **Summary carries no citation** (or only one for a specific moment it quotes).
  Never cite the whole episode: such a citation is a "moment" an hour long that names every
  subject, so it turns up for every search and as each linked page's first moment.
- **Cover the episode.** Stories and "Also in this episode" together leave out nothing a clip
  editor would look for. The stories carry the telling; "Also" stays in running order, one
  sentence per moment (each is a search result read on its own, so not a bare fragment), and
  merges small beats of one stretch into one line rather than growing past ~40 lines.
- **Make the index scannable.** Each "Also in this episode" line opens with a short bold label
  for the beat ("**Sober from dick.**", "**The five burglars.**") before its sentence: a reader
  hunting a moment scans the labels, not sixty sentences. (In a blind test readers found
  moments faster in a labelled rundown than in unlabelled lines, in four recaps of six.) Vary
  how lines open: a list where every line starts "[[Host]] says" is tiring and can't be scanned.
- **The index is not optional.** "Also in this episode" is there even when every segment got
  its own story: it is how a reader finds a moment by scanning, and it lists what the stories
  left out (in a blind test readers found moments slower in the one recap that dropped it).
- **The page is for readers only.** Notes for whoever asked for it (candidate pages, what the
  tool could not tell, "the recaps list no sponsor read", "the diarizer mixed both hosts") go in
  your report, never in the page. Say an uncertainty in a reader's words (Citations); saves
  list the tool's words left on a page as `toolWords`.
- **A solo episode still has stories.** A monologue is told the same way: titled sections for
  its main arguments or riffs, with the lines as said, then the labelled index. Don't flatten it
  into one long list of "he says".
- **Write times as citations, never as numbers in prose** ("comes back to it at 5577" means
  nothing to a reader): cite the moment, and let its label show the clock.
- **Quote, don't paraphrase.** Iconic moments and the stories use the line as said ("I'm on life"),
  not "they discuss X".
- **Sentences are moments.** One citation per sentence, at its end (two citations in one
  sentence both get the whole sentence as their text; a `;` starts a new claim, which then
  needs its own subject); the sentence names who and
  what (full name at its first mention in a section, then the first name or an alias the page
  has — aliases tag too), never opening on "He…" or "She…": a moment is read on its own. Link
  the people a story is about in the sentences about them, not only in its first line, so person
  searches find every moment.
- **A link tags only the sentence it is in.** Write the `[[link]]` as the name inside the
  sentence, before its citation ("[[Joey Diaz]] says no" tags Joey Diaz; "Joey Diaz says no"
  tags nothing). Never after the full stop (`…no. [[Joey Diaz]] [cite]` attaches the name to the
  next sentence) and never as "(see [[Joey Diaz]])".
- **Links read as prose.** A link sits on a name the sentence would use anyway
  (`[[Bert Kreischer|Bert]] says…`); never bend a sentence to carry one ("says of [[Religion]]",
  "the phone of [[Bert Kreischer]]", a topic tacked on the end). People and bits are named in the
  sentences about them, so they get their links there. A topic the sentence doesn't name stays
  unlinked in it — the topic's own page cites the moment — or is linked on the words that mean
  it (`[[Religion|the church]]`). One link per page per sentence: a recap with 150 links for 90
  sentences is hard to read (a blind test marked such pages down for it).
- **Abbreviations don't end a sentence**: "Dr. Drew", "Mr. Wonderful", "M. Night Shyamalan" and
  "Ep. 28" keep the links before them; write them normally.
- **Attribution first, quote last.** When a quote ends in its own `?`, `!` or `.`, write who
  says it before the quote and put the citation right after the closing quote mark:
  `[[Christina P]] asks "Am I losing everybody?" [00:29:50](@…)`. The other order
  (`"Am I losing everybody?" [[Christina P]] asks [cite]`) starts a new sentence after the quote:
  the moment's text is then only "Christina P asks", and a search for the line finds nothing.
- **Clock labels.** Citations are labelled with their start, `[HH:MM:SS](@start-end)`, so a reader
  can scan times. A story heading's citation is where to start watching: the story's first beat,
  about a minute at most, never its whole span (a heading is a moment whose only text is the
  heading, and a five-minute one turns up in every search). On a page citing several
  episodes the episode goes first (`[Ep 28, 1:12:27](…)`, `[YBT 28 · 1:12:27](…)`): a save
  corrects a label's clock to the cited start either way.
- **No duplicate lists.** A moment told in a story isn't repeated in "Also"; an Iconic moment
  may reappear in its story only as the quote.
- An episode with a fixed format (letters, headlines, games) may name its `###` stories after
  its segments; the same rules apply.

## Shared page layout

Bit, topic and person pages and the hub follow the same idea as recaps: tell it for a fan, with
the real lines, then a complete, clock-labelled index for finding clips. (Blind tests on bits,
topics, people and hub openings preferred this to synthesis bullets plus by-episode lists in
every pair, found clips as well or better, and search found as many moments.) Their `##`
sections are fixed too, in this order, so a site can fill a person's bio, a topic's
description and its clips from them; other `##` sections may sit between them.

- **Person**: `## Summary` — who they are on the show(s), as said on air, 2–4 sentences (their
  role first: host, co-host, producer, guest; this becomes their bio); `## Stories` — a profile
  through their best stories, a `###` per theme (family, career, on-air habits), quoting them;
  `## Iconic moments`; `## Appearances` — one sentence per appearance with its clock label, ad
  reads and plugs grouped in their own line rather than left as a catch-all.
- **Bit** (a segment, running joke, catchphrase): `## Summary` — one or two sentences on what it
  is (this becomes its description); for a format bit `## How it works` (rules, ratings, how it
  ends); `## The story` — 2–4 short paragraphs (first time with the line, how it escalated, its
  best instances quoted, what viewers call it); `## Iconic moments`; `## Appearances` — one
  sentence per instance, clock label first, grouped by episode, or by theme where that's how fans
  hunt them ("every Leroy name").
- **Topic** (a story or theme across episodes): `## Summary` — what it is and why it keeps
  coming up; `## The story` — the story so far in order, in the words used, with who said it
  (`###` sections when it is long); `## Iconic moments`; `## Appearances` — one sentence per
  moment, clock label first.
- **Hub**: `## Summary` — 3–6 sentences for a newcomer: what the show is, who hosts, what an
  episode feels like, the bits and people fans love (this becomes the show's description; at
  most one citation). State only what the episodes show: "each episode opens with…" needs every
  episode checked. `## Iconic moments` — the 8–12 best clips across its episodes (the episode
  first in each label), so the hub is worth reading and not only a table. `## Episode guide` —
  the table, one citation per row. Then reference sections as needed (people, running bits and
  topics, sponsors, schedule).

**Iconic moments** on every page are in the recap form, one line each:
`- **Title** — Speaker: "the line as said" [Ep 28 · 00:23:05](@<sessionId>:1385-1404)` — the
clips a fan would share about this person, bit or topic, copied from the transcript, never two
pages' lists the same.

Index lines are search results read on their own: a full sentence each, naming who and what, one
moment per line (never several citations strung on one line with `;`), with the clock time
visible in the label (`[00:23:05](@<sessionId>:1385-1404)`, or `[Ep 28 · 00:23:05]` on pages
spanning episodes) — a bare `[Ep 28]` hides the time. A moment told in the story appears once in
the index as one line, and no two pages list the same items (a topic page links the bit page
for the bit's stories). No dates or sequences the sources don't give.

## Citations

The rules every AutoLogger wiki writer follows. Syntax, end-of-audio clamping and the `badCitations` codes are in the `wiki_upsert`
tool description — read it rather than guessing.

- A citation links a claim to the session range it comes from, in seconds from the session start
  (the `[@seconds]` stamps of `transcript_text`). Prefer it to a bare `HH:MM:SS`.
- On a recap use the short form for its own session, `[label](@<startSec>-<endSec>)`; on any
  other page name the session, `[label](@<sessionId>:<startSec>-<endSec>)`.
- Start at the set-up line, end where the moment ends plus ~2 s; never past the session's audio
  end (`audioSeconds` in `sessions_get`).
- A timecode label should match the range (`t`, and `to` for a range label like
  `1:01:01–1:02:00`); when it doesn't, the save rewrites that timecode to the range and lists it
  in `relabeledCitations` — a later `find` must use the stored label.
- Every specific claim gets one, checked against the transcript text you read — no facts from
  memory.
- **Say what the sources don't settle, in the sentence itself, in a reader's words.** Credit a
  line by what the words show first ("my wife LeeAnn" is Bert, whoever the label says), then by
  its speaker label. Machine transcripts merge two voices into one turn: when a turn holds both
  and the content doesn't settle who speaks, write "one of the hosts says…" or leave the name
  out; when viewers credit a quip to someone else, "viewers credit Tom; it isn't clear who says
  it". Never pick one confidently, and never explain it with the tool's words ("the transcript
  keeps it in Kevin's turn", "labelled Chris", "as transcribed"). A name heard but not confirmed
  is "a name that sounds like Katie Fang"; state only what was said, not who it must have been
  ("a Cuban federal judge was the last tested", not the name you inferred).
- **Nothing that isn't said.** No added detail to make a sentence read better ("his dog Bandit"
  when only "Bandit" is said, "an open micer" for "this kid", a year, a place, who phoned whom).
  A quote is the words as said: trim it, don't reword it or join two lines into one.
- **Framing only as the sources support it.** A crew member who chimes in is not a "co-host", a
  thread is not a cause, repeated jokes are not an arc, and a name said a few seconds later
  settles who was meant. Check whether a line is a played clip before calling it a flub.
- **Check before saving.** For every sentence that quotes a line or says who said or did
  something, look at its range again (`transcript_text {ranges, ends: true}`, up to 20 ranges per
  call, when the turn holds two voices or you're unsure): the speaker by the words themselves,
  each name and number, the quote's words. Most errors found in testing were a line given to the
  wrong host and details nobody said.
- **Tight ranges.** A citation covers the stretch where its sentence is said, usually under ~2
  minutes (often a setup and a punchline range); saves list longer ones outside tables as
  `wideCitations`.
- Fix every `badCitations` entry from the save result with `wiki_patch` straight away; after a
  clamp (`clampedCitations`), later `find` strings must use the stored end.

## How links tag moments

`moments_search` and `graph_entity` read every citation as a **moment**: its session range,
described by the sentence that cites it, filed under the page it is on plus the pages
`[[linked]]` in its **claim**:

- in a paragraph, the citation's sentence (from the last `.`, `!`, `?` or `;` up to the
  citation); in a paragraph with one citation, everything up to the end of that sentence;
- in a list item with at most 3 citations, the whole item — so a list item is one story. Give
  each episode its own item, or put a comparison across episodes ("in Ep 12 … and again in
  Ep 14 …") in a paragraph with one citation per part (saves flag a short item citing separate
  stories as `story_spread`; one recurring fact with a quote from each episode is fine);
- in a table row, the citation's cell and the cells before it: put the citation before
  link-only columns (`row_columns`);
- a heading with a citation is a moment whose only text is the heading.

Topics, events and transcript lines are tagged by name instead: a page's title or an alias said
as whole words (3+ characters, or two capitals like "AI"). Saves also list `unheardLinks`: a
person linked to a citation whose range neither names them nor has them speaking — move the link
or the citation.

## Aliases

Nicknames and real alternate spellings, including ones said on air ("Skank Fest") or used by
viewers. Aliases tag topics, events and transcript lines too, so **specific names only**: no bare
first names (a single name only when it is the one form said on air and nobody else in the team
has it), no generic words ("the show", "Producer", "the special"), no URLs or handles, no
mishearings (those become show rules in `transcript-cleanup`), and no surname that another page's
title contains ("Kreischer" for Bert also tags every "LeeAnn Kreischer"). A mispronunciation
that is itself the joke on air is an alias. `graph_entities` lists a name that tags a large share
of topics and events as `broadNames`. Change aliases alone with `wiki_patch {pageId, aliases}`.

## Audience comments

The rules for using a session's YouTube comments (`find-moments`, `knowledge-graph` and its agent
point here). Sessions imported from YouTube can have them
(`media_importComments`); `comments_list` returns `[]` / no hotspots when they don't — then skip
this. Tool details (filters, how hotspots are scored) are in the `comments_list` description.

- **Comments are leads, not sources.** `comments_list {sessionId, groupBy: "hotspot"}` ranks the
  moments viewers' timestamps point at; `{sessionId, replies: false, limit: 40}` gives the top
  comments. Check each hotspot in the transcript (`startSec - 30` to `endSec + 90`; no extra call
  when you already read the whole transcript) and write only what the transcript says — a
  comment's timestamp can be off by a minute, its paraphrase wrong, or its claim untrue. A
  comment that describes several things counts only for what is said at its timestamp.
- **Merge** hotspots a few seconds or minutes apart that point at the same moment into one.
- **Flag the strongest few**, not every hotspot: about the top five by score that the transcript
  confirms (fewer when scores are low). Lower ones can be covered like any other moment, without
  the viewer mention.
- **Cite the transcript range**, never a comment. Say in the sentence that viewers singled the
  moment out, in varied words ("— the moment viewers flagged most in the comments", "which
  viewers pointed to", "a favourite in the comments"), so it stays findable as an audience
  favourite.
- **Attention is not praise.** Keep the viewer mention off — but not the moment: judge it on the
  transcript alone, and keep it in the recap (and log its event) if it matters without the
  comments. Events follow the same rule: no "viewers flagged" in their message. This applies when
  the comments are:
  - complaints ("tapped out at 16:57") or skip markers ("skip to 15:24", "starts at 3:20");
  - corrections or doubts about what someone said ("that was John Walsh, not Chris Hansen") —
    never state the correction as fact unless the transcript settles it;
  - a short list of a few timestamps with labels ("6:20 - rant… 11:38 - ad"): a chapter list,
    not a vote (the server only leaves out lists with more than 3 timestamps);
  - about something only visible (a face, a cat on camera): the transcript can't confirm it, so
    pages leave it out; `find-moments` may list it as "visual — not in the transcript".
- **Running bits:** names and phrases viewers use for a recurring bit ("the Mountain Dew ads")
  are evidence that it recurs and candidate aliases when specific; they never replace the show's
  own name for it. Search every spelling (the transcript's, which may be misheard, the show's,
  joined and split forms: "FedSmoker" / "fed smoker"); when viewers spell a name differently
  from the transcript ("Ciccio Bomba" vs "Chicha Bumba"), flag it for `transcript-cleanup`.
- Commenters are not named (only the uploader's own comments carry a name). Don't quote comments
  as facts about people.

## Formatting and links

- Tables render (GFM). Inside a table cell, escape the pipe of an aliased link: `[[Title\|label]]`.
- A `[[link]]` resolves against a page title or alias in the same show, then in the team wiki (on
  a team page: the team wiki, then a show page whose name only one show of the team uses); anything
  else renders dim as "No page named …". Before linking, `wiki_list` and reuse the exact titles.
- For a series of sessions, decide the recap titles up front (e.g. "Chapter 3: <video title>") so
  recaps can link previous/next and the hub can list them all — or use `knowledge-graph`, which
  plans the shared pages after many recaps.

## Report back

The pages you created and the pages you changed, one line each.

If an AutoLogger tool was missing, failed, or cost far too many calls or tokens along the way — or
something was left for later — file it with the `report-issue` skill when the task is done and
list the issue links in your report.
