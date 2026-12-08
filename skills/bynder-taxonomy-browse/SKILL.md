---
name: bynder-taxonomy-browse
description: Use when the user asks which tags, metaproperties or metaproperty options exist in Bynder, or when a search needs the exact tag or option name before filtering.
---

# Browse Bynder tags and metaproperties

1. List metaproperties to find the one that matches the user's category (for example "Campaign", "Region",
   "Product line"). Match on the label, not the internal name.
2. List that metaproperty's options and pick the closest match to the user's words. If several options match,
   show them and ask which one to use.
3. For tags, search the tag list with the user's term and show the most-used matches first.
4. Return the exact option or tag name, and reuse it for the next asset search instead of free text.
5. Never create, rename or delete tags or metaproperty options; this connector is for reading and finding assets.