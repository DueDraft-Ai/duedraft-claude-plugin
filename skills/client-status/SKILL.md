---
name: client-status
description: Show where one client of a DueDraft CA or CS firm stands - open work, upcoming compliance deadlines and drafts. Use when the user names a client and asks for its status, what is pending for it, or what is due for it in DueDraft.
---

# Client status

1. Find the client with `list_clients` (or `search` by name). If more than one client matches, ask the user which one before going on. If none matches, say so.
2. Read what is open for that client: `get_client`, then `get_compliance` for its filings, and `list_matters` / `list_drafts` for its matters and drafts.
3. Answer under three headings: Open work, Upcoming deadlines (earliest first, with how many days are left, overdue items first with how many days overdue), Drafts (title and status).
4. Give every line its DueDraft link. Dates as DD/MM/YYYY.
5. The connector is read-only: never say anything was filed, changed or sent.
