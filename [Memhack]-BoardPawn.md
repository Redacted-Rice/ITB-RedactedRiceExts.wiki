# Memhack BoardPawn

The Memhack BoardPawn struct represents a pawn (BoardPawn) in game memory and provides access to its data.

It has the standard [[Base Struct | [Memhack] Base Struct]] functions/fields.

**Note**: `pilot` uses a smart ("double") pointer pattern like other pilot pointers in the game. Pointer fields here use `noSetter` - there is no generated setter for the pointer itself. Mech core ints are read/written through the pointed-to addresses via `get/set HpCore` and `get/set MoveCore`.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| armedWeaponId | int | 0x40 | Armed weapon slot id (`memhack.ARMED_WEAPON_ID_*`) |
| selected | bool | 0x4C | In-mission selection flag (`hideGetter` / `hideSetter` -> `_getSelected` / `_setSelected`) |
| pawnType | ItBString | 0x94 | Mech type id string |
| pilot | pointer (Pilot) | 0x980 | Smart pointer to pilot currently in this pawn |
| moveSpeed | int | 0x990 | Raw move speed in memory (can be negative) |
| moveCores | CoreList | 0xC4C | Move innate upgrade core list (inline struct) |
| hpCores | CoreList | 0xC5C | Health innate upgrade core list (inline struct) |
| coresNormalUnassigned | int | 0xF68 | Normal cores in unassigned pool |
| coresNormalAssigned | int | 0xF6C | Normal cores in assigned pool |
| coresSkillBonusUnassigned | int | 0xF70 | Skill bonus cores unassigned |
| coresSkillBonusAssigned | int | 0xF74 | Skill bonus cores assigned |
| coresNormalUndoableUnassigned | int | 0xF78 | Undoable cores unassigned |
| coresNormalUndoableAssigned | int | 0xF7C | Undoable cores assigned |

Core and Weapon Id values are defined in [[Constants | [Memhack] Constants]].

### Data Functions

