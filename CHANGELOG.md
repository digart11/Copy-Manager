# Changelog

## 1.5.0 | 2026-12-28

- Local folder copies now check staged names, file types, sizes and directory stream inventories before publishing a new tree. This catches incomplete copies even when Robocopy reports success.
- Same-volume moves stop if another folder takes the selected folder’s place, including during a merge.
- Eligible cross-volume moves into registered sync folders now support mixed selections and new folders. Copy Manager verifies published data and user streams with SHA-256 before removing each original.
- Dropbox transfers prefer staging outside the sync folder when permissions allow. Temporary locks get bounded retries, and pending cleanup has its own message.
- Eligible replacements preserve the destination’s permissions. Extra destination streams can trigger a separate warning after Replace All. Cancellation waits for an active in-place write to finish.
- Conflict prompts use the initiating window’s monitor when available. Reports distinguish an elevated FLDR connection refusal from a transfer failure.
- Setup recognizes the verified RC3 installation alongside earlier supported releases.
