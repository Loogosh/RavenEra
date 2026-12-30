# RavenEra DLL API

**Version 1.5 — 2026-12-30**

Complete command reference for the production `RavenEraGate` API in `RavenEra.dll`.

This document lists the **66 production commands** only. The developer diagnostics used
during reverse engineering are compiled into a separate dev build and are not part of a
release. The **In-game use** column explains what the command is for and what an addon can
give a player in the game.

## How you call it

```lua
RavenEraGate("Command", "argument")    -- the 66-command API described in this document
HearthDBGate("Command", "argument")    -- SQLite gate in the separate HearthDB DLL
```

The gate is available directly; no addon is required to call it. Most commands take the
command name and one payload string. `CreateMacro`, `EditMacro` and `SetAttribute` are the
documented exceptions: they read the extra arguments directly.

For `InteractIn` to work, Ctrl+Shift+F6 must first be bound to `INTERACTTARGET` in the
client:

```lua
SetBinding("CTRL-SHIFT-F6", "INTERACTTARGET")
```

`InteractIn` sends that key; it does not call the interaction function directly.

## Fishing: required call order

For fishing, call `FishingPullN` first to assign the key, then call `FishingBiteN`. The
documented order is:

```lua
-- When the Fishing channel starts (once per cast):
RavenEraGate("FishingPullN", "key|Y")    -- assign the physical key; replace Y with your key
RavenEraGate("FishingBiteN", "scan")     -- optional: refresh the bobber snapshot

-- Every frame on the main Lua thread while fishing:
local bite = RavenEraGate("FishingBiteN") -- returns the bite state and delivers the pull

-- When the channel stops or fishing is over:
RavenEraGate("FishingPullN", "key|0")    -- disable the key watcher
```

`FishingPullN` only tells the DLL which single physical key to watch. It does **not**
cast Fishing, does not press the key and does not pull the bobber by itself. The addon or
WeakAura casts Fishing and calls the gate. Use one key such as `Y`, `SPACE` or `F7`;
key combinations and mouse buttons are not supported.

`FishingBiteN` must be called **every frame on the main Lua thread**. It returns the bite
state (`0` or `1`) and also delivers a physical key press latched by the watcher assigned
with `FishingPullN`. Without this per-frame call, the assigned key is never processed,
even if the addon does not use the bite alert. `FishingPullN` must therefore be set
before the per-frame `FishingBiteN` polling starts.

A latched press is handled only while the player channels Fishing, the game window is in
the foreground, the chat edit box is not visible, an active bobber owned by the player
is found and the cursor is not already over that bobber. The first 300 ms after the
Fishing channel starts are ignored, so the cast key press cannot immediately pull the
bobber. While the key is held, only the press edge is handled; holding the key does not
repeat the action. The DLL does not synthesize keyboard input for fishing.

The chat check calls the optional `RavenFishingPull_ChatVisible()` function provided by
the separate `RavenFishingPull` helper addon. If that helper is not loaded, the chat
check is skipped and the other conditions still apply.

### `key|0` — disable the watcher

`key|0` is a special value, not an empty payload:

- `RavenEraGate("FishingPullN", "key|0")` clears the assigned key and the pending press.
  The watcher thread then stops polling the keyboard (it sleeps until a key is assigned
  again) and no physical presses are handled.
- `key|off` and `key|none` are accepted as aliases of `key|0`.
- `key|` with an empty value is invalid and returns `bad_key`. It does **not** mean
  "no key" and does not disable the watcher.

Call `key|0` when the Fishing channel stops. Assign the key again with `key|<key>` before
the next per-frame `FishingBiteN` call.

## The payload

The gate normally takes two arguments: the command name and one payload string. Extra
arguments to ordinary commands are ignored, so multiple values are joined in that string.
The separator depends on the command:

