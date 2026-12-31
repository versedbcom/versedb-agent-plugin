---
name: creator-spotlight
description: Maps a comic creator's body of work using VerseDB, including their series and issues by role (writer, artist, etc.), signature runs, collaborators, and what to read first. Use when the user asks "what has X written", "X's best work", "bibliography for X", "everything by X", or "where do I start with X as a creator".
---

# Creator spotlight

Take a creator's name and lay out their work by role, then say which run to read first.

The VerseDB MCP is Pro-only, every tool including search. If a call returns an auth/subscription error (`pro_required` / HTTP 402), tell the user it needs Pro and stop.

## Resolve the creator

`search-tool` (`type: creator`), then `get-tool` (`type: creator`). Name clashes are rare, but shared and legacy credits exist, so confirm you have the right person when matches are ambiguous.

## Assemble the body of work

A creator's contribution is **role-scoped**: the same person may write one book and draw another. Group credits by role.

1. Start with `get-creator-credits-tool` (`by: series`). It lists every series they're credited on, with how many issues, the first and last dates, and their roles there. Walk every page (25 by default; set `per_page` as high as 100). `sort: oldest` reads as a career from the start.
2. Separate by role (writer vs. penciller/inker/colorist/letterer/cover/editor). The `versedb://creator-roles` resource has the labels and IDs; pass one as `role_id` to get only that role's work. The `roles` on each row still list everything they did there.
3. Identify **runs**, not scattered single credits. Pass `series_id` to list the exact issues on one series, so you can say "#1–50 of Daredevil" and mean it. Check the numbers before calling a run unbroken.
4. Note recurring **collaborators**, like the artist a writer keeps pairing with (`get-tool` (`type: issue`) on a few issues of each run shows the full credits), and the **publishers** they work with. Publishers attach to the series, so read them off `get-tool` (`type: series`).

Credits on variant covers alone aren't in the list. Say so for someone known mostly for variants.

## Present it

1. **Who:** one line on primary role(s), era, signature genres and publishers.
2. **Signature runs:** the defining works, each as `Series (years) #range, role, one-line why`. Lead with the canonical starting point.
3. **Full credits by role:** grouped (As writer / As artist / Covers / Editor), runs collapsed into ranges, scannable.
4. **If you liked X, read Y.** Adjacent picks within their catalog.

End by offering to build a reading list of a chosen run (`create-list-tool`, then `add-list-item-tool`; public unless `is_private: true`, so say so), pull the run into the collection, follow the creator (`follow-tool`, `type: creator`), or hand off to `reading-order` for a deep run.
