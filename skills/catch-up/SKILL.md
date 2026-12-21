---
name: catch-up
description: Catch the person up on their Adexix project in one answer: what changed, decisions waiting on them, work in progress and the next step. Use at the start of a session, after a break, or when they ask "where am I", "catch me up" or "what's next".
---

# Catch up on an Adexix project

Adexix keeps one record of the project that every agent reads. This skill turns it into a short answer, so the person can pick up where they left off.

## Steps

1. Call the Adexix tool `adexix_catch_up`. Leave `since` out for the last seven days, or pass the date the person names ("since Monday" becomes that date, such as `2026-12-07`). If the person has more than one project, call `projects_list` first and use the one they mean.
2. Reply in this order, in plain words and short lines:
   - **Next step:** the `next_step` title and why it is next.
   - **Waiting on you:** each decision in `decisions_waiting`, needed-now ones first. Offer to show one as a decision card (the `decision-cards` skill).
   - **In progress:** the `in_progress` items.
   - **What changed:** the `changes` count and the few that matter, grouped by record, not a raw list.
3. If `next_step` is empty, say nothing is open and ask what they want to start.

## Rules

- Read-only: catching up never changes the project.
- Don't invent progress. Report only what the tool returned; say when a part is empty.
- Keep it under about 12 lines unless the person asks for more.
