# Memhack CoreList

`CoreList` is a memhack struct derived from [[Vector | [Memhack] Vector]] for `std::vector<int>` values storing `memhack.CORE_TYPE_*` entries. It has all of the basic Vector functions as well as the additional functions specifically for it.

**Note** Memhack Pawn exposes `hpCores` and `moveCores` as CoreList instances while the Vanilla Pawn APIs instead return Lua tables.

## Table of Contents

### Data Functions

These operate on the core list or static core values.

- [isCorePowered](#isCorePowered)
- [isCorePoweredAt](#isCorePoweredAt)
- [isFullyPowered](#isFullyPowered)
- [isPartiallyPowered](#isPartiallyPowered)

### Core type values

Used in each list index:

| Value | Description |
| --- | --- |
| `memhack.CORE_TYPE_NONE` (0) | Empty / unpowered slot |
| `memhack.CORE_TYPE_NORMAL` (1) | Standard core |
| `memhack.CORE_TYPE_SKILL_BONUS` (2) | Pilot skill bonus core |
| `memhack.CORE_TYPE_UNDOABLE` (3) | Undoable core when adding cores before they are locked to the mech |

## isCorePowered

- `boolean` `CoreList.isCorePowered(coreType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `coreType` | int | `memhack.CORE_TYPE_*` |

Static helper. Returns `true` when `coreType` is not nil and not `CORE_TYPE_NONE`.

Example:

```lua
if CoreList.isCorePowered(memhack.CORE_TYPE_NORMAL) then
    LOG("Powered core type")
end
```

## isCorePoweredAt

- `boolean` `CoreList:isCorePoweredAt(index)`

| Argument name | Type | Description |
| --- | --- | --- |
| `index` | number | 1-based index into the list |

Returns whether the core at `index` is a powered type or false if the index is out of range.

Example:

```lua
local hp = Game:GetPawn(0):GetMemhackObj():getHpCores()
if hp:isCorePoweredAt(1) then
    LOG("First HP core slot powered")
end
```

## isFullyPowered

- `boolean` `CoreList:isFullyPowered()`

Returns `true` when **every** slot in the list is powered (no `CORE_TYPE_NONE`). Empty size lists return `true`.

Example:

```lua
local hp = Game:GetPawn(0):GetMemhackObj():getHpCores()
if hp:isFullyPowered() then
    LOG("Health upgrade fully cored")
end
```

## isPartiallyPowered

- `boolean` `CoreList:isPartiallyPowered()`

Returns `true` when at least one slot is powered and at least one is unpowered/empty. Generally not an expected case but can be useful for things like overriding vanilla mech upgrade's hardcoded 1 core requirement check in Mech FORGE

Example:

```lua
local move = Game:GetPawn(0):GetMemhackObj():getMoveCores()
if move:isPartiallyPowered() then
    LOG("Move row partially cored")
end
```