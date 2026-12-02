---
path: app-api-reference/server/type-aliases/CommunityEditResponse.md
audience: app
category: reference
summary: The community's properties after an edit. Returned by `CommunityClient.edit()`.
---

> **CommunityEditResponse** = `object`

The community's properties after an edit. Returned by `CommunityClient.edit()`.

It does not include the notification properties of `Community` (`defaultNotificationStatus`, `effectiveDefaultNotificationStatus` and `pushRestricted`). Call `CommunityClient.get()` to read them.

## Properties

### bannerAssetUri?

> `optional` **bannerAssetUri?**: `string`

Optional URI for the community's banner image.

### category

> **category**: [`CommunityCategory`](../enumerations/CommunityCategory.md)

The community's `CommunityCategory`.

### communityId

> **communityId**: [`CommunityGuid`](CommunityGuid.md)

The unique identifier for the community.

### defaultChannelId?

> `optional` **defaultChannelId?**: [`ChannelGuid`](ChannelGuid.md)

Optional channel ID for the system messages channel.

### description?

> `optional` **description?**: `string`

Optional community description.

### isAgeRestricted

> **isAgeRestricted**: `boolean`

When true, the community is age restricted.

### isDiscoverable

> **isDiscoverable**: `boolean`

When true, the community is discoverable.

### isDiscoverableStatus

> **isDiscoverableStatus**: [`CommunityDiscoverableRequirement`](../enumerations/CommunityDiscoverableRequirement.md)

The community's discovery status, as a `CommunityDiscoverableRequirement`.

### joinThrottle?

> `optional` **joinThrottle?**: [`CommunityJoinThrottle`](CommunityJoinThrottle.md)

Optional `CommunityJoinThrottle` configuration that limits how quickly new members can join.

### name

> **name**: `string`

The display name of the community.

### ownerUserId

> **ownerUserId**: [`UserGuid`](UserGuid.md)

The user ID of the community owner.

### pictureAssetUri?

> `optional` **pictureAssetUri?**: `string`

Optional URI for the community's picture asset.

### pictureHex

> **pictureHex**: `string`

The hex color code used for the community picture background.

### rejectUnverifiedEmail

> **rejectUnverifiedEmail**: `boolean`

When true, users without verified email addresses cannot join this community.