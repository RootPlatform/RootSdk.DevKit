---
path: app-api-reference/server/type-aliases/ChannelWebRtcUserDeviceSetStatusEvent.md
audience: app
category: reference
summary: Event payload emitted when a user's mute or deafen state changes in a voice channel.
---

> **ChannelWebRtcUserDeviceSetStatusEvent** = `object`

Event payload emitted when a user's mute or deafen state changes in a voice channel. This event covers control state changes only; for audio/video track changes (microphone, camera, screen share), see `ChannelWebRtcUserDeviceSetTransportEvent`.

## Properties

### callId?

> `optional` **callId?**: `CallGuid`

### channelId

> **channelId**: [`ChannelGuid`](ChannelGuid.md)

The unique identifier of the voice channel.

### communityId?

> `optional` **communityId?**: [`CommunityGuid`](CommunityGuid.md)

The unique identifier of the community. Optional.

### deviceId

> **deviceId**: [`DeviceGuid`](DeviceGuid.md)

The unique identifier of the user's device.

### isAdminDeafened

> **isAdminDeafened**: `boolean`

Whether the user has been deafened by an app or moderator.

### isAdminMuted

> **isAdminMuted**: `boolean`

Whether the user has been muted by an app or moderator.

### isDeafened

> **isDeafened**: `boolean`

Whether the user is currently deafened.

### isDrawDenied

> **isDrawDenied**: `boolean`

### isMuted

> **isMuted**: `boolean`

Whether the user is currently muted.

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

The unique identifier of the user whose status changed.