| Separator            | Used by                                              | Example                                                      |
| -------------------- | ---------------------------------------------------- | ------------------------------------------------------------ |
| `\x01` (character 1) | `ExportFile`, `AppendFile`, `ObjNearbyN`, `ZoneSetN` | `RavenEraGate("ExportFile", path .. string.char(1) .. text)` |
| `,`                  | `UnitDist`, `UnitBehindN`, `LosUnits` (two units)    | `RavenEraGate("UnitDist", "player,target")`                  |
| `;`                  | `TargetByName`, `AssistByName` (name and radius)     | `RavenEraGate("TargetByName", "Starving Snickerfang;80")`    |

Many commands ending in `N` return numbers; some return mixed values or strings (see the
tables). Prefer numeric commands for calculations.

> **Threading note.** Call the gate from the client's Lua thread (addon code). Calling it
> from another thread is unsupported.

## Parameter formats

| Placeholder | Meaning                                                                                                                                                                                                                                    | Example                              |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| `<low>`     | Low part of a GUID: the trailing hexadecimal part of `UnitGUID`. Case-insensitive.                                                                                                                                                         | `"277b29"`                           |
| `<guid>`    | Full GUID text (`Player-…`, `Creature-…`, `Pet-…`) **or** a short low.                                                                                                                                                                     | `"Creature-0-1-0-0-6466-0000003025"` |
| `<token>`   | A stock unit token. Examples: `player`, `target`, `focus`, `mouseover`, `pet`, `targettarget`, `party1`…`party4`, `pet1`…`pet4`, `raid1`…`raid40`, `raidpet1`…`raidpet40`, `boss1`…`boss8`, `nameplate1`…`nameplate40`, `arena1`…`arena5`. | `"target"`                           |
| `<radius>`  | Decimal radius in yards.                                                                                                                                                                                                                   | `"40"`                               |
| `<path>`    | Relative to the game folder: `Logs\…` (any depth) or a root-level `.log/.txt/.csv` file.                                                                                                                                                   | `"Logs\\out.txt"`                    |

`UnitGuidN(token)` returns both `low` and `high` halves. The target/focus setters
`TargetByGuid`, `TargetByGuidLow`, `FocusByGuid`, `SetTargetCore`, `SetTargetToken` and
`UnitNameN` use the collision-aware resolver: a bare low that matches two different live
objects is rejected instead of picking one at random. Other low-based readers are not
collision-safe; prefer a unit token or the full GUID when uniqueness matters.

Example GUID handling:

```lua
local ok, low, high = RavenEraGate("UnitGuidN", "target")
local full = UnitGUID("target")                    -- e.g. Creature-0-1-0-0-12201-000000D82E
local name = RavenEraGate("UnitNameN", full)       -- works with full GUID or token
```

## Status conventions

| Form               | Meaning                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------- |
| `true` / `false`   | Boolean result.                                                                               |
| `true, …`          | Success plus extra results; for `N` commands the rest is valid when the first value is true.  |
| no values / `nil`  | The unit or object was not found.                                                             |
| `false, reason`    | Target/focus operations may return `"ambiguous guid"`, `"not found"` or `"core call failed"`. |
| `<cmd>N` / `<cmd>` | Numeric results versus formatted text.                                                        |

## 1. Core and identity

