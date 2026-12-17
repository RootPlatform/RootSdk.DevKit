---
path: support/sdk-release-notes.md
audience: both
category: guide
summary: Changes in each release of the Root SDK packages: `@rootsdk/server-app`, `@rootsdk/server-bot`, `@rootsdk/client-app`, `@rootsdk/client-app-ui` and...
---

# SDK release notes

Changes in each release of the Root SDK packages: `@rootsdk/server-app`, `@rootsdk/server-bot`, `@rootsdk/client-app`, `@rootsdk/client-app-ui` and `@rootsdk/dev-tools`.

## 1.0.2

Released 2026-12-17.

`@rootsdk/dev-tools` is now 1.0.2. The other packages stay at 1.0.1 (`@rootsdk/server-app`, `@rootsdk/server-bot`) and 1.0.0 (`@rootsdk/client-app`, `@rootsdk/client-app-ui`). This release changes only the `rootsdk` command line tool; nothing in your code needs to change.

**Changed:** `rootsdk upload package` checks the token and the package before it connects, and its errors now say what to do and link to [Upload your code](../app-docs/publish/upload.md):

- If you pass your `DEV_TOKEN` (or a whole `DEV_TOKEN=` line) instead of your upload token, the upload stops and tells you where to generate an upload token. Before, it failed with only "Authentication failed".
- If the token doesn't look like an upload token, which starts with `auth_`, it shows a warning and tries anyway.
- A package over 100 MiB stops the upload with exit code 8, before anything is sent. Before, the upload ran and then failed with "Bad gRPC response. HTTP status code: 413". `rootsdk build package` also warns when the package it builds is over 100 MiB.
- A rejected token, a version that isn't higher than the last one you uploaded, and a package the server refuses as too large each get a message that says what to fix.

A range such as `^1.0.0` already includes 1.0.2, so `npm update` picks it up.

## 1.0.1

Released 2026-12-15.

`@rootsdk/server-app` and `@rootsdk/server-bot` are now 1.0.1. The other packages stay at 1.0.0.

**Changed:** at startup, the server now logs a short summary of its database settings: the database type and `host:port/name` (or the SQLite file). It used to log the full `DATABASE_CONFIG`, including any password in it. If `DATABASE_CONFIG` can't be parsed, the log now names the kind of error instead of repeating the value. Apps and Bots hosted by Root pass the password separately, so their logs were not affected. If you run your own server with a password in `DATABASE_CONFIG`, we recommend updating.

A range such as `^1.0.0` already includes 1.0.1, so `npm update` picks it up.

## 1.0.0

Released 2026-12-15.

The first stable release of the Root SDK, for the launch of Root 1.0. All five packages are now 1.0.0: `@rootsdk/server-app`, `@rootsdk/server-bot`, `@rootsdk/client-app`, `@rootsdk/client-app-ui` and `@rootsdk/dev-tools`.

There are no API changes since 0.25.0 (0.23.1 for `@rootsdk/client-app-ui`), so nothing in your code needs to change.

**Fixed:** in `@rootsdk/server-app` and `@rootsdk/server-bot`, role membership is now cached per community. Before, an App or Bot installed in more than one community could share one community's role members (for example, Everyone) with another.

Update your `package.json` to `^1.0.0`. A version range such as `^0.25.0` does not include 1.0.0, so your App or Bot stays on 0.25.0 until you change it.

From 1.0.0, the SDK follows semantic versioning: a release that could break existing code gets a new major version, and minor and patch releases keep your code working.

## 0.25.0

Released 2026-12-08.

Update `@rootsdk/server-app`, `@rootsdk/server-bot`, `@rootsdk/client-app` and `@rootsdk/dev-tools` to 0.25.0. `@rootsdk/client-app-ui` has no changes and stays at 0.23.1.

### Changes to local development

