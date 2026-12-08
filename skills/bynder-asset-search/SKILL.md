---
name: bynder-asset-search
description: Use when the user asks to find images, videos, documents or other brand assets in Bynder by keyword, tag, metaproperty option, asset type or orientation.
---

# Find assets in Bynder

1. Turn the request into a keyword plus filters. Map words such as "photo", "video" or "logo" to the asset type
   filter, and "portrait", "landscape" or "square" to orientation.
2. If the user names a campaign, region, product or other category, look it up first with the taxonomy tools
   (see the bynder-taxonomy-browse skill) and filter by the matching metaproperty option or tag instead of
   relying on free text.
3. Search with a small page size (10–20). If nothing matches, retry once with fewer filters and say which filter
   you removed.
4. Present results as a short list: asset name, type, dimensions or duration, and the most relevant tags or
   metaproperty values. Do not invent assets or metadata that the tools did not return.
5. Offer a download link only when the user asks for it (see the bynder-asset-download skill).