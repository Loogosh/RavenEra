# RavenEra 1.4 — release notes

Prepared: 2026-12-24

This release ships binaries and documentation only: no addons and no source code.
`API.md` now documents the **65 production `RavenEraGate` commands** and includes an
**In-game use** column for every command.

## Highlights

- `FishingBiteN` watches the fishing-bobber state pulse while Fishing is channelled
  (`7620` / `7731` / `7732` / `18248`). Poll it from addon code. The command returns `1`
  for about 0.35 s after a bobber transitions `0x40000 → 0x40001`, otherwise `0`.
  `scan` requests a fresh background snapshot; `diag` returns the poll result plus
  snapshot statistics. The snapshot covers all bobber instances and has no owner filter.
- Overlay zones are drawn in Present, on top of the UI. The experimental under-UI
  injection mode is not enabled in this production build. `OverlayModeN` is not part of
  the release.

## Changes since 1.3

- Added production command: `FishingBiteN`.
- The verified background-snapshot fishing implementation is retained.
- Production overlay draw path is Present only. The 1.3 overlay-zone commands
  (`ZoneSetN`, `ZoneDelN`, `ZoneClearN`) are unchanged.
- 1.3 callers keep working. No command was removed.

## Verification and checksums

- Production command count: **65**.
- Documentation lists 65 production commands and no dev-only commands.
- `bin/RavenEra.dll` is the current production build:
  `A62015490294F7B2A3CE1A4404231C3480D28D15379D522E41215F874DA2A9C7`
  (162304 bytes).
- The other three DLLs in `bin/` stay at their 1.3 files; only the RavenEra gate changed.

- Stress tests of Present and under-UI overlay drawing (rapid mass zone create/clear) did
  not reproduce a reported D3D11 world-disappearance incident. It remains under
  investigation; the release keeps the stable Present overlay path.

Live smoke-test after installation on a running client is still recommended.
