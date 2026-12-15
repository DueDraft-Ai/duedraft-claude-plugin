---
name: morning-brief
description: Give a DueDraft CA or CS firm user their morning brief - what is due today and this week, what is overdue, what is waiting for their review or on others, and what changed since their last brief. Use when the user asks for a morning brief, a daily summary, "what's on today" or "what do I need to look at" in DueDraft.
---

# Morning brief

1. Call `get_needs_attention`, `get_compliance_due` and `get_recent_activity`, then `get_upcoming_deadlines` for the next 7 days, then `get_changes_since_last_visit`.
2. Lay the answer out under these headings, in this order:
   - Due today and this week
   - Overdue
   - Waiting for my review (client uploads and requests)
   - Waiting on others
   - What changed since your last brief
3. For the last heading, say the period as "since your last brief on DD/MM/YYYY" using the `since` field in India time. If `sinceWas` is `default_24h`, say "in the last 24 hours"; if it is `capped_7d`, say "in the last 7 days".
4. Keep it short. Name the client and the filing (for example GSTR-3B, AOC-4, TDS 26Q) on every line, with the due date as DD/MM/YYYY and the DueDraft link the tool returned.
5. If a tool says something is not available, say so plainly. Never guess or invent clients, filings or dates.
