---
name: reading-order
description: Builds a chronological reading order for a comic character, story arc, crossover, creator run, or series using the VerseDB MCP. Use when the user asks "where do I start", "what order do I read X in", "reading order for X", or wants a guided path through a run or crossover.
---

# Reading order

Give the user an ordered list of issues (or collected editions) they can read start to finish, with a one-line note on each so they know why it's there.

The VerseDB MCP is Pro-only, every tool including search. If a call returns an auth/subscription error (`pro_required` / HTTP 402), tell the user it needs Pro and stop.

## Resolve what they're asking for

For a straight start-to-finish path through a character or story arc, use the server's `reading-order-prompt` prompt. Otherwise figure out which of these entry points the request maps to, then search:

- **Story arc or crossover** → `search-tool` (`type: story_arc`) → `get-tool` (`type: story_arc`). Crossovers are stored as story arcs. The record gives the issues in order, across every series, and flags each one `is_tie_in`, `is_prologue` or `is_epilogue`. (`type: event` is conventions and store events, not crossovers.)
- **A run on a Title** ("the Snyder Batman") → `search-tool` (`type: creator`) for the creator + `search-tool` (`type: series`) for the volume, then `get-series-issues-tool` and filter to issues where that creator has the writer role (`get-tool` (`type: issue`) exposes creator roles).
- **A whole series/volume** → `search-tool` (`type: series`) → `get-series-issues-tool`, ordered by issue number.
- **A character's key moments** → the character record has no issue list, so go through their series: `search-tool` (`type: series`) on the name, `get-series-issues-tool`, then `key_issue_reasons` from `get-tool` (`type: issue`) to flag first appearances, origins and deaths. The story arcs on those issues show the big storylines they're in. If you can't confirm a moment in the data, leave it out rather than adding it from memory.

If the user names only a Title with several volumes, list the candidate volumes (publisher + year) and ask which one. Search results leave the publisher out; `get-tool` (`type: series`) has it. Don't silently pick.

## Order it

1. Pull the issue set for the resolved entity.
2. Order by in-story chronology: issue number within a volume. For arcs and crossovers, follow the `reading_order` from `get-tool` (`type: story_arc`), each entry with its `order`. Prologues go first and epilogues last. Issues marked `is_tie_in` are optional.
3. Walk every page (25 by default; set `per_page` as high as 100) so long runs aren't truncated.

## Present it

- A numbered list, each line `Series (year) #N` plus a one-line note taken from the issue's `solicitation` when it has one. The MCP carries no plot summaries, so leave the note off rather than writing one from memory. Mark key issues (1st appearance, death, origin) inline.
- List the tie-ins (`is_tie_in`) separately from the main reading order.
- If the run is long, offer the collected-edition path (which trades to buy) as an alternative to single issues.
- End by offering to save the order as a list (`create-list-tool`, then `add-list-item-tool`), add the issues to their collection, or put a series that's still running on their pull list (it takes series, not issues). New lists are public unless you pass `is_private: true`, so mention that.
