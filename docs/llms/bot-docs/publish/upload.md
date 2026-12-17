---
path: bot-docs/publish/upload.md
audience: bot
category: guide
summary: The `rootsdk upload` command deploys your code to the Root cloud. You must provide the package file path and your upload token.
---

# Upload your code

The `rootsdk upload` command deploys your code to the Root cloud. You must provide the package file path and your upload token.

## Upload token

Generate your upload token in the [Root Developer Portal](https://dev.rootapp.com) under **Settings > Tokens**. It starts with `auth_` and belongs to your developer account. Generating a new one makes the previous one stop working.

The upload token isn't your `DEV_TOKEN`. The `DEV_TOKEN` in your `.env` file only lets the DevHost run your code in your test community. Upload doesn't accept it, and tells you if you use it by mistake.

If upload says your token was rejected, you're probably using an older token. Generate a new one and use that.

Anyone with your upload token can upload new versions as you. Keep it out of your project folder.

## Installation

Include the tool in your project by adding the following to your `package.json`:

```json
{
  "devDependencies": {
    "@rootsdk/dev-tools": "*"
  }
}
```

## Usage

```bash
npx rootsdk upload package [options]
```

## Options

| Option                      | Required | Default | Description |
| --------------------------- | -------- | ------- | ----------- |
| `-f, --file <file>`         | **Yes**  | None    | Path to the package file to upload. |
| `-a, --authToken <token>`   | **Yes**  | None    | Your [upload token](#upload-token), including the `auth_` prefix. |

## Versions

Upload reads the version from the `root-manifest.json` packed inside the `.pkg` file, not from the one in your project folder. Each upload needs a version greater than the latest version you've uploaded.

After you change `version` in `root-manifest.json`, build a new package with `npx rootsdk build package` and upload that file. If the upload says your version "is not greater than the latest existing version" and names an older version than the one in your manifest, you're uploading a package built before the change.

## Package size

A package can be at most 100 MiB. Upload checks the size before it sends anything and stops if the package is larger, and `npx rootsdk build package` warns when the package it builds is over the limit.

Large packages usually carry `node_modules` the server doesn't need, or binary files that belong in the asset pipeline. Check what's in `node_modules` first. For apps, [How the package size limit works](../../app-docs/develop/server/server-project-overview.md#how-the-package-size-limit-works) has more detail.

## Rejected uploads

Upload checks the package's client bundle, because anyone can download it. If the bundle holds files that must stay private, or a Root token, the upload stops with a message that starts with `Upload rejected:` and names the files. Remove them as described in [Keep secrets out of your client](package.md#keep-secrets-out-of-your-client), build the package again, and upload it with the same version number.

## Examples

```bash
npx rootsdk upload package --file ./rootapp-1-2-3.pkg --authToken auth_...
```

## Next step

Pre-release the version to test it in your staging community, or release it. See [Pre-release and release](release.md).