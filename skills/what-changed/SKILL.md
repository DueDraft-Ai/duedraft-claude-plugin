---
name: what-changed
description: Tell a DueDraft user what changed since their last visit - new draft events and items now waiting on them or on others. Use when the user asks what changed, what is new, or what happened since they last looked in DueDraft.
---

# What changed since my last visit

1. Call `get_changes_since_last_visit`. It lists the draft events (`recentActivity`) and the items waiting on the user or on others (`needsAttention`) that are new since their last visit.
2. Say the period as "since your last visit on DD/MM/YYYY" using the `since` field in India time. If `sinceWas` is `default_24h`, say "in the last 24 hours"; if it is `capped_7d`, say "in the last 7 days".
3. List each line with its DueDraft link, and point out the client uploads and requests waiting for the user's review.
4. For more rows, call `get_recent_activity` and `get_needs_attention`.
5. If nothing changed, say so. If something is not available, say so plainly instead of guessing.
