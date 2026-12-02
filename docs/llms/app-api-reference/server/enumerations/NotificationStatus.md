---
path: app-api-reference/server/enumerations/NotificationStatus.md
audience: app
category: reference
summary: Enum for a notification level. Used by the community notification default on `Community`, `CommunityDetails` and `CommunityEditedEvent`, and by...
---

Enum for a notification level. Used by the community notification default on `Community`, `CommunityDetails` and `CommunityEditedEvent`, and by `CommunityClient.setNotificationDefault()`.

## Enumeration Members

### All

> **All**: `2`

Notify for every message.

### Mention

> **Mention**: `3`

Notify only for mentions.

### None

> **None**: `1`

No notifications.

### Unspecified

> **Unspecified**: `0`

No level chosen. As a community default, Root treats it as `Mention`.