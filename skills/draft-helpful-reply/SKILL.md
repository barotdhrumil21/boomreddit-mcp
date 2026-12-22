---
name: draft-helpful-reply
description: Draft a genuine, community-friendly Reddit reply in the user's brand voice for a specific BoomReddit opportunity, and optionally update its status after user confirmation. Use when the user wants to reply to a Reddit thread found by BoomReddit.
---

To draft a helpful Reddit reply:

1. Call `get_opportunity` for the target thread so you have the full post context, subreddit norms, and user question.
2. Call `get_voice` to load the user's saved brand voice, tone guidelines, and product positioning.
3. Call `draft_reply` to generate a helpful, non-spammy reply that directly answers the poster's question first and mentions the user's product naturally only when relevant.
4. Show the full drafted reply to the user along with the thread link so they can review, edit, and copy it to Reddit themselves.
5. Ask the user if they want to mark the opportunity status (for example `replied`, `saved`, or `dismissed`) before calling `set_opportunity_status`.

BoomReddit never posts to Reddit on the user's behalf. Always present drafts for the user to review and post manually, and only change opportunity status when the user confirms.
