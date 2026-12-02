---
path: app-api-reference/server/type-aliases/CommunityClient.md
audience: app
category: reference
summary: Service client for managing community settings and properties.
---

> **Worked sample**: `api-samples/server-community/` — Community

> **CommunityClient** = [`TypedEventEmitter`](TypedEventEmitter.md)<[`CommunityEvents`](CommunityEvents.md)> & `object`

Service client for managing community settings and properties. A community is the top-level container that holds all channels, channel groups, members, and roles.

The client provides methods for retrieving and editing community properties such as name, picture, and membership settings. It also emits events when the community is modified or when members join or leave.

Access this client via `rootServer.community.communities`.

## Type Declaration

### edit()

> **edit**(`request`: [`CommunityEditRequest`](CommunityEditRequest.md)): `Promise`<[`CommunityEditResponse`](CommunityEditResponse.md)>

Edits the current community's properties. This can include changing the name, picture, default channel, email verification requirements, and join throttling settings. The edit method uses full-replace semantics, not patch semantics. Every call replaces the entire community object. Optional fields (`defaultChannelId`, `joinThrottle`) that are omitted from the request will be cleared to null, not preserved at their current values. To avoid accidentally clearing fields you didn't intend to change, always read the current community with `get` first and include the existing values in your edit request.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`CommunityEditRequest`](CommunityEditRequest.md) | The community updates to apply. |

#### Returns

`Promise`<[`CommunityEditResponse`](CommunityEditResponse.md)>

A promise that resolves to a `CommunityEditResponse` with the updated properties. It does not include the notification properties; call `get` to read them.

#### Throws

`RootApiException` with `errorCode` set to `NoPermissionToEdit` if missing required permissions, or `RequestValidationFailed` if the request is invalid.

#### Authorization

Declare the following permissions in your manifest:

```json
"permissions": {
  "community": {
    "manageCommunity": true
  }
}
```

### get()

> **get**(): `Promise`<[`CommunityDetails`](CommunityDetails.md)>

Retrieves the current community's properties.

#### Returns

`Promise`<[`CommunityDetails`](CommunityDetails.md)>

A promise that resolves to a `CommunityDetails` object: the `Community` properties plus discoverability, your code's community permissions and counts such as `memberCount` and `coreCount`.

### setNotificationDefault()

> **setNotificationDefault**(`request`: [`CommunitySetNotificationDefaultRequest`](CommunitySetNotificationDefaultRequest.md)): `Promise`<`void`>

Sets the community's default notification level for members, `All` or `Mention`. The value is saved at any community size, but `All` applies only while the community has 250 members or fewer. Read `effectiveDefaultNotificationStatus` from `get` to see the level that applies. When the value changes, Root sends a `community.edited` event.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`CommunitySetNotificationDefaultRequest`](CommunitySetNotificationDefaultRequest.md) | The new default notification level. |

#### Returns

`Promise`<`void`>

A promise that resolves when the default is saved.

#### Throws

`RootApiException` with `errorCode` set to `NoPermissionToEdit` if missing required permissions. Also throws `RootApiException` if `notificationStatus` is not `All` or `Mention`.@authorization

Declare the following permissions in your manifest:

```json
"permissions": {
  "community": {
    "manageCommunity": true
  }
}
```