| Command          | Input                            | Returns                                                            | Description                                                                                                                                                                                                               | In-game use                                                                                                                                                                 |
| ---------------- | -------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Ping`           | —                                | true                                                               | Sanity check that RavenEra.dll is loaded and the gate answers.                                                                                                                                                            | Health check before enabling any addon feature; if it is not true, hide the feature instead of producing Lua errors.                                                        |
| `GetVersion`     | —                                | 0, 1                                                               | Gate protocol version. This is not the game build.                                                                                                                                                                        | Check that the expected gate is present during addon startup; do not use it as a game-version test.                                                                         |
| `GetLocalPlayer` | —                                | Hex address string (zero string while the player is not available) | Raw pointer to the local-player object. Not a GUID and not a unit token.                                                                                                                                                  | Readiness check before player-dependent scans; helps avoid reading data during loading, death or a zone change.                                                             |
| `FishingBiteN`   | —, `scan` or `diag`              | 1 or 0                                                             | While the player channels Fishing (7620/7731/7732/18248), polls a background snapshot of all fishing-bobber objects (vtable g_wow+0x27CA3F0) and returns 1 for about 0.35 s when any +0x14C state changes 0x40000→0x40001. The same call also delivers the manual pull latched by the key assigned with `FishingPullN`. `scan` requests a fresh snapshot; `diag` returns the poll result plus count/valid/pulse. The bite pulse has no owner filter. | Drive a bite alert from addon OnUpdate: poll every frame and react on the 0→1 edge. Polling every frame is also required to process the key assigned with `FishingPullN`. |
| `FishingPullN`   | `key\|<key>` or `key\|0` (`key\|off`, `key\|none`) | `manual_key vk=0x...`; or `bad_key ...`                                                        | Assigns the single physical key watched for a manual fishing pull, or disables the watcher with `key\|0`. It does not cast or pull by itself: the assigned press is delivered by the per-frame `FishingBiteN` call. Call `FishingPullN` first, then `FishingBiteN` every frame; see **Fishing: required call order**. | Let an addon or WeakAura use one physical key to cast and then pull the bobber without moving the cursor onto it. The addon controls the cast and calls `FishingPullN` before `FishingBiteN`. |
| `UnitGuidN`      | unit token                       | true, hexLow, hexHigh; or false                                    | Resolves a unit token to both halves of its GUID.                                                                                                                                                                         | Store or compare exact unit identity; distinguish a pet from a creature that has the same short GUID low. Feed the high half to collision-aware commands.                   |
| `ResolveToken`   | unit token; empty means target   | "r=… lo=… hi=…"                                                    | Diagnostic string with the low/high GUID halves resolved from a unit token.                                                                                                                                               | Developer debugging of token-to-GUID mapping; ordinary addons normally do not need this.                                                                                    |
| `TokenForGuid`   | low or unit token                | unit token string or nil                                           | Finds a standard unit token (player, target, nameplateN, …) for that GUID.                                                                                                                                                | Calls stock Unit API functions (UnitName, UnitAura, UnitHealth) when you only have a GUID; first match wins, so it is not collision-safe.                                   |
| `UnitNameN`      | guid text, hex-low or unit token | string name; nil, "ambiguous guid"; or nil                         | Returns the creature-info name (or inline/player name when available).                                                                                                                                                    | Show names, build search lists and nameplates without changing your target. For a tamed pet this is the template name (e.g. Rabid Longtooth), not the owner-given nickname. |

## 2. Objects, position and geometry

| Command       | Input                          | Returns                                                                                      | Description                                                                                           | In-game use                                                                                                                            |
| ------------- | ------------------------------ | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `ObjByGuid`   | low or unit token              | "found=… vt=… pos=x,y,z" or found=null                                                       | Fast object lookup without a heap scan; accepts a token too.                                          | Diagnostics and advanced addons that need the object address, vtable or position; found=null does not prove the object does not exist. |
| `ObjNearbyN`  | x \x01 y \x01 z \x01 radius    | n and "guid:x:y:z;…" (up to 8 nearest objects)                                               | Finds nearby objects around an arbitrary point.                                                       | Rare spell-object discovery in the RavenW2S events path; most addons do not need it.                                                   |
| `UnitPos`     | low or unit token              | "r=1 x y z o" or zeroed string                                                               | Position and facing as a string.                                                                      | Simple coordinate display and logs; for numeric geometry use UnitPosN.                                                                 |
| `UnitPosN`    | low or unit token              | ok, x, y, z, o                                                                               | Numeric position and facing.                                                                          | Distances, line-of-sight preparation, directional arrows and overlay geometry.                                                         |
| `UnitDist`    | a,b or a;b (each low or token) | dist, rawdist, 1; or -1, ra, rb                                                              | 3D distance with both units' combat reach subtracted.                                                 | Range checks that respect model size; tells whether a melee attack or spell is in reach of a target.                                   |
| `UnitBehindN` | a,b (each low or token)        | ok, behind, angle                                                                            | Whether a is behind b, with the angle in degrees.                                                     | Positional ability hints (backstab) and auto-facing checks.                                                                            |
| `UnitSnapN`   | unit token                     | 16 values: ok, "guid", guidLow, objX,objY,objZ, liveX,liveY,liveZ, facing, six extra numbers | Extended position snapshot: static object position, live-model position, facing and extra candidates. | Centres target-based ground zones on moving models in the optional RavenW2S events path; for an ordinary position use UnitPosN.        |
| `LosUnits`    | a,b (each low or token)        | "insight=… hit=… d=… dist=…" or err=…                                                        | Line-of-sight test between two units.                                                                 | Check whether a target is in clear line for a pull, shot or spell without wasting resources; insight=1 means the ray is clear.         |

## 3. Reaction, health and unit state

| Command                | Input             | Returns                                              | Description                                                                                               | In-game use                                                                                              |
| ---------------------- | ----------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ReactionN`            | low or unit token | reaction 1…8, or no value                            | Reaction of the unit to the player: 1 hated, 2 hostile, 3 unfriendly, 4 neutral, 5 friendly, 6+ honoured. | Colour and filter friendlies, neutrals and enemies; sort target lists by reaction.                       |
| `IsHostile`            | low or unit token | true or false                                        | Reaction <= 3 counts as hostile; the attackable flag is only a fallback.                                  | Decide whether a unit is an enemy for filters, targeting helpers and warning effects.                    |
| `HostileFastN`         | low or unit token | true or false                                        | Fast hostility check from the shared object list.                                                         | Bulk classification of many units or AoE-zone casters; for one important check use IsHostile.            |
| `UnitHPN`              | low or unit token | ok, hp, maxhp, level                                 | Health and level as numbers.                                                                              | Health bars, danger warnings, execute checks and target comparisons.                                     |
| `UnitPowerN`           | low or unit token | ok, power, maxpower, powerType                       | Current/max resource and type (0 mana, 1 rage, 2 focus, 3 energy).                                        | Resource bars and warnings that a spell costs more mana/energy than you have.                            |
| `UnitStats`            | low or unit token | r=1 hp=… max=… pow=… maxpow=… level=… armor=…        | Full stat summary as text.                                                                                | Logs, tooltips and diagnostics; use UnitStatsN for arithmetic.                                           |
| `UnitStatsN`           | low or unit token | ok, hp, maxhp, power, maxpower, level, armor         | Numeric stat block including armor.                                                                       | Custom unit frames and comparisons of targets; feeds damage or survivability calculations.               |
| `UnitReachN`           | low or unit token | ok, reach, radius                                    | Combat reach and hit radius.                                                                              | Exact melee-range checks for large or small models and for UnitDist-based helpers.                       |
| `UnitResistN`          | low or unit token | ok, armor, holy, fire, nature, frost, shadow, arcane | Armor and six magic-school resistances (eight values including ok).                                       | Choose the most effective damage school and show defensive stats of a target.                            |
| `UnitOwner`            | low or unit token | "ok=1 lo=… hi=…"                                     | Owner GUID of a pet or totem; lo=0 when there is no owner.                                                | Tell your own pet or totem from someone else's, and target/assist the owner instead of the minion.       |
| `UnitTarget`           | low or unit token | Low GUID of that unit's current target, or nothing   | Reads what the selected unit is targeting.                                                                | See who a tank or your pet is attacking; build assist logic without switching the player's target first. |
| `UnitTypeN`            | low or unit token | typeId, typeName                                     | Creature type id and English name (Beast, Demon, Undead, …; Unknown outside 1..11).                       | Filter targets by creature type and suggest spells that work on that type.                               |
| `UnitCreatureID`       | low or unit token | number or nil                                        | Template entry of the creature from its descriptor.                                                       | Identify the exact NPC/mob for loot tables, rare databases and quest helpers.                            |
| `UnitCreatureFamilyID` | low or unit token | number; nil when not found                           | Creature family id; 0 means no family.                                                                    | Classify wolves, cats and other pet families for filter and database purposes.                           |
| `UnitIsPlusMob`        | low or unit token | true/false; nil when not found                       | True when the PLUS_MOB flag or creature rank 1..3 is set.                                                 | Mark elite, boss and plus mobs separately from trash.                                                    |
| `UnitIsTapped`         | low or unit token | true/false; nil when not found                       | Whether the unit or corpse is already tapped (claimed as loot) by anyone.                                 | Avoid fighting or walking to a mob/corpse already claimed by another player.                             |
| `UnitIsTappedByPlayer` | low or unit token | true/false; nil when not found                       | Whether the tap belongs to the player.                                                                    | Separate your own loot from another player's; useful for loot filters and group helpers.                 |

