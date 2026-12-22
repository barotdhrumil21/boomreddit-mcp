---
name: find-reddit-leads
description: Find high-intent Reddit threads where potential buyers are asking for recommendations, alternatives, or solutions to problems your product solves. Use when the user asks to find Reddit leads, buyer threads, or new opportunities in BoomReddit.
---

To find high-intent Reddit leads:

1. Call `check_account_status` and `list_projects` to see which projects are configured in the user's BoomReddit account. If there are multiple projects and the user did not specify one, ask which project to inspect.
2. Call `get_project_summary` for the chosen project to understand recent scan volume, top subreddits, and opportunity counts.
3. Call `list_opportunities` filtered to the highest-intent or newest unreviewed threads.
4. Present a concise ranked table with: subreddit, thread title, buyer intent summary, why it matches, and the Reddit link.
5. Group key patterns in two or three plain sentences (for example, which subreddits or pain points are generating the strongest buying intent).
6. Offer to inspect a specific thread in detail or draft a helpful reply using the `draft-helpful-reply` skill.

Never claim BoomReddit posted or will auto-post to Reddit. BoomReddit only discovers threads and drafts replies for the user to review and post manually.
