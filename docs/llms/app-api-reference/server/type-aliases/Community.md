---
path: app-api-reference/server/type-aliases/Community.md
audience: app
category: reference
summary: Represents a Root community and its properties.
---

> **Community** = `object`

Represents a Root community and its properties.

## Properties

### bannerAssetUri?

> `optional` **bannerAssetUri?**: `string`

### category

> **category**: [`CommunityCategory`](../enumerations/CommunityCategory.md)

### communityId

> **communityId**: [`CommunityGuid`](CommunityGuid.md)

The unique identifier for the community.

### defaultChannelId?

> `optional` **defaultChannelId?**: [`ChannelGuid`](ChannelGuid.md)

Optional channel ID for the system messages channel. When set, system messages (such as member join notifications) are posted to this channel.

### defaultNotificationStatus

> **defaultNotificationStatus**: [`NotificationStatus`](../enumerations/NotificationStatus.md)

The notification level a leader chose as the community default for members, as a `NotificationStatus`. `Unspecified` means no choice was saved, which Root treats as `Mention`. Set it with `CommunityClient.setNotificationDefault()`.

### description?

> `optional` **description?**: `string`

### effectiveDefaultNotificationStatus

> **effectiveDefaultNotificationStatus**: [`NotificationStatus`](../enumerations/NotificationStatus.md)

The default notification level that applies to members who have not chosen their own. It is `All` only when `defaultNotificationStatus` is `All` and the community has 250 members or fewer. Otherwise it is `Mention`.

### isAgeRestricted

> **isAgeRestricted**: `boolean`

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

### pushRestricted

> **pushRestricted**: `boolean`

When true, only mentions send push notifications in this community. Root sets it when the community has more than 2,500 members.

### rejectUnverifiedEmail

> **rejectUnverifiedEmail**: `boolean`

When true, users without verified email addresses cannot join this community.