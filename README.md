# RavenEra

**Version 1.5 — 2026-12-30**

A low-level compatibility layer that extends the client's scripting API. It gives addon
authors access to unit data and actions that the stock scripting API does not expose:
exact positions, distances, line of sight, target and focus control, raid marks, nameplates,
creature names and types, loot handling, AoE-zone data, overlay zones and a small set of
protected UI operations.

The main addon-facing gate functions live in the DLLs:

```lua
RavenEraGate("Command", "argument")    -- units, world, loot, overlay and protected UI
HearthDBGate("Command", "argument")    -- SQLite commands in the separate HearthDB DLL
```

The loader takes over script-table entries that no addon uses and renames them to these
names; the name strings live in the loader's own memory. No addon is required to call
them.

For `RavenEraGate("InteractIn", ...)` to work, bind Ctrl+Shift+F6 to `INTERACTTARGET` in
the client first:

```lua
SetBinding("CTRL-SHIFT-F6", "INTERACTTARGET")
```

See **[API.md](API.md)** for the complete command reference. It lists the **66 production
`RavenEraGate` commands** and has an **In-game use** column for every command.

## Changes in 1.5

- New production command `FishingPullN`: `key|<key>` assigns the single physical key the
  DLL watches for a manual fishing pull, and `key|0` (aliases `off`/`none`) disables the
  watcher and clears the pending press. The command does not cast and does not synthesize
  input.
- `FishingBiteN` still reports the bobber bite pulse, and the same per-frame call now also
  delivers the manual pull. Call `FishingPullN` first, then `FishingBiteN` every frame on
  the main Lua thread; call `FishingPullN` with `key|0` when the channel stops. See
  **Fishing: required call order** in [API.md](API.md).
- The production command count is 66.

## Changes in 1.4

- `FishingBiteN` reports the fishing-bobber state pulse while Fishing is channelled.
  Poll it from addon code; `1` stays set for about 0.35 s. The background snapshot covers
  all bobber instances and has no owner filter.
- Overlay zones stay in Present, on top of the UI. The experimental under-UI injection
  mode is not enabled in this production build.
- The production command count is 65. `OverlayModeN` remains a dev-only command.

## Changes in 1.3

- Production is reduced to the commands intended for addon authors. Developer and research
  tools are kept in a separate dev build and are not part of the release.
- `UnitGuidN` returns the exact low/high GUID halves; unit readers accept unit
  tokens as well as short GUIDs; `UnitCreatureID`, `UnitCreatureFamilyID`,
  `UnitIsPlusMob`, `UnitIsTapped` and `UnitIsTappedByPlayer` expose creature/loot state.
- cooperative unit scanning through `ScanUnits2ReqN` / `ScanUnits2PollN`, and
  non-blocking AoE-zone geometry through `AoeZonesReqN` / `AoeZonesPollN`.
- `UnitSnapN`, `HostileFastN`, `ObjNearbyN`, `TargetByName`, `AssistByName`,
  `CreateMacro`, `EditMacro`, `SetAttribute` and the overlay-zone API
  (`ZoneSetN`, `ZoneDelN`, `ZoneClearN`).
- **Removed:** `UnitNameFromGuid`, `UnitCreatureTypeID` and `NearbyLootable` aliases;
  `ScanUnits`, `ScanUnits2`, `UseAct` and `UseAction`; and a number of old research-only
  commands that are no longer in the production build. `/castguid` and `/cg` from the old
  RavenScan are removed together with `UseAct`.
- The 1.2 `RavenEraLib.Scan` helper targets the removed `ScanUnits` command. Do not use
  that helper with 1.3; call `ScanUnits2ReqN` / `ScanUnits2PollN` directly.

## Scope

* **One client build only.** The libraries read hardcoded memory offsets of one specific
  client build. Any other build, language pack or client patch will fail.
* **Not for commercial use.** Personal, educational and non-commercial addon development only.
* **No warranty.** The libraries read and write client memory. They can crash the
  client, and no support is provided.

---

## Contents

