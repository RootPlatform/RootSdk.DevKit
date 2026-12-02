---
path: app-api-reference/server/type-aliases/CommunityEmojiResolveResponse.md
audience: app
category: reference
summary: The images for the emoji IDs passed to `CommunityEmojiClient.resolve()`.
---

> **CommunityEmojiResolveResponse** = `object`

The images for the emoji IDs passed to `CommunityEmojiClient.resolve()`.

## Properties

### emojis?

> `optional` **emojis?**: `object`

Optional map from emoji ID to the `AssetInformation` for that emoji's image. Keys are in the 22-character ID form. Convert an ID in the 36-character form with `RootGuidConverter.parse()` before you look it up. An ID that does not match an emoji has no entry.

#### Index Signature

[`key`: `string`]: [`AssetInformation`](AssetInformation.md)