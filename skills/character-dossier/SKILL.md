---
name: character-dossier
description: Builds a profile of a comic character using VerseDB, covering first appearance and key issues, teams and affiliations, the story arcs and crossovers they anchor, and where to start reading. Use when the user asks "tell me about X", "who is X", "X's first appearance", "X's key issues", or "where do I start with X".
---

# Character dossier

Give a reader or collector a sourced profile they can use: who the character is, which issues matter, and where to start reading.

The VerseDB MCP is Pro-only, every tool including search. If a call returns an auth/subscription error (`pro_required` / HTTP 402), tell the user it needs Pro and stop.

## Resolve the character

`search-tool` (`type: character`) first. Common names collide across publishers and legacies (think of all the Robins, or the various Captain Marvels). When several strong matches come back, show them with their real names and appearance counts and let the user pick. Character results don't name a publisher or universe; take those from the character's series and story arcs. Then `get-tool` (`type: character`) for the core record.

## Build the dossier

The character record gives powers, alter ego, `teams`, and appearance counts. It doesn't list issues or story arcs, so you find the books through their series. Walk every page (25 by default; set `per_page` as high as 100) of every issue list; a character with decades of history won't fit on one page.

- **Notable runs:** `search-tool` (`type: series`) on the character's name finds the books they headline. Pick the earliest volume and the major ones by publisher + year. The results carry no publisher, so pass `publisher_id` or read it off `get-tool` (`type: series`).
- **First appearance & key issues:** go through the early issues of those series with `get-series-issues-tool`, then read `key_issue_reasons` on each with `get-tool` (`type: issue`): 1st appearance, origin, death, first cover, and so on. `get-key-issue-reasons-tool` tells you how a reason is worded ("First appearance of Punisher") but not which issue has it. Many characters debut outside their own book. If you can't confirm the debut issue in the data, say so. Don't fill it in from memory.
- **Affiliations:** the `teams` on the character record, with `get-tool` (`type: team`) for detail.
- **Defining stories:** crossovers are story arcs, so use `search-tool` (`type: story_arc`), then `get-tool` (`type: story_arc`) to check the character is in its `characters` and see which universe it names. The story arcs on each key issue (`get-tool` (`type: issue`)) lead to more. (`type: event` is conventions and store events.)
- **Creators:** the writers and artists credited most often on the issues you pulled.

## Present it

Structure it so it scans:
1. **Who:** one paragraph on alter ego and the publisher and universe their series and story arcs show.
2. **Key issues:** bulleted, each as `Series (year) #N (id)` with its significance, ordered by importance (1st appearance first). Flag which are expensive, cross-referencing `get-market-prices-tool` only if the user cares about value, and state the grade each price is for.
3. **Affiliations:** teams and universe.
4. **Defining stories:** arcs and crossovers, in suggested reading order.
5. **Where to start:** one series plus issue, or a collected edition. Hand off to the `reading-order` skill for anything complex.

End by offering to save the key issues as a want-list, add them to the user's collection, or build a reading list. New lists are public unless you pass `is_private: true`, so say which it'll be.