- **The dev host only accepts requests from your App's own address.** Before, any website open in your browser while the dev host ran could call it with your `DEV_TOKEN`: list members, add or remove roles, upload assets, and send App requests as any member. Now a page that calls the dev host must be opened on `localhost` or an IP address, the same one the dev host is reached on. If you open your App through a host name such as `mycomputer.local` or a tunnel URL, the dev host refuses it with a 403. Use the IP address instead. See [Test your App](../app-docs/get-started/test-your-app.md#test-from-another-device-or-a-container).
- **Your App's page can no longer reach other sites during local development.** On Root, an App's page can only reach Root's own servers, so an external `fetch`, image, font or script already fails once the App is published. The dev host now applies the same rule locally, and logs a `[Root dev] Blocked` message in the browser console for each blocked request. Make those requests from your App's server. See [Requests to other sites](../app-docs/get-started/test-your-app.md#requests-to-other-sites).
- The dev host serves your App's images itself instead of redirecting the browser to Root's asset servers.

### New

- `CommunityMemberAttachEvent` has `statusVersion`, a `bigint` that orders changes to the member's online status: a larger value is a later change. Compare it only between values for the same member. Code that builds a `CommunityMemberAttachEvent` itself, for example a test mock, needs the new field.

## 0.24.0

Released 2026-12-07.

Update `@rootsdk/server-app`, `@rootsdk/server-bot`, `@rootsdk/client-app` and `@rootsdk/dev-tools` to 0.24.0. `@rootsdk/client-app-ui` has no changes and stays at 0.23.1.

No changes in this release affect existing code.

### New

- **`embedLinks` channel permission.** Root shows a link preview for a web link in a message only when the sender has `embedLinks`. Without it, the link still posts but has no preview. If your code posts or edits messages that contain web links, add `"embedLinks": true` to the `channel` permissions in `root-manifest.json`. See [Manifest permissions](../app-docs/configure/manifest-permissions.md).
- `ChannelPermission` has `channelEmbedLinks`, `channelScreenShareDraw` and `channelScreenShareReact`. They are optional, so code that builds a `ChannelPermission` for `communityRoles.create()` or `communityRoles.edit()` keeps compiling. One you leave out is sent as `false`. `ChannelOverlayPermission` has the same three for access rules.
- `WebRtcUserInfoResponse` and `ChannelWebRtc` have `isDrawDenied` and `isReactDenied`: whether the member may draw on or react to a shared screen in that channel.

### Packaging CLI

- The CLI warns about manifest keys it does not recognize, such as a misspelled permission name. Root ignores those keys, so check for a typo. Packaging still succeeds. `npx rootsdk build package` prints the warnings.
- The CLI lists how many files it packages from each folder.

## 0.23.1

Released 2026-12-02.

Only `@rootsdk/client-app-ui` is published at 0.23.1. The other packages stay at 0.23.0.

### Fixes

**`@rootsdk/client-app-ui`**

- The package no longer contains its own copy of `@rootsdk/client-app`. In 0.23.0 it did, so an App that installs both packages loaded `@rootsdk/client-app` twice, and under the dev host it failed to start because the dev bar element was defined twice. If you use `@rootsdk/client-app-ui` 0.23.0, update it to 0.23.1.

## 0.23.0

Released 2026-12-02.

Update every `@rootsdk` package in your project to 0.23.0. All five packages are published together at the same version, including `@rootsdk/client-app`, which has no changes of its own.

### Changes that can affect your code

- **`communities.edit()` returns `CommunityEditResponse` instead of `Community`.** It has the 0.22.0 `Community` fields plus `isDiscoverable` and `isDiscoverableStatus`. If you store the result in a variable typed `Community`, change the type to `CommunityEditResponse`.
- **Some types have new required fields.** This affects code that builds these objects itself, for example test mocks. Add the new fields:
  - `Community` and `CommunityEditedEvent`: `defaultNotificationStatus`, `effectiveDefaultNotificationStatus` and `pushRestricted`
  - `ChannelWebRtc`, `ChannelWebRtcListResponse`, `WebRtcUserDeviceEvent` and the `ChannelWebRtcUser*` events: `roomRevision`
  - `AssetPreviewImage`: `contentType` and `animated`

### Deprecated

- **`CommunityMember.nickname` is deprecated. Use `username`.** It holds the same value, the member's username. `nickname` keeps working and will be removed in a future release.
- **`CommunityMemberAttachEvent.bannerAssetUri` and `description` are deprecated.** Root no longer sends them, so they are always `undefined`. Remove code that reads them from the `communityMember.attach` event. They will be removed in a future release.

### New

- `communityEmojis.resolve()` returns the images for a list of emoji IDs, including emojis from other communities. Use it to read the image of a custom emoji in a reaction or message from another community. See [Community emojis](../app-docs/develop/server/community-api/community-emojis.md#resolve-emoji-images).
- `communities.get()` returns `CommunityDetails`: every `Community` field plus `isDiscoverable`, `isDiscoverableStatus`, `communityPermission`, `communityDeveloperType`, `memberCount`, `roleCount`, `attachedMemberCount`, `appCount` and `coreCount`. Code that types the result as `Community` keeps compiling.
- `Community` has `defaultNotificationStatus`, `effectiveDefaultNotificationStatus` and `pushRestricted`. The `community.edited` event carries them too.
- `communities.setNotificationDefault()` sets the community's default notification level for members to `All` or `Mention`. It needs the `manageCommunity` permission.
- `communityLinks.appCreate()` returns a shareable link to a published App.
- `NotificationStatus`, `CommunityDiscoverableRequirement` and `CommunityDeveloperType` are exported.
- `ContentFlagReason` has `Malware`, `Scam` and `Privacy`.
- WebRTC types and events have an optional `callId` and a `roomRevision`. `AssetPreviewImage` has `contentType` and `animated`.
- The dev host forwards `setNotificationDefault()` and `appCreate()` to Root.

### Fixes

**App servers**

- A request handler that is not `async` and throws, or returns a plain value instead of a promise, no longer stops your server. Only that request fails, and the client receives an error reply. Before, the server process exited with code 1.

**Packaging CLI**

- The CLI runs on Linux when the home folder does not exist, as in some containers and CI jobs. Before, it failed at start with "Basepath argument is not fully qualified".

**`@rootsdk/client-app-ui`**

- The member picker shows the default Root profile picture for members who have none. Before, it showed a broken image.

## 0.22.0

Released 2026-11-23.

Update every `@rootsdk` package in your project to 0.22.0. `@rootsdk/client-app-ui` has no changes and stays at 0.21.3.

### Changes that can affect your code

- **The dev host listens on `127.0.0.1` only.** Before, it listened on every network interface. To open your App from a phone or another computer during development, set `ROOT_DEV_BIND_IP=0.0.0.0` before you start the dev host.
- **A server that loses its connection to Root exits.** Before, an App or Bot server kept running without receiving events when its connection to Root ended. It now logs which connection it lost and exits with code 1, so Root restarts it. Under the dev host, your server also exits when the dev host stops.
- **`KeyValueStore` key patterns treat a backslash as an escape character.** `deleteLike`, `select` and `selectValue` now match `_` as a literal `_` and `\%` as a literal `%`, as the API reference describes. Before, the backslash was matched as a character.
- **`KeyValueStore` rejects `undefined` values.** `set()`, and an `update()` callback that returns `undefined`, throw an error that names the key. Before, they failed with `SQLITE_CONSTRAINT: NOT NULL constraint failed`. Use `delete()` to remove a key. `null`, `0` and `""` are stored as before.
- **Malformed UUIDs are rejected.** A 36-character ID must match the `8-4-4-4-12` hexadecimal format. Before, a string such as `zzzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzzzzz` was read as an ID of all zeros.
- **Three enums are no longer exported:** `BillingPaymentStatus`, `BillingSubscriptionStatus` and `BillingSubscriptionInterval`. No SDK type used them.

### New

- `Community` has `bannerAssetUri` and `category`. `CommunityEditRequest` has optional `category`, `updateBanner` and `bannerTokenUri` fields, so your code can set a community's category and banner. Existing `communities.edit()` calls work unchanged.
- `communityRoles.list()` returns `CommunityRoleListItem` objects: a `CommunityRole` with an optional `memberCount`.
- The packaging CLI (`rootsdk build package` and `rootsdk upload package`) runs on macOS, on Apple silicon and Intel Macs.

### Fixes

**App and Bot servers**

- `KeyValueStore` deletes expired keys while your server runs. Before, expired keys were deleted only at startup. Reads already left out expired keys.
- Creating a role and then adding it to a member group no longer fails with `FOREIGN KEY constraint failed`. The same error no longer happens when a member joins with, or is given, a role your server had not recorded.
- An error in a member group event handler is logged with the event name and no longer stops your server.
- A setting that names a deleted role no longer fails the whole settings update. The unknown role is skipped with a warning, and the rest of the update is saved.
- When Root stops your server, your stopping callback runs to the end before the process exits. If shutdown takes longer than 15 seconds, the process exits with code 1.
- The server connects normally during the hour that repeats when clocks go back for daylight saving time. Before, it failed with "Failed to connect before the deadline".
- The published packages declare every package they load (`@grpc/grpc-js` for the server packages, `protobufjs` and `long` for `dev-tools`). Before, they could fail to load with pnpm or `npm install --legacy-peer-deps`.

**Code generation**

- `rootsdk-protoc` compiles with its own TypeScript version. Before, it used your project's TypeScript, and TypeScript 6 or 7 made code generation fail.

**Dev host**

- Images load through `rootClient.assets.toImageUrl` and `toUrl`. Before, every image request returned 404.
- Permissions in your manifest are applied in your test community. Before, they were dropped.
- A number setting in your manifest no longer crashes the dev host.
- A manifest `id` that is not an App ID stops the dev host with an error that says so.
- The dev host reconnects when Root closes its connection. Before, it stayed running without receiving events.
- A Bot under the dev host receives events only from the community its `DEV_TOKEN` belongs to.
- User search matches the text you type. Before, characters such as `[` or `(` returned an HTTP 500 error.

**Packaging CLI**

- The CLI unpacks its binary the first time you run it if your package manager skipped install scripts (`npm --ignore-scripts`, pnpm 10 or later, Bun). Before, it failed with `CLI binary not found`.
- On a platform with no CLI binary, the error names your platform and lists the supported ones.
- The client bundle leaves out `.env` files (except examples), `.git`, `.ssh`, `.aws`, `.npmrc`, `.netrc`, private SSH keys and database files, and the CLI lists what it left out. If `package.client.deploy` is your project folder, the CLI warns that everything in it is published.
- A Bot package has no client bundle. Before, the CLI packaged the Bot's project folder as its client bundle.
- When the manifest `id` is not an App ID, the error names the file and tells you to copy the App ID from the Developer Portal.
- The CLI runs on Alpine Linux without ICU installed.