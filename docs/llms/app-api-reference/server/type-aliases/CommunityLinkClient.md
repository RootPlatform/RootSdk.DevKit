---
path: app-api-reference/server/type-aliases/CommunityLinkClient.md
audience: app
category: reference
summary: Service client for creating shareable links.
---

> **CommunityLinkClient** = `object`

Service client for creating shareable links.

Access this client via `rootServer.community.communityLinks`.

## Methods

### appCreate()

> **appCreate**(`request`: [`LinkAppCreateRequest`](LinkAppCreateRequest.md)): `Promise`<[`LinkAppCreateResponse`](LinkAppCreateResponse.md)>

Creates a shareable link to an App. The App must be published, its organization verified, and it must have a released version. Needs no permission.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`LinkAppCreateRequest`](LinkAppCreateRequest.md) | Identifies the App to link to. |

#### Returns

`Promise`<[`LinkAppCreateResponse`](LinkAppCreateResponse.md)>

A promise that resolves to a `LinkAppCreateResponse` containing the link.

#### Throws

`RootApiException` with `errorCode` set to `NotFound` if the App does not exist or does not meet these conditions.

### communityAppCreate()

> **communityAppCreate**(`request`: [`CommunityLinkAppCreateRequest`](CommunityLinkAppCreateRequest.md)): `Promise`<[`CommunityLinkAppCreateResponse`](CommunityLinkAppCreateResponse.md)>

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `request` | [`CommunityLinkAppCreateRequest`](CommunityLinkAppCreateRequest.md) |

#### Returns

`Promise`<[`CommunityLinkAppCreateResponse`](CommunityLinkAppCreateResponse.md)>

### communityChannelCreate()

> **communityChannelCreate**(`request`: [`CommunityLinkChannelCreateRequest`](CommunityLinkChannelCreateRequest.md)): `Promise`<[`CommunityLinkChannelCreateResponse`](CommunityLinkChannelCreateResponse.md)>

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `request` | [`CommunityLinkChannelCreateRequest`](CommunityLinkChannelCreateRequest.md) |

#### Returns

`Promise`<[`CommunityLinkChannelCreateResponse`](CommunityLinkChannelCreateResponse.md)>

### communityInviteLinkCodeExists()

> **communityInviteLinkCodeExists**(`request`: [`CommunityInviteLinkCodeExistsRequest`](CommunityInviteLinkCodeExistsRequest.md)): `Promise`<[`CommunityInviteLinkCodeExistsResponse`](CommunityInviteLinkCodeExistsResponse.md)>

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `request` | [`CommunityInviteLinkCodeExistsRequest`](CommunityInviteLinkCodeExistsRequest.md) |

#### Returns

`Promise`<[`CommunityInviteLinkCodeExistsResponse`](CommunityInviteLinkCodeExistsResponse.md)>

### communityMessageCreate()

> **communityMessageCreate**(`request`: [`CommunityLinkMessageRequest`](CommunityLinkMessageRequest.md)): `Promise`<[`CommunityLinkMessageResponse`](CommunityLinkMessageResponse.md)>

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `request` | [`CommunityLinkMessageRequest`](CommunityLinkMessageRequest.md) |

#### Returns

`Promise`<[`CommunityLinkMessageResponse`](CommunityLinkMessageResponse.md)>