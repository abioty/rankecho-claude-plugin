---
name: search-review
description: Run a short search review of one RankEcho site with the RankEcho tools. Use when the user asks how a site is doing in search, what changed this week, or what to work on next.
---

# Search review

Work through these steps for the site the user names. If they name none, call `list_sites` and ask which one.

1. Call `get_data_status` and say which days the numbers cover. Search Console data is usually 2 to 3 days behind.
2. Call `compare_periods` for the last 28 days against the 28 days before. Report clicks, impressions, CTR and average position, and the pages that gained or lost the most.
3. Call `find_striking_distance` and list up to five searches just off page one, with their page.
4. Call `list_opportunities` and give the top five open Opportunities in RankEcho's order.
5. Call `get_site_crawl` and mention any high-severity technical issue.

End with three concrete next steps, most valuable first, and offer to write the fix for the first one with `get_fix`. Keep the evidence links the tools return. Say that differences are descriptive, not proof of cause, and that gains are estimates.
