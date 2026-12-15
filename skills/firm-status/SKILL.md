---
name: firm-status
description: Answer questions about a DueDraft CA or CS firm's clients, compliance due dates, overdue filings, matters and drafts by reading the DueDraft connector. Use when the user asks what is due, what is overdue, what needs attention, what changed, or to find a client, matter or draft in DueDraft.
---

# DueDraft firm status

The DueDraft connector is read-only. It shows only what the signed-in user's role in their DueDraft firm already allows.

## Which tool to use

| The user asks | Use |
|---|---|
| What is due this week / this month | `get_upcoming_deadlines` or `get_compliance_due` |
| Which clients are overdue, what needs attention | `get_needs_attention`, then `get_compliance_due` |
| A firm overview | `get_dashboard_summary` |
| What changed since they last looked | `get_changes_since_last_visit` |
| Recent activity | `get_recent_activity` |
| One client's details or filings | `search` or `list_clients`, then `get_client` and `get_compliance` |
| Matters | `list_matters`, `get_matter` |
| Drafts | `list_drafts`, `get_draft` |
| Anything else by name | `search`, then `fetch` |

## How to answer

- Give the client name, the filing (for example GSTR-3B, AOC-4, TDS 26Q), the due date in DD/MM/YYYY and the status. For overdue items, say how many days overdue.
- Group a long list by due date or by client. Lead with overdue items.
- Include the DueDraft link a tool returns, so the user can open the item.
- If nothing matches, say so plainly. Never invent clients, filings or dates.

## What not to do

- Never say a return was filed, a task was done or a message was sent. The connector cannot file, change or send anything. If the user asks for that, explain it is read-only and point them to DueDraft.
- Never guess about another firm's data. The connector only sees the user's own firm.
- Never rank, score or compare named people (for example who is most behind or who is free). If the user asks, give totals for the firm or per client instead, with no named person.
- Do not give tax or legal advice beyond what DueDraft's data shows; suggest the user checks with the responsible partner.
