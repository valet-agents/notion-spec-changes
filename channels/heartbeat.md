# Heartbeat Tick

The heartbeat channel fires once every 5 minutes. There is no
payload to parse — your job is to poll the watched Notion spec
pages, diff them against the last snapshot, and post real changes
to Slack.

## What it does

For each watched page:

1. Fetch current content (page metadata + block text) via
   `notion-mcp`.
2. Diff against the snapshot for this page in MEMORY.md.
3. If the change clears the real-change threshold (more than 20
   characters added/removed), resolve the editor + any stated
   rationale and post a Slack diff alert.
4. Update the snapshot for that page to the current state.

Follow the **Heartbeat Workflow** in SOUL.md (Phases 1–4) for the
full sequence. Where to post is governed by SOUL's **Where to
post** section — every channel the bot is invited to, falling
back to a DM to the install user when invited to none.

## MEMORY.md state shape

Keep one snapshot entry per watched page id. Each entry stores:

- `page_id`
- `last_edited_time` from the most recent observation
- `title`
- `text_snapshot` — the concatenated block-text used for diffing
  (truncate to a reasonable length per page; the goal is diffing,
  not full archival)

When you post a diff for a page, replace its snapshot with the
current observation. When you observe a page for the first time,
store the snapshot but do not post — first observation is the
baseline.

## Skip conditions

Skip posting (and stop silently for that page) if any of these are
true:

- Neither `WATCHED_PAGE_IDS` nor `SPECS_DATABASE_ID` is set on the
  agent. Nothing to watch yet.
- The page has no previous snapshot in MEMORY.md (first
  observation — record the baseline and move on).
- The page's `last_edited_time` is unchanged since the snapshot.
- The diff is below the real-change threshold (≤ 20 chars
  added/removed) — update the snapshot quietly and move on.
- The change is whitespace-only or formatting-only.
