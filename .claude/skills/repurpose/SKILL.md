# Social Media Automation — John Winsor & Open Assembly

This project drafts, tracks, and archives social media content for two LinkedIn
accounts: **John Winsor** (personal) and **Open Assembly** (company). It never
publishes anything. Every post is drafted here, approved by a human (Brandon or
John), and published manually or via Buffer.

## Folder structure

```
sources/     — raw inputs: article text, newsletter copy, podcast notes, links
drafts/      — posts awaiting review (one file per post)
posted/      — final versions of published posts (the archive)
pipeline.csv — the single source of truth for what's drafted / scheduled / posted
```

## The two voices (most important rule in this project)

Never blur these. Every draft file states its account at the top.

**John's account** — a person thinking out loud with peers.
- First person singular. Conversational, direct, sometimes vulnerable.
- One idea per post, 300–600 words, ends with a question, not a prescription.
- Voice details live in the `john-winsor-voice` skill — always apply it when
  drafting for John's account.

**Open Assembly's account** — a community hub pointing at good ideas and people.
- First person plural ("we") or neutral. Clear, generous, curatorial.
- Spotlights member companies, research (HBS / HBS AI Institute / Harvard D³),
  and newsletter insights. No personal anecdotes, no manufactured vulnerability.
- Plain language. Not "leverage," not "utilize," no corporate filler.
- Ends with a takeaway or an invitation ("worth reading if…", "we'd love to
  hear…"), not John's personal questions.

## Topic filter

Only draft or recommend content inside these lanes:
open talent · workforce transformation · digital transformation · AI as it
relates to the workforce · how leaders and companies can use AI to grow.
If a source falls outside these, say so instead of drafting.

## Cadence rules

- **OA account:** may be scheduled up to a week ahead (Buffer). Newsletter →
  roughly one post per article, spread across the week.
- **John's account:** never pre-scheduled. Drafts are prepared, but each one is
  reviewed (and refreshed if needed) on the day it's posted so it feels timely.
- Every major source (Forbes, Substack, podcast) gets a **secondary post** for
  John's account 3–5 days after the primary, with a different entry point.

## Pipeline tracking

Whenever a post is drafted, approved, scheduled, or posted, update
`pipeline.csv`. Columns:

```
date,source_type,source_title,source_url,account,post_type,draft_file,status,live_date,notes
```

- `source_type`: forbes | substack | podcast | newsletter | member-news | hbs | other
- `account`: john | oa
- `post_type`: primary | secondary | cross-post-x | cross-post-threads
- `status`: drafted | approved | scheduled | posted | dropped

## Archiving

When a post is marked `posted`: move its file from `drafts/` to `posted/`,
record the live date in `pipeline.csv`, and — if the Google Drive MCP server is
connected — upload a copy to the shared archive folder in Drive.

## Hard rules

1. **Never publish anything automatically.** This project produces drafts only.
2. **Never automate engagement.** No auto-liking, auto-commenting, or feed
   scraping — it violates LinkedIn's terms and risks the accounts. Claude may
   draft comment options when given a specific post, but a human posts them.
3. **Always log.** No draft exists unless it's in `pipeline.csv`.
4. **When in doubt about voice, ask** which account the content is for rather
   than guessing.
