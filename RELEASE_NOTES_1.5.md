# RavenEra 1.5 — release notes

Prepared: 2026-12-30

This release ships binaries and documentation only: no addons and no source code.
`API.md` now documents the **66 production `RavenEraGate` commands** and includes an
**In-game use** column for every command.

The updated "Fish Bite" WeakAura and the `RavenFishingPull` helper addon used during
testing are not part of this release; they remain separate, as in 1.4.

## Highlights

- New production command `FishingPullN`.
  - `RavenEraGate("FishingPullN", "key|<key>")` assigns one physical key (for example
    `Y`, `SPACE` or `F7`) for a manual fishing pull. It is not a cast and does not pull
    the bobber by itself.
  - `RavenEraGate("FishingPullN", "key|0")` is the special "key not assigned / watcher
    disabled" value: it clears the pending press and stops keyboard polling. `key|off`
    and `key|none` are aliases. An empty `key|` is invalid and returns `bad_key`.
- `FishingBiteN` keeps its bite pulse (`1` for about 0.35 s after a bobber transitions
  `0x40000 → 0x40001`) and the same per-frame call now also delivers the manual pull
  latched by the key assigned with `FishingPullN`.
- Required order for fishing: call `FishingPullN` first to assign the key, then call
  `FishingBiteN` every frame on the main Lua thread. Without the per-frame `FishingBiteN`
  call the assigned key is never processed. Call `FishingPullN` with `key|0` when the
  channel stops. See **Fishing: required call order** in `API.md`.
- The key watcher polls the keyboard only while a key is assigned. It handles only the
  press edge, requires the Fishing channel, foreground game window, an owned active
  bobber and a non-visible chat edit box, and ignores the first 300 ms after the channel
  starts. The DLL does not cast Fishing and does not synthesize keyboard input for
  fishing. The addon/WeakAura still performs the cast.

## Changes since 1.4

- Added production command: `FishingPullN` (`key|<key>` and `key|0`).
- Extended `FishingBiteN` to deliver the manual pull in the existing per-frame call.
- All other public commands are unchanged. No command was removed; 1.4 callers keep
  working.
- Developer diagnostics (`FishingGuardN`, `directactive`, `direct`, `setobj`, `set`,
  `trypull`, `restore`) remain in the separate dev build and are not part of this
  release.

## Verification and checksums

- Production command count: **66**.
- The production Gate command list matches the 1.4 list plus `FishingPullN` (66 names),
  and documentation lists 66 production commands with no dev-only commands.
- `bin/RavenEra.dll` is the current production build:
  `84DE686F75716883E5A1DA0B6BA2374F4BAB7D3DBC72AA4C5664B78257EA77C8`
  (166912 bytes).
- The other three DLLs in `bin/` are unchanged from 1.4.

Live smoke-test after installation on a running client is recommended.
