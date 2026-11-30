# Memhack Pawn Functions

This page describes functions added to the `Pawn` (BoardPawn) class by memhack.

## Table of Contents

- [GetMemhackObj](#GetMemhackObj)
- [GetPilot](#GetPilot)
- [GetHpCores](#GetHpCores)
- [SetHpCores](#SetHpCores)
- [IsHpPowered](#IsHpPowered)
- [GetMoveCores](#GetMoveCores)
- [SetMoveCores](#SetMoveCores)
- [IsMovePowered](#IsMovePowered)
- [AssignMechCore](#AssignMechCore)
- [UnassignMechCore](#UnassignMechCore)
- [GetRawMoveSpeed](#GetRawMoveSpeed)
- [SetRawMoveSpeed](#SetRawMoveSpeed)
- [SetArmedWeaponId](#SetArmedWeaponId)
- [SetType](#SetType)

## GetMemhackObj

- `BoardPawn` `Pawn:GetMemhackObj()`

Returns the memhack [[BoardPawn | [Memhack] BoardPawn]] struct for this pawn userdata. Cached on the pawn and refreshed if the userdata address changes. Prefer the wrappers below unless you need the raw struct.

Example:

```lua
local boardPawn = Game:GetPawn(0):GetMemhackObj()
local pilot = boardPawn:getPilot()
```

## GetPilot

- `Pilot` `Pawn:GetPilot()`

Returns the Pilot struct for the pilot currently piloting this pawn. Returns `nil` if the pawn has no pilot.

Example:

```lua
local pawn = Game:GetPawn(0)
local pilot = pawn:GetPilot()

if pilot then
    LOG("Pawn is piloted by " .. pilot:getName())
    LOG("Pilot level: " .. pilot:getLevel())
else
    LOG("Pawn has no pilot")
end
```

## GetHpCores

- `table` `Pawn:GetHpCores()`

Returns a 1-indexed Lua list of `memhack.CORE_TYPE_*` values for the mech **Health** innate upgrade slots.

Example:

```lua
local cores = Game:GetPawn(0):GetHpCores()
LOG("Found " .. #cores .. " cores for HP!")
```

## SetHpCores

- `boolean` `Pawn:SetHpCores(values)`

| Argument name | Type | Description |
| --- | --- | --- |
| `values` | table | 1-indexed list of `memhack.CORE_TYPE_*` |

Writes the HP core list. May grow or shrink the underlying vector.

Example:

```lua
pawn:SetHpCores({ memhack.CORE_TYPE_SKILL_BONUS })
```

## IsHpPowered

- `boolean` `Pawn:IsHpPowered()`

`true` when every HP core slot is a powered core type (not `CORE_TYPE_NONE`). For multi-core upgrades, **all** slots must be powered.

## GetMoveCores

- `table` `Pawn:GetMoveCores()`

Same as `GetHpCores` but for the **Move** innate upgrade.

## SetMoveCores

- `boolean` `Pawn:SetMoveCores(values)`

Same as `SetHpCores` but for the **Move** innate upgrade.

## IsMovePowered

- `boolean` `Pawn:IsMovePowered()`

Same as `IsHpPowered` but for the **Move** innate upgrade.

## AssignMechCore

- `int` `Pawn:AssignMechCore(coreType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `coreType` | int or nil | Optional `memhack.CORE_TYPE_*`. If omitted, picks by `CORE_PULL_ORDER`. |

Moves one core from the pawn's unassigned pool to assigned. Returns the type moved, or `CORE_TYPE_NONE` on failure.

Wrapper for [[BoardPawn | [Memhack] BoardPawn]] `assignMechCore`.

## UnassignMechCore

- `int` `Pawn:UnassignMechCore(coreType)`

Moves one core from assigned back to unassigned. Optional `coreType` same as assign.

## GetRawMoveSpeed

- `number` `Pawn:GetRawMoveSpeed()`

Reads move speed directly from memory (can be negative). Vanilla `GetMoveSpeed()` clamps at 0. This does not clamp and is needed to read values < 0.

## SetRawMoveSpeed

- `void` `Pawn:SetRawMoveSpeed(moveSpeed)`

| Argument name | Type | Description |
| --- | --- | --- |
| `moveSpeed` | number | Raw move speed int |

Sets move speed directly in memory (can be negative).

## SetArmedWeaponId

- `void` `Pawn:SetArmedWeaponId(value)`

Sets armed weapon id at memhack offset (see [[Constants | [Memhack] Constants]] `ARMED_WEAPON_ID_*`).

Note: No getter defined here. Use the vanilla armed weapon APIs to read.

**Note:** Often only reliable when the pawn cannot move.

## SetType

- `void` `Pawn:SetType(pawnType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pawnType` | string | Mech type id string (`pawn:GetType()` style) |

Writes the underlying `ItBString` mech type. Use vanilla `GetType()` to read. This can be used to swap the pawn type under the hood to allow for changing parameters that normally are not changeable (e.g. Armored, IgnoreFire) by defining a second type that is identical except for the desired field and then swapping out the type of a specific pawn to enable/disable it