This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **notion-mcp**: The Notion MCP server. The agent uses it to read watched spec pages and their block trees, look up the `last_edited_by` user, and (when explicitly asked in Slack) edit pages or post comments. Add it from the catalog at the org level so other Notion-powered agents can share it.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. Listens for @mentions and replies in-thread, and posts diff alerts to whichever channels the bot has been invited to. Slack writes use the auto-injected outbound Slack connector.
- **heartbeat** (heartbeat): Fires once a day (`every: 24h`) to poll the watched spec pages for changes. Declared inline in `valet.yaml`, so it's created automatically by the dashboard setup flow. There is no Notion catalog webhook, so polling is how change detection works.

### Secrets

- **NOTION_TOKEN**: Internal integration token for your Notion workspace. The `notion-mcp` connector needs this to read the watched pages and write back when a Slack user explicitly asks. Set it once at the org level so any Notion-powered agent can share it.

### External Setup

1. Create an internal integration in Notion (Settings → Connections → Develop your own integrations) and copy its token into `NOTION_TOKEN` on the connector.
2. Share the spec pages — or the database that lists them — with that integration from inside Notion (top-right `…` → `Add connections`). The integration only sees what you share with it.
3. Set one of the env vars on the agent so it knows what to watch:
   - `WATCHED_PAGE_IDS` — comma-separated Notion page ids (use this for an explicit list).
   - `SPECS_DATABASE_ID` — a Notion database id whose entries are the watched specs (use this when the set of specs changes over time).
4. After deploy, install the Slack bot and invite it to whichever channel(s) you want the diff alerts in. The agent posts to every channel it's a member of — invite it to one focused channel, or several. If the bot has not been invited anywhere, the alert is sent as a DM to the workspace install user with a one-line nudge to invite it somewhere.
5. The first heartbeat fires within 5 minutes of deploy. The very first observation per page is recorded as the baseline snapshot — no post. The second observation is the first one that can produce a diff. To smoke-test sooner, @mention the bot in Slack with a question like *"who edited the auth flow page last?"* — that exercises the Slack + Notion path without waiting for the heartbeat.

## Customizing

- **Change the heartbeat interval**: edit the `every` value on the `heartbeat` channel in `valet.yaml` (e.g. `every: 1h` for tighter detection, `every: 7d` for weekly digests), then redeploy. The default `every: 24h` runs once a day.
- **Change the real-change threshold**: SOUL.md's heartbeat workflow uses "> 20 chars added/removed" to decide whether a change is worth posting. Edit that number in SOUL.md if your specs are noisier or quieter than that default.
- **Switch from list to database (or vice versa)**: set `WATCHED_PAGE_IDS` for an explicit list of pages, or `SPECS_DATABASE_ID` for a live-updating set. `WATCHED_PAGE_IDS` wins when both are set.
