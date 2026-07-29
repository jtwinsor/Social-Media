---
name: repurpose
description: >
  Turn any piece of John Winsor / Open Assembly source content into a full set
  of social media drafts: a John-voice LinkedIn post, an Open Assembly-voice
  LinkedIn post, an X/Threads cross-post, and a secondary follow-up angle —
  then log everything to pipeline.csv. Use this skill whenever the user provides
  a Forbes article, Substack piece, podcast episode, newsletter, member company
  news, or HBS content and wants social posts from it. Trigger on "/repurpose",
  "repurpose this", "turn this into posts", "make LinkedIn posts from this",
  "draft posts for this article", a pasted article, or a URL to John's content —
  even if the user doesn't say the word "repurpose."
---

# Repurpose Skill

Takes one source in, produces a complete draft set out, and logs it. Never
publishes. Follow the voice, cadence, and logging rules in the project's
CLAUDE.md at all times.

## Step 1 — Ingest the source

Accept any of: a URL (fetch it), pasted text, a file in `sources/`, or podcast
notes/transcript. Then extract:

- The **core idea** — the one arguable claim the source makes
- The **best moment** — a story, scene, stat, or quote worth leading with
- The **framework connection**, if one fits naturally (Explorer's Compass,
  Nansen Loop, one of the nine traits, "brilliance is abundant, opportunities
  are scarce," operators vs. explorers, 75x multiplier). Don't force it.
- Check the topic filter in CLAUDE.md. If the source is outside those lanes,
  tell the user and stop.

Determine the mode:

- **Single source** (Forbes, Substack, podcast, member news, HBS piece) →
  produce the full four-output set below.
- **Newsletter** → see Newsletter mode at the bottom.

## Step 2 — Draft the outputs

### Output A: John-voice LinkedIn post (primary)

Apply the `john-winsor-voice` skill. If it isn't installed, use this compressed
spec: 300–600 words, first person, conversational — John thinking out loud with
peers. Structure: **Scene → Insight → Implication → Question.** Open with
something specific John noticed or experienced, not the abstract idea. Short
sentences that land like facts. At most one physical/outdoor reference, and only
if it earns its place. No hedging, no "leverage/utilize," no bullet-point
thinking. End with a genuine question that invites dialogue.

The post should **stand alone** — it makes its own point and mentions the
source naturally ("I wrote about this in Forbes this week — link in comments"),
rather than summarizing the article.

### Output B: Open Assembly-voice LinkedIn post

A different post, not a reworded copy of A. Voice per CLAUDE.md: "we"/neutral,
curatorial, generous. Lead with why this matters to the open talent / future of
work community, give the one insight readers should take away, credit people
and organizations by name, and close with a takeaway or invitation. 150–350
words. No personal anecdotes. It's fine for this post to point directly at the
source ("New from John in Forbes: …").

### Output C: X / Threads cross-post

One version usable on both. The sharpest single line or reframe from the
source, ≤ 260 characters (leave room for the link), no hashtag stuffing
(0–1 max). It should provoke a click or a reply, not summarize.

### Output D: Secondary post angle (John's account, 3–5 days later)

A different entry point into the same source — lead with the question, the
counterintuitive stat, a reader pushback, or the moment the primary post left
out. Draft it fully, but mark it clearly: **"Refresh before posting — review on
the day so it feels timely."** Never mark it for pre-scheduling.

## Step 3 — Save the drafts

One file per post in `drafts/`, named:

```
YYYY-MM-DD--<source-slug>--john.md
YYYY-MM-DD--<source-slug>--oa.md
YYYY-MM-DD--<source-slug>--x.md
YYYY-MM-DD--<source-slug>--john-secondary.md
```

Each file starts with a metadata block:

```
account: john | oa | x-threads
post_type: primary | secondary | cross-post
source: <title + URL>
status: drafted
character_count: <for the X post only>
```

## Step 4 — Log to pipeline.csv

Append one row per draft using the schema in CLAUDE.md, status `drafted`.
Create the file with a header row if it doesn't exist yet.

## Step 5 — Report back

Give the user a short summary: the core idea you extracted, the four files
created, and what happens next — "Review the drafts; OA post can go into the
Buffer queue once approved; John's posts get posted manually on the day."
Never claim anything was published or scheduled.

## Newsletter mode

When the source is an Open Assembly newsletter:

1. Split it into its component articles/sections.
2. For **each** article, draft one OA-voice LinkedIn post (Output B spec) —
   this becomes roughly a week of scheduled OA content.
3. Ask the user if any single article deserves a John-voice post too; only
   draft those on confirmation.
4. Name files `YYYY-MM-DD--newsletter--<article-slug>--oa.md`, log every post
   in `pipeline.csv`, and suggest a posting order across the week (strongest
   piece first, member spotlights midweek).

## Podcast mode

When the source is a podcast episode: draft the John post around one moment or
exchange from the conversation (what surprised him, what he's still chewing
on), and the OA post around the guest and the episode's value to the community
("This week on the podcast, we talked with…"). Same outputs, same logging.

## Hard rules

- Drafts only. Never post, schedule, or claim to have done either.
- Never blur the two voices — if unsure which account, ask.
- John's posts are never pre-scheduled; the secondary post always carries the
  "refresh before posting" flag.
- Every draft gets a file and a `pipeline.csv` row. No exceptions.
- Skip sources outside the CLAUDE.md topic filter and say why.
