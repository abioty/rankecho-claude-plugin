# RankEcho for Claude

![RankEcho](.claude-plugin/icon.png)

RankEcho connects Claude to the search data RankEcho already keeps for your websites. Ask in plain language and get answers from your own numbers, in Claude chat, Cowork and Claude Code.

## What you can ask about

- Google Search Console performance synced by RankEcho: clicks, impressions, CTR and average position for any range up to 16 months, by page or by query, with period comparisons and winners and losers.
- Searches where a page ranks just off page one, pages competing for the same query, pages and queries losing traffic, new and lost rankings, and CTR compared with a benchmark for the position.
- Bing clicks and impressions, and Copilot citations, for sites that connect Bing Webmaster Tools or upload its export.
- RankEcho's ranked Opportunities across Google, AI answers and answer boxes, and the measured before-and-after results of changes you marked done.
- The latest site crawl's technical issues with their pages, Core Web Vitals, which pages stay indexed, and a 12-month traffic forecast.

## From finding to fixed

1. Ask what to fix first.
2. Ask Claude to write the fix. RankEcho gives it the page as it is now, the searches behind it and your confirmed facts.
3. Publish the change the way you normally do.
4. Tell Claude it is live. RankEcho marks the Opportunity shipped, checks the page and measures the result.

The plugin adds 15 skills for these jobs, among them `fix-and-ship`, `quick-wins`, `traffic-drop`, `ai-search-visibility`, `seo-report` and the weekly `search-review`.

## Setup

1. You need a RankEcho account with at least one site and, for search numbers, Google Search Console connected in RankEcho.
2. Install the plugin from the Claude directory, or in Claude Code run:

   ```
   /plugin install rankecho --marketplace abioty/rankecho-claude-plugin
   ```

3. The first time Claude uses RankEcho, a browser window opens on rankecho.io.
4. Sign in, tick the sites Claude may read, choose whether Claude may mark Opportunities shipped, and allow access.

Connected before version 1.1.0? Your connection still only reads. Disconnect and connect again to let Claude mark work shipped.

You can remove the connection at any time from RankEcho under Search, Connections.

## What this plugin runs and sends

The plugin contains no code. It adds one remote MCP server, `https://rankecho.io/mcp`, that Claude reaches over HTTPS after you sign in with OAuth. Claude sends that server the questions it needs answered, such as a site, a date range or a page URL. The server returns only data for the sites you ticked.

Every tool only reads except one: `mark_shipped`, which records in RankEcho that a change is live and reads that page to check it. It works only if you allowed it when you connected. The connection cannot change your website, Search Console, settings, billing or account, and it never starts a sync or crawl.

## Example prompts

- How did my site do in Google over the last 28 days?
- Which searches is my site close to page one for?
- What should I fix first on my site?
- Write the fix for my top Opportunity.
- I published it, mark it shipped.

## Privacy and support

- Privacy policy: https://rankecho.io/privacy (see "Optional ChatGPT or Claude connection")
- Terms: https://rankecho.io/terms
- Documentation: https://rankecho.io/connect
- Support: https://rankecho.io/contact
