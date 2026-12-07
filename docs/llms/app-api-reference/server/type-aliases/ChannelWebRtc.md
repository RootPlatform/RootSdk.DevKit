---
path: app-api-reference/server/type-aliases/ChannelWebRtc.md
audience: app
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

### isDrawDenied

> **isDrawDenied**: `boolean`

### isMuted

> **isMuted**: `boolean`

### isReactDenied

> **isReactDenied**: `boolean`

### isScreenPaused

> **isScreenPaused**: `boolean`

### isVideoPaused

> **isVideoPaused**: `boolean`

### roomRevision

> **roomRevision**: `bigint`

### userId

> **userId**: [`UserGuid`](UserGuid.md)