| File           | Role                                                                                 |
| -------------- | ------------------------------------------------------------------------------------ |
| `version.dll`  | Proxy loader. Loads the other libraries and forwards the real `version.dll` exports. |
| `SlotPrep.dll` | Reserves script-engine slots early in startup so the gates can be registered.        |
| `RavenEra.dll` | World and unit gate: every `RavenEraGate(...)` command in `API.md`.                  |
| `HearthDB.dll` | SQLite engine: opens databases, runs queries, returns packed tables.                 |

`HearthDB.dll` is independent: it claims its own slot and works without `RavenEra.dll`.
It needs `version.dll` and `SlotPrep.dll` only to be loaded and to claim a slot.

The libraries expose commands, not a ready-made addon. The full list is in `API.md`.

---

## Installation

1. Close the game client.
2. Copy the four DLLs next to the game executable, into the same folder.
3. Start the client through your normal launcher.

The gates are registered as script-engine functions, so **no file is patched** — the
executable on disk stays untouched.

Verify the installation from chat:

```
/run print(RavenEraGate("Ping"))       -- unit gate, prints true
/run print(HearthDBGate("GetVersion")) -- SQL gate, prints 0 4 1
```

---

## Detection and risk

There is **no technical measure that guarantees a client-side tool cannot be detected**.
Anyone claiming otherwise is wrong. What this project does and does not do:

| Aspect                                       | Status                                                                                                                                                                                                                                                                                                |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Modifies the executable on disk              | **No.** The executable is never patched.                                                                                                                                                                                                                                                              |
| Adds files next to the executable            | Yes — the four DLLs.                                                                                                                                                                                                                                                                                  |
| Loads at startup under a system library name | Yes, `version.dll` is a proxy.                                                                                                                                                                                                                                                                        |
| Reads client memory                          | Yes. Every data command is a read of client structures.                                                                                                                                                                                                                                               |
| Writes client memory                         | **Yes, briefly and narrowly.** The loader rewrites three script-table function pointers at startup; the gate writes the target/focus descriptors and temporarily changes the client's protected-action flag around target and loot operations. No saved game data is written.                         |
| Sends synthetic input                        | One key press only: `InteractIn` sends Ctrl+Shift+F6, and only when the current target is a dead corpse within ~5 yards. There is no generic key press, no key hold and no movement control. For it to work, bind Ctrl+Shift+F6 to `INTERACTTARGET`: `SetBinding("CTRL-SHIFT-F6", "INTERACTTARGET")`. |
| Automates gameplay by itself                 | **No.** There is no combat logic and no autonomous decision loop; commands run when an addon calls them. Background workers only serve explicitly requested work: async AoE data, the delayed InteractIn press, the overlay renderer, or the fishing-key watcher. The fishing watcher polls the keyboard only while `FishingPullN` has a key assigned; `key|0` stops the polling. |

Practical precautions, in order of importance:

1. **Do not automate combat or other player actions.** Input automation is the behaviour
   most likely to be flagged, and it is not what this library is for.
2. **Keep the binaries unmodified.** Do not add strings, renames or extra exports — a
   scanner looks for known signatures, and custom builds make things worse, not better.

None of these is a guarantee. They only reduce the surface.

---

## What is not included

This release contains binaries and documentation only.

* No source code.
* No addons. The gates are called directly from your own script.
* No support for other client builds.

---

## Notes and caveats

* **Single threaded.** The gates must be called from the client's script thread, which in
  practice means from addon code and event handlers. Do not call them from other threads.
  The async AoE and unit scans have their public calls on this thread. The AoE worker does
  its heavy work in the background; the unit scan spreads its work across frames.
* **Interaction is protected.** `InteractIn` sends a real key press, which the client
  accepts only after the addon has selected a dead target in range. It does not check
  whether the corpse has loot. There is no general cast API in 1.4; the narrow protected
  target/focus setters and UI helpers in `API.md` are separate.
* **Memory layout.** Every offset is specific to the supported build. A client update will break
  the libraries and they will need to be rebuilt.
* **Stability.** Memory reads are guarded, but a wrong pointer can still crash the
  client. Test addons in a safe location first.
* **SQLite files.** `H("Open", path)` resolves the path relative to the client folder.
  Use `H("OpenAddon", addonName .. string.char(1) .. path)` for files shipped inside an addon.

---

## License

Non-commercial use only. See [LICENSE](LICENSE).

---

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by the game publisher or
any server operator. All trademarks belong to their respective owners. Use at your own
risk.