Hostility rule: hostile means reaction <= 3; neutral units are not hostile. The attackable flag is a fallback only when reaction is unavailable. Units owned by the player (own pets and totems) are excluded from hostility checks.

## 4. Targeting and focus

| Command           | Input                            | Returns                                              | Description                                                                                  | In-game use                                                                                                                          |
| ----------------- | -------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `TargetByGuid`    | unit token, full GUID or hex-low | true; or false, reason                               | Sets the player's target with a collision-aware and GUID-type-aware lookup.                  | Target a specific NPC or player by known GUID without clicking its model; leaves the target alone on ambiguous low.                  |
| `TargetByGuidLow` | unit token, full GUID or hex-low | true; or false, reason                               | Same collision-aware target setter; kept for callers of the old short-GUID name.             | Target a unit by short GUID for lists, loot helpers and assist logic.                                                                |
| `TargetByName`    | name or name;radius              | true, hexLow, dist; or false, "bad name"/"not found" | Targets the nearest unit with an exact case-insensitive name inside the radius (default 40). | Pull or loot a particular quest/rare mob by name without hunting for it on screen; the player is never matched.                      |
| `AssistByName`    | name or name;radius              | true, hexLow, dist; or false, reason                 | Finds the named unit and targets that unit's current target.                                 | Assist a named tank, leader or pet with one call; returns the found unit's low, not its target's low.                                |
| `SetTargetCore`   | unit token, full GUID or hex-low | true; or false, reason                               | Low-level target setter that bypasses the protected stock Lua path.                          | Programmatic target changes for addons/macros, e.g. auto-assist or loot routing; success means the engine call returned without SEH. |
| `SetTargetToken`  | unit token, full GUID or hex-low | true; or false, reason                               | Same branch as SetTargetCore, under the older name.                                          | Compatibility name for addons that set target by token; identical behaviour and failure reasons.                                     |
| `ClearTargetCore` | —                                | true unless the engine call raises an exception      | Clears the current target at the descriptor level.                                           | Drop an auto-selected or loot target so it is not attacked again; stock ClearTarget is protected.                                    |
| `LastTarget`      | —                                | true or false                                        | Re-targets the previous player target.                                                       | Return to combat target after looting a corpse or temporarily selecting another unit.                                                |
| `FocusByGuid`     | unit token, full GUID or hex-low | true; or false, reason                               | Sets the focus unit by collision-aware lookup.                                               | Quickly focus a specific ally or enemy without a mouse click.                                                                        |
| `SetFocusToken`   | unit token                       | true or false                                        | Sets the focus descriptor directly from a unit token.                                        | One-call focus assignment for macros and addons that already know the unit token.                                                    |
| `ClearFocus`      | —                                | true if the descriptor write succeeded               | Clears the focus descriptor.                                                                 | Release the focus slot after a fight or before assigning a new focus target.                                                         |

## 5. Scanning and AoE-zone discovery

| Command                 | Input                   | Returns                                                 | Description                                                                                    | In-game use                                                                                                                                          |
| ----------------------- | ----------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ScanCorpses`           | radius (default 40)     | "n=N" and a "guid:dist:hasLoot …" list                  | Finds dead units with loot in the radius; hasLoot comes from the engine.                       | Core of AutoLootedRaven: walks to nearby corpses that actually have loot.                                                                            |
| `ScanMarks`             | —                       | "n=K m:guid …" one string                               | Reads the eight raid-marker slots into a compact list.                                         | Raid/assist addons can sort targets or show which mob carries skull, moon, star and other marks.                                                     |
| `ScanNameplates`        | —                       | "n=K 1:guid 2:guid …" or exactly "n=0"                  | Lists visible nameplate slots and their GUID-lows in one pass.                                 | Nameplate addons, castbars and clickable overlays can bind a visible nameplate to the exact unit.                                                    |
| `LootProbe`             | low or unit token       | "rc=… obj=… id=… hasLoot=… canLoot=…"                   | Asks the engine whether a corpse has loot and whether it can be opened.                        | Check loot before moving or pressing interact; hasLoot is the reliable field, canLoot is not.                                                        |
| `ScanUnits2ReqN`        | radius[,d] (default 40) | generation (number)                                     | Starts a cooperative time-sliced unit scan; d includes dead units.                             | RavenScan's main scan: updates a nearby-unit list without freezing the game frame.                                                                   |
| `ScanUnits2PollN`       | —                       | state, generation, ageMs, count, list, processed, total | Advances the cooperative scan by about 3 ms and returns its progress.                          | Call from OnUpdate; when state=2 use count and the 15-field list: guid;dist;hp;mx;lvl;kind;reaction;utype;name;hipart;reactRaw;pw;mpw;inCombat;rank. |
| `AoeZonesN`             | —                       | count and a geometry string                             | Blocking scan of live ground AoE objects (spell, caster GUID, radius, position, hostile flag). | Read all active enemy ground zones at once for a warning overlay; blocking, so the async trio below is preferred.                                    |
| `AoeZonesReqN`          | —                       | 1 or 0                                                  | Requests a background recalc of AoE-zone geometry.                                             | After an enemy cast this asks the worker for fresh zones; the result is read through AoeZonesPollN.                                                  |
| `AoeZonesPollN`         | —                       | generation, busy, pending, count, lastMs, scans, zones  | Returns the latest worker snapshot and worker status.                                          | Drives RavenW2S warnings: dangerous circles/cones are drawn from the new snapshot without a main-thread memory scan.                                 |
| `AoeZonesAsyncVersionN` | —                       | 1 if async AoE API/worker is available, else 0          | Feature probe that also lazily starts the AoE worker.                                          | Hidden integration detail for RavenW2S; ordinary addon authors do not need this.                                                                     |

`ScanUnits2ReqN` / `ScanUnits2PollN` are the canonical unit scan for UI use. The synchronous `ScanUnits` and `ScanUnits2` commands were removed: they blocked the Lua thread. The polling call should be made from OnUpdate; when `state == 2`, the list contains 15 semicolon-separated fields per unit: `guid;dist;hp;mx;lvl;kind;reaction;utype;name;hipart;reactRaw;pw;mpw;inCombat;rank`.

## 6. Loot and interaction

| Command      | Input                                 | Returns                                 | Description                                                                                                                                                                                                                                     | In-game use                                                                                               |
| ------------ | ------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `InteractIn` | delay in ms, 0..5000 (empty = 0)      | true or false                           | Presses Ctrl+Shift+F6 on the selected dead target within about 5 yards, optionally after a delay. Bind Ctrl+Shift+F6 to INTERACTTARGET first with SetBinding("CTRL-SHIFT-F6", "INTERACTTARGET"). It does not check whether the corpse has loot. | AutoLootedRaven's loot opening: one delayed key press, foreground-checked and re-validated when it fires. |
| `Loot`       | slot number starting at 1 (empty = 1) | 1 taken, 0 engine refused, -1 exception | Takes one item from an already-open loot window.                                                                                                                                                                                                | Auto-loot loops over slots to put loot into the bags without manual clicks.                               |

## 7. Files

| Command      | Input          | Returns                      | Description                                                   | In-game use                                                                                                              |
| ------------ | -------------- | ---------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `ImportFile` | path           | contents string; or nil, err | Reads a text file under Logs/ or a root log file (max 32 MB). | Load addon configuration/reports or data exchanged with an external tool; only Logs and root .log/.txt/.csv are allowed. |
| `ExportFile` | path \x01 text | true; or nil, err            | Overwrites an allowed text file with up to 32 MB.             | Save reports, session statistics and debug data for analysis; unsafe paths are rejected.                                 |
| `AppendFile` | path \x01 text | true; or nil, err            | Appends text to an allowed file (max 32 MB per write).        | Keep a growing combat/event log across the session without rewriting previous lines.                                     |

## 8. Protected frames and macros

| Command        | Input                                             | Returns                        | Description                                                                    | In-game use                                                                                                |
| -------------- | ------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `SetAttribute` | frame, name, value as separate arguments          | true; or false, message        | Sets a secure-frame attribute through the protected gate, including in combat. | Update macrotext or another secure frame attribute for action bars and unit frames without manual editing. |
| `CreateMacro`  | name, icon, body[, isLocal] as separate arguments | macro index; or false, message | Creates a standard WoW macro through the protected gate.                       | Addon setup can create a rotation/marker macro for the player once and bind it to a button.                |
| `EditMacro`    | index[, name, icon, body] as separate arguments   | macro index; or false, message | Edits an existing macro; nil leaves fields unchanged.                          | Keep dynamic macros in sync with talents or the current situation without opening the macro UI.            |

## 9. Overlay zones

| Command      | Input                    | Returns                     | Description                                                                                     | In-game use                                                                                       |
| ------------ | ------------------------ | --------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `ZoneSetN`   | id \x01 key=value;… spec | true, "ok"; or false, error | Creates/updates up to 32 overlay zones (radius, ttl, x/y/z, optional anchor g=, colours, mark). | RavenW2S draws warning circles/cones on the ground for enemy AoE, boss self-AoE and target auras. |
| `ZoneDelN`   | zone id                  | true or false               | Removes one zone by id.                                                                         | Remove an individual dangerous circle/cone when its aura or cast expires.                         |
| `ZoneClearN` | —                        | true                        | Removes all active overlay zones.                                                               | Clear the screen after combat, zone change, reload or when turning the visual pack off.           |

Zones are drawn in Present, on top of the UI. The earlier under-UI injection path is not enabled in this release: in a raid, after the first textured mark pass, the world disappeared.

## Notes and caveats

- **One client build only.** Offsets are tied to the supported 1.14 client build. Any other
  build or patch will fail; a new client requires a new DLL.
- **Fishing key watcher.** `FishingPullN` does not synthesize input. It watches a real
  physical key, and only while that key is assigned; `key|0` disables the polling. The
  press is delivered by the per-frame `FishingBiteN` call described under **Fishing:
  required call order**.
- **Protected input.** `InteractIn` is the only synthetic input path. It only sends the
  interact key to a selected dead target within about five yards, after checking that the
  game is the foreground window. It does not check whether the corpse has loot. There is
  no generic key press, movement or combat input.
- **Files.** File commands only accept paths under `Logs\` or root-level text files. The
  limit is 32 MB; unsafe paths and incomplete writes return an error.
- **Stability.** Memory reads are guarded, but an invalid pointer can still crash the
  client. Test addons in a safe location first. There is no warranty.
- **License.** Non-commercial use only; see `LICENSE`.
- **Disclaimer.** This project is not affiliated with, endorsed by or sponsored by the game
  publisher or any server operator. All trademarks belong to their respective owners.
