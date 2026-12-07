---
path: app-api-reference/server/type-aliases/WebRtcUserInfoResponse.md
audience: app
category: reference
summary: Information about a participant in a voice channel session.
---

> **WebRtcUserInfoResponse** = `object`

Information about a participant in a voice channel session.

## Properties

### deviceId

> **deviceId**: [`DeviceGuid`](DeviceGuid.md)

The unique identifier of the user's device connected to voice.

### isAdminDeafened

> **isAdminDeafened**: `boolean`

Whether the user has been deafened by an app or moderator. When true, the user cannot undeafen themselves.

### isAdminMuted

> **isAdminMuted**: `boolean`

Whether the user has been muted by an app or moderator. When true, the user cannot unmute themselves.

### isAudio

> **isAudio**: `boolean`

Whether the user has an active audio track (microphone enabled).

### isDeafened

> **isDeafened**: `boolean`

Whether the user has deafened themselves.

### isDrawDenied

> **isDrawDenied**: `boolean`

Whether the user is denied the `channelScreenShareDraw` permission in this channel, so they cannot draw on a shared screen.

### isMuted

> **isMuted**: `boolean`

Whether the user has muted themselves.

### isReactDenied

> **isReactDenied**: `boolean`

Whether the user is denied the `channelScreenShareReact` permission in this channel, so they cannot react to a shared screen.

### isScreen

> **isScreen**: `boolean`

Whether the user is sharing their screen.

### isVideo

> **isVideo**: `boolean`

Whether the user has their camera enabled.

### userId

> **userId**: [`UserGuid`](UserGuid.md)

The unique identifier of the user.