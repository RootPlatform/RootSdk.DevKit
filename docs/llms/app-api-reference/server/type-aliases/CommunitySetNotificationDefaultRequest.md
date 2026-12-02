---
path: app-api-reference/server/type-aliases/CommunitySetNotificationDefaultRequest.md
audience: app
category: reference
summary: Request object for setting the community's default notification level.
---

> **CommunitySetNotificationDefaultRequest** = `object`

Request object for setting the community's default notification level.

## Properties

### notificationStatus

> **notificationStatus**: [`NotificationStatus`](../enumerations/NotificationStatus.md)

The new default, as a `NotificationStatus`. Must be `All` or `Mention`. Required.