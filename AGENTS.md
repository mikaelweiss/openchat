# Open Chat

Cross-platform AI chat client (macOS, Windows, Linux, iOS, Android) built with Tauri v2, React, TypeScript and Tailwind. Uses Bun.

## Commands

- `bun run build`: typecheck and build the frontend. Run it before finishing any change.
- `bun run dev:desktop`, `bun run dev:ios`, `bun run dev:ios:simulator`, `bun run dev:android`
- `scripts/fix-ios-dev.sh`: fixes missing Swift compatibility libs and the firewall for iOS device dev.

The owner usually has the app running with hot reload, so launching it yourself will usually fail. Ask them to check the running app instead.

## Notes

- API keys go through `src/utils/secureStorage.ts` (system keychain via Tauri commands), never plain files or the SQLite database.
- Issues are tracked in the Linear workspace "Open Chat", not GitHub Issues.
- Releases: use the `bump-version`, `release-desktop` and `release-ios` skills. `Cargo.toml`, `package.json` and `tauri.conf.json` versions must match or CI fails.

<important if="you are making a user-facing change or bug fix">

Add one line to `## [Unreleased]` in `CHANGELOG.md` under Added, Changed or Fixed, written from the user's view ("Fixed issue where..."). Skip internal changes, and skip it if the feature already has an unreleased entry.
</important>
