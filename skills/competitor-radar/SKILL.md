---
name: competitor-radar
description: Track competitor mentions, user complaints, and "looking for an alternative" threads on Reddit. Use when the user asks what Reddit says about a competitor, where users are frustrated with a rival product, or which alternatives people compare.
---

To run a competitor radar check:

1. Call `get_project` for the relevant BoomReddit project to check tracked competitors, keywords, and target subreddits.
2. Call `get_project_summary` to review overall mention volume and active subreddits.
3. Call `list_opportunities` to pull threads mentioning the named competitor or asking for alternatives.
4. Summarize the findings in three short sections:
   - **Top complaints & switching triggers**: exact frustrations users mention (pricing, reliability, missing features, support).
   - **High-intent alternative threads**: a compact table of the best threads with subreddit, title, intent, and link.
   - **Positioning takeaways**: two or three concrete ways the user's product can address the gaps raised in those threads.
5. If no threads match a competitor that is not yet tracked on the project, tell the user and ask before updating project settings.

Report only real threads returned by BoomReddit tools; never fabricate Reddit posts, quotes, or counts.
