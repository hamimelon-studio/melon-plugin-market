# Melon Realm plugin market — submissions

This repository is where plugins for Melon Realm are submitted, reviewed and published. Anyone can
read every plugin here, comment on a submission and learn from what others wrote.

## Submitting a plugin

1. Write and test it in the desktop **Plugin Playground** (Melon Realm for desktop, `--playground`).
2. Use **Source › Export for the market**. It runs the automatic checks Melon runs on every
   submission and writes `<id>-<version>.melonplugin`. Fix every error it lists before submitting.
3. Open a pull request that adds your plugin folder under `plugins/<id>/` (the unzipped package:
   `manifest.json`, `plugin.js`, and any assets). Say in the description:
   - what it does, and why it needs each permission and host it lists;
   - **listed** (shown to everyone) or **unlisted** (installable only from its link, for example to put
     your own plugin on your own phone);
   - who it suits: everyone, or a minimum age (9+, 13+, 16+, 18+).
4. A person at Melon runs the automatic checks on your pull request and reads the plugin. Problems
   are posted as review comments.
5. Once approved, Melon signs it and publishes it under `market/`. Phones install only plugins Melon
   has signed.

An update is a new pull request with a higher `version`. An update that adds a permission or a host
is read again, and users are asked to agree to the new access before it installs.

## What the automatic checks require

- `manifest.json` on plugin SDK 2: a reverse-DNS `id` (lowercase, at least one dot), `"sdkMajor": 2`,
  `"runtime": "JAVASCRIPT"`, `extensions` from the SDK 2 ids (`media-library.classify`,
  `media-library.metadata`, `media-library.tags`, `media-library.duplication`,
  `photo-video-library.place`, `explorer.player`), every permission in `permissions`, and every host
  the plugin calls in `networkHosts` (`api.example.com`, or `*.example.com` for its subdomains).
  A plugin written for SDK 1 is turned away: update it first.
- Only `plugin.js` holds code. Other files may be `json`, `md`, `txt`, `png`, `jpg`, `webp` or `svg`;
  no binaries, no native code, no other scripts.
- At most 2 MB per package and 512 KB of script.
- Every `host.*` call the script makes is declared, and exists in the SDK.

The reviewer is also told about permissions you declare but never use, URLs on hosts you didn't
list, and code built at run time (`eval`, `new Function`): explain them in the pull request.

## Rules

Read [CONTENT_POLICY.md](CONTENT_POLICY.md) before submitting. By submitting you agree to the
developer terms linked there.

## Reporting a plugin

In the app: open the plugin in **Plugin Manager › Market** and choose **Report this plugin**. Melon
reads every report and can switch a plugin off for everyone.
