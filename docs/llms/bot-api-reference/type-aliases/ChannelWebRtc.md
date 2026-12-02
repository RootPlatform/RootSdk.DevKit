---
path: bot-api-reference/type-aliases/ChannelWebRtc.md
audience: bot
category: reference
summary: Object type with properties: callId, channelId, communityId, deviceId, ... (Channels).
---

> **ChannelWebRtc** = `object`

## Properties

### callId?

> `optional` **callId?**: `CallGuid`

### channelId

> **channelId**: [`ChannelGuid`](ChannelGuid.md)

### communityId?

> `optional` **communityId?**: [`CommunityGuid`](CommunityGuid.md)

### deviceId

> **deviceId**: [`DeviceGuid`](DeviceGuid.md)

### isAdminDeafened

> **isAdminDeafened**: `boolean`

### isAdminMuted

> **isAdminMuted**: `boolean`

### isDeafened

> **isDeafened**: `boolean`

### isMuted

> **isMuted**: `boolean`

### isScreenPaused

> **isScreenPaused**: `boolean`

### isVideoPaused

> **isVideoPaused**: `boolean`

### roomRevision

> **roomRevision**: `bigint`

### userId

> **userId**: [`UserGuid`](UserGuid.md)