- [getArmedWeaponId](#getArmedWeaponId)
- [setArmedWeaponId](#setArmedWeaponId)
- [getPawnType](#getPawnType)
- [getPawnTypeStr](#getPawnTypeStr)
- [setPawnType](#setPawnType)
- [getPilot](#getPilot)
- [getPilotPtr](#getPilotPtr)
- [setPilotPtr](#setPilotPtr)
- [getMoveSpeed](#getMoveSpeed)
- [setMoveSpeed](#setMoveSpeed)
- [getHpCores](#getHpCores)
- [getMoveCores](#getMoveCores)
- [Reactor pool counts](#Reactor-pool-counts)
- [assignMechCore](#assignMechCore)
- [unassignMechCore](#unassignMechCore)
- [toVanilla](#toVanilla)

Note: There is no `setHpCores`/`setMoveCores` on BoardPawn. Use `getHpCores():setIntList(...)` / `setIntListResizingIfNeeded(...)` or `Pawn:SetHpCores()` / `SetMoveCores()`.

## getArmedWeaponId

- `int` `BoardPawn:getArmedWeaponId()`

Returns armed weapon id. See [[Constants | [Memhack] Constants]] `memhack.ARMED_WEAPON_ID_*`.

Example:

```lua
local mem = Game:GetPawn(0):GetMemhackObj()
LOG("Armed weapon id: " .. mem:getArmedWeaponId())
```

## setArmedWeaponId

- `void` `BoardPawn:setArmedWeaponId(value)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | int | `memhack.ARMED_WEAPON_ID_*` |

Writes armed weapon id. See [[Constants | [Memhack] Constants]] `memhack.ARMED_WEAPON_ID_*`.

## getPawnType

- `ItBString` `BoardPawn:getPawnType()`

Returns mech type as [[ItBString | [Memhack] ItBString]]. Use `getPawnTypeStr()` for Lua string.

## getPawnTypeStr

- `string` `BoardPawn:getPawnTypeStr()`

Returns the pawn type string as a Lua string.

Example:

```lua
LOG(Game:GetPawn(0):GetMemhackObj():getPawnTypeStr())
```

## setPawnType

- `void` `BoardPawn:setPawnType(str)`

| Argument name | Type | Description |
| --- | --- | --- |
| `str` | string or ItBString | Mech type id |

Sets mech type string.

## getPilot

- `Pilot or nil` `BoardPawn:getPilot()`

Returns the wrapped [[Pilot | [Memhack] Pilot]] struct for this pawn, or `nil` if the pointer is null.

Prefer `Pawn:GetPilot()` from [[Pawn Functions | [Memhack] Pawn Functions]].

Example:

```lua
local pawn = Game:GetPawn(0)
local pilot = pawn:GetPilot()
if pilot then
    LOG("Pilot: " .. pilot:getNameStr())
end
```

## getPilotPtr

- `int` `BoardPawn:getPilotPtr()`

Returns the raw pointer value at offset `0x980`. Prefer `getPilot()` unless you need the raw address.

## setPilotPtr

- `void` `BoardPawn:setPilotPtr(ptr)`

| Argument name | Type | Description |
| --- | --- | --- |
| `ptr` | int | Address of pilot memory |

Writes the pilot pointer field only. Does not duplicate or otherwise modify the pilot itself. Advanced use cases only.

## getMoveSpeed

- `int` `BoardPawn:getMoveSpeed()`

Raw memory move speed that can return negative values. Not clamped to >= 0 like the vanilla equivalent

Prefer `Pawn:GetRawMoveSpeed()`.

## setMoveSpeed

- `void` `BoardPawn:setMoveSpeed(value)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | int | Raw move speed |

Sets the move speed of the pawn. Allows negative values.

## getHpCores

- `CoreList` `BoardPawn:getHpCores()`

Returns Health [[CoreList | [Memhack] CoreList]] which can then be modified as needed.

Example:

```lua
local list = Game:GetPawn(0):GetMemhackObj():getHpCores():setIntAt(1, memhack.CORE_TYPE_NORMAL)
```

## getMoveCores

- `CoreList` `BoardPawn:getMoveCores()`

Returns Move [[CoreList | [Memhack] CoreList]] which can then be modified as needed.

Example:

```lua
local list = Game:GetPawn(0):GetMemhackObj():getMoveCores():setIntAt(1, memhack.CORE_TYPE_NORMAL)
```

## Reactor pool counts

Six auto generated int fields track how many cores of each type sit in the pawn's **assigned** vs **unassigned** pools for each core type. Used by `assignMechCore` / `unassignMechCore` and hangar core UI.

| Getter / setter pair | Offset field |
| --- | --- |
| `getCoresNormalUnassigned` / `setCoresNormalUnassigned` | `coresNormalUnassigned` |
| `getCoresNormalAssigned` / `setCoresNormalAssigned` | `coresNormalAssigned` |
| `getCoresSkillBonusUnassigned` / `setCoresSkillBonusUnassigned` | `coresSkillBonusUnassigned` |
| `getCoresSkillBonusAssigned` / `setCoresSkillBonusAssigned` | `coresSkillBonusAssigned` |
| `getCoresNormalUndoableUnassigned` / `setCoresNormalUndoableUnassigned` | `coresNormalUndoableUnassigned` |
| `getCoresNormalUndoableAssigned` / `setCoresNormalUndoableAssigned` | `coresNormalUndoableAssigned` |

Each getter returns `int`. Each setter takes `count` (`int`). Prefer moving cores with `assignMechCore` / `unassignMechCore` (or `Pawn:AssignMechCore` / `UnassignMechCore`) rather than hand editing counts.

Example:

```lua
local mem = Game:GetPawn(0):GetMemhackObj()
LOG("Unassigned normal cores: " .. mem:getCoresNormalUnassigned())
```

## assignMechCore

- `int` `BoardPawn:assignMechCore(coreType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `coreType` | int or nil | Optional `memhack.CORE_TYPE_*`. If omitted, uses `memhack.CORE_PULL_ORDER`. |

Moves one core from unassigned to assigned pool. Returns type moved, or `CORE_TYPE_NONE` on failure.

## unassignMechCore

- `int` `BoardPawn:unassignMechCore(coreType)`

Same optional `coreType` as assign. Moves one core assigned -> unassigned.

## toVanilla

- `Pawn or nil` `BoardPawn:toVanilla()`

Attempts to find vanilla `Pawn` userdata with the same address (scans `Board:GetPawns` then `Game:GetPawn(0..2)`). Returns nil if not found.

Example:

```lua
local mem = Game:GetPawn(0):GetMemhackObj()
local vPawn = mem:toVanilla()
```