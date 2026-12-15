# RankEcho for Claude

![RankEcho](.claude-plugin/icon.png)

RankEcho connects Claude to the search data RankEcho already keeps for your websites. Ask in plain language and get answers from your own numbers, in Claude chat, Cowork and Claude Code.

## What you can ask about

- Google Search Console performance synced by RankEcho: clicks, impressions, CTR and average position for any range up to 16 months, by page or by query, with period comparisons and winners and losers.
- Searches where a page ranks just off page one, pages competing for the same query, pages and queries losing traffic, new and lost rankings, and CTR compared with a benchmark for the position.
- RankEcho's ranked Opportunities across Google, AI answers and answer boxes, and the measured before-and-after results of changes you marked done.
- The latest site crawl's technical issues with their pages, Core Web Vitals, which pages stay indexed, and a 12-month traffic forecast.

The plugin also adds a `search-review` skill that walks Claude through a short weekly review of one site.

## Setup

1. You need a RankEcho account with at least one site and, for search numbers, Google Search Console connected in RankEcho.
2. Install the plugin from the Claude directory, or in Claude Code run:

   ```
   /plugin install rankecho --marketplace abioty/rankecho-claude-plugin
   ```

3. The first time Claude uses RankEcho, a browser window opens on rankecho.io.
4. Sign in, tick the sites Claude may read, and click **Allow read-only access**.

You can remove the connection at any time from RankEcho under Search, Connections.

## What this plugin runs and sends

The plugin contains no code. It adds one remote MCP server, `https://rankecho.io/mcp`, that Claude reaches over HTTPS after you sign in with OAuth. Claude sends that server the questions it needs answered, such as a site, a date range or a page URL. The server returns only data for the sites you ticked.

Every tool is read-only. The connection cannot change your sites, Search Console, settings, billing or account, and it never starts a sync or crawl.

## Example prompts

- How did my site do in Google over the last 28 days?
- Which searches is my site close to page one for?
- What should I fix first on my site?

## Privacy and support

- Privacy policy: https://rankecho.io/privacy (see "Optional ChatGPT or Claude connection")
- Terms: https://rankecho.io/terms
- Documentation: https://rankecho.io/connect
- Support: https://rankecho.io/contact
