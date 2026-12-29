---
name: decision-cards
description: >-
  For a project kept in Adexix, puts a real choice to the person as a decision card instead of guessing, then acts on their answer. Also shows a card that is already waiting. Use it when they ask to raise or see a decision in Adexix, or when work on their Adexix project meets a choice only they can make.
---

# Decision cards

In Adexix, agents propose and people decide. A decision card is a choice saved in the project, so the person answers once (in the Adexix app) and every agent sees the same answer.

## When to raise one

Raise a card when the work is on a project kept in Adexix and the choice:

- changes what the person is trying to achieve,
- cannot be undone, or costs money,
- has two or more reasonable options and nothing the person said settles it.

Don't raise one for small choices you can make from what they already said. Make those, and say which you chose.

## Raise a card

1. Check it isn't already decided: call `decisions_list` with one or two distinctive `words` from the question. If an answer exists, follow it.
2. Call `decision_raise` with:
   - `title`: the question, verb first, about twelve words.
   - `detail`: the context in two or three sentences.
   - `recommendation`: the option you recommend.
   - `explanation`: why, in one or two sentences.
   - `question`: `yes_no`, or `open` when the options are listed in `detail`.
   - `needed_now`: true only if your work is blocked until they answer.
   - `needs_tick`: true if the person should tick it once you have acted on it.
   - `source_chat`: a short name for this session, so they can find it.
3. Read `outcome` in the reply, then tell the person in one line where it stands, with your recommendation:
   - `applied`: the card is waiting for their answer.
   - `waiting`: Adexix asks them to allow your request first. The card appears once they do.
   - `queued`: saved, not applied yet. Adexix picks it up when it is open; if it is closed, the request waits up to 24 hours. Adexix may then ask them to allow it. Check it with `request_status` and the `id` you were given.
   - `refused`, or an error: no card was made. Pass on the reason and ask the question in chat.
4. Keep working on anything that doesn't depend on the answer. If you are blocked, stop and wait.
5. When they answer (read it with `decisions_list`), act on it, then record what you did with `decision_acted`: `target` (the decision's `id`), `version` (as you just read it) and `text` (a line on what you did). Read `outcome` in this reply too. `refused`, or an error, means it was not recorded: pass on the reason. If it is that the project's copy is off, the person can turn on Generated project copy in Adexix (Project settings, Repository). If they said no (`turned_down`), drop the option and don't record it as acted on; `decision_reply` can add a note.
   - Only if you have no `decision_acted` tool: use `request` with `op` `decision.act`, `target` the decision's `id`, and `args` `{version, text}`.

## Show a card that is already waiting

1. Read it with `decisions_list` and its `id`.
2. Show, in this order: the title, the detail with its options, the recommendation and why. Say if work is blocked until they answer.
3. Ask them to answer it in the Adexix app. Don't raise a second card for the same question.

## Rules

- Never answer a card yourself or describe it as answered until the person has.
- One question per card. Several choices go on several cards.
- If they answer in chat instead, ask them to answer on the card too, so every agent sees the same answer. Agents never answer for them.
