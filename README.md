# UniClipboard Plugin Marketplace Registry

Static catalog (`registry.json`) for UniClipboard's online Plugin Marketplace.

Each entry pins a public plugin repository and immutable commit. UniClipboard verifies every installation locally against the repository's `spec.toml` and SHA-256 digests before admitting the plugin.

## Compatible releases (`registry-v2.json`)

Hosts that support version 2 fetch `registry-v2.json` first. Each entry pins
one release by full commit SHA and lists verified `platforms` and per-platform
`assets` requirements from its manifest. Multiple releases may share an ID.
The host selects the newest compatible release using the service version,
desktop version and platform. Keep older compatible releases in the list.

When publishing, update the v2 catalog and verify the GitHub release asset
digests against the pinned manifest. Update `registry.json` only for releases
compatible with legacy hosts. The existing mirror script syncs v1 only.

## Legacy format (`version: 1`)

- `registry.json`: top-level `{ "version": 1, "updated_at": "YYYY-MM-DD", "plugins": [...] }`.
- Categories: `share`, `text`, `organize`, `sync`.
- An entry may include `i18n` with language-tagged overrides for `name`, `author`, `summary`, `description`, `highlights`, `how_to`, and `privacy`. Keep the untagged fields as the default text. An array override must have the same item count as its default. The Desktop selects the full language tag, then its primary language, then the default for each field.
- Desktop fetches `https://raw.githubusercontent.com/UniClipboard/unic-plugins/main/registry.json`, caches validated entries locally, and falls back cleanly when offline.

## Official Mirror (`plugins.uniclipboard.app`)

To accelerate marketplace browsing and plugin downloads for users in China, this repository includes the static mirror synchronizer, 1Panel OpenResty config, and systemd timer under [`mirror/`](mirror/README.md).

