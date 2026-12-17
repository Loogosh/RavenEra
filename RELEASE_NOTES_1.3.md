# RavenEra 1.3 — release notes

Prepared: 2026-12-17

This release ships binaries and documentation only: no addons and no source code.
`API.md` now documents the **64 production `RavenEraGate` commands** and includes an
**In-game use** column for every command.

## Highlights

- Exact unit identity with `UnitGuidN` (`ok, low, high`); unit readers accept unit tokens
  as well as short GUIDs.
- Cooperative unit scanning with `ScanUnits2ReqN` / `ScanUnits2PollN` and asynchronous
  AoE-zone discovery with `AoeZonesReqN` / `AoeZonesPollN`.
- Unit and AI helpers include: `HostileFastN`, `UnitSnapN`, `UnitOwner`, `UnitCreatureID`,
  `UnitCreatureFamilyID`, `UnitIsPlusMob`, `UnitIsTapped`, `UnitIsTappedByPlayer`.
- Targeting helpers include: `TargetByName`, `AssistByName`.
- Overlay zones: `ZoneSetN`, `ZoneDelN`, `ZoneClearN`.
- Protected UI helpers: `CreateMacro`, `EditMacro`, `SetAttribute`.
- Production-only command set. Developer diagnostics live in a separate dev build and
  are not part of the release.
- `InteractIn` requires Ctrl+Shift+F6 to be bound to `INTERACTTARGET` in the client:
  `SetBinding("CTRL-SHIFT-F6", "INTERACTTARGET")`.

## Breaking changes since 1.2

- Removed aliases: `UnitNameFromGuid`, `UnitCreatureTypeID`, `NearbyLootable`.
- Removed synchronous unit scans: `ScanUnits`, `ScanUnits2`. Use the cooperative
  `ScanUnits2ReqN` / `ScanUnits2PollN` pair.
- Removed `UseAct` and `UseAction`. The old `/castguid` and `/cg` RavenScan commands are
  not part of this release. `InteractIn` remains the only synthetic input path.
- A number of old research/diagnostic commands present in the 1.2 documentation
  (`Caps`, `ArmNextTarget`, `Camera*`, `NearestHostileN`, `NearestAttackableN`, `ScanObj`,
  `NameplateGuid`, `NameplateIndex`, `MarkGuid`, `UnitHP`, `UnitReach`, `UnitResist`,
  `UnitLastTarget`, `Reaction`, `InteractKey`, `LootProbeN`, `Los`, `CombatLogAdd`,
  `Assist`, `ver`, `ObjMgr`, `ObjCount`, `ObjDbg`, `FocusDesc`, `UnitCandidateList`) are
  not in the production gate. New equivalents are documented in `API.md`.
- `ImportFile`, `ExportFile` and `AppendFile` are restricted to `Logs\` or a root-level
  `.log`/`.txt`/`.csv` file (32 MB limit). Errors are returned as `nil, err`; `ImportFile`
  no longer returns the string `"open failed"`.
- Target/focus setters (`TargetByGuid`, `TargetByGuidLow`, `FocusByGuid`, `SetTargetCore`,
  `SetTargetToken`) use collision-aware resolution: a low GUID matching two live objects
  returns `false, "ambiguous guid"` instead of choosing one.
- `UnitPowerN` returns four values (`ok, power, maxpower, type`); `UnitDist` returns
  `dist, rawDistance, 1`; `UnitNameN` returns the creature template name for a pet
  (for example `Rabid Longtooth`, not the owner-given nickname).
- `InteractIn` uses one reusable worker, clamps delays above 5000 ms, rejects a negative
  delay, checks the foreground window and re-validates the target when the delayed press
  fires.
- The 1.2 `RavenEraLib.Scan` helper calls the removed `ScanUnits` command. Do not use it
  with 1.3; call `ScanUnits2ReqN` / `ScanUnits2PollN` directly.

## Verification and checksums

- Production command count: **64**; ASYNC-SAFE 9, TIME-SLICE 105, SYNC-ONLY 69.
- Documentation lists 64 production commands and no dev-only commands.
- `bin/RavenEra.dll` is the current production build:
  `5446DABA631DC4ECAE536D43FAC36D1F5F9535C2B779F1FC8FE662907FB4A72C`.
- The other three DLLs in `bin/` are left at their verified 1.2 files; only the
  RavenEra gate changed.

Live smoke-test after installation on a running client is still recommended.
