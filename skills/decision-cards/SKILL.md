---
name: decision-cards
description: Ask the person a real choice as an Adexix decision card instead of guessing, then act on their answer. Use when a choice changes their goal, cannot be undone, costs money, or has two or more reasonable options and they have not decided.
---

# Decision cards

In Adexix, agents propose and people decide. A decision card is a choice saved in the project, so the person answers once (here, in the Adexix app or on the web console) and every agent sees the same answer.

## When to raise one

Raise a card when the choice:

- changes what the person is trying to achieve,
- cannot be undone, or costs money,
- has two or more reasonable options and nothing the person said settles it.

Don't raise one for small choices you can make from what they already said. Make those, and say which you chose.

## Steps

1. Check it isn't already decided: call `decisions_list` with `words` from the question. If an answer exists, follow it.
2. Call `decision_raise` with `args.fields`:
   - `title`: the question, verb first, about twelve words.
   - `detail`: the context in two or three sentences.
   - `recommendation`: the option you recommend.
   - `explanation`: why, in one or two sentences.
   - `question`: `yes_no`, or `open` when the options are listed in `detail`.
   - `needed_now`: true only if your work is blocked until they answer.
   - `needs_tick`: true if the person should tick it once you have acted on it.
   - `source_chat`: a short name for this session, so they can find it.
3. Tell the person in one line that a card is waiting, with your recommendation.
4. Keep working on anything that doesn't depend on the answer. If you are blocked, stop and wait.
5. When they answer (read it with `decisions_list`), act on it, then record what you did with `decision_reply`, `op` `decision.act`, the decision as `target` and `args` `{version, text}`.

## Rules

- Never answer a card yourself or describe it as answered until the person has.
- One question per card. Several choices go on several cards.
- If they answer in chat instead, ask them to answer on the card too, so every agent sees the same answer. Agents never answer for them.
