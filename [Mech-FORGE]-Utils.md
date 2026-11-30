# MechFORGE Utils

Helper APIs exposed on `mech_forge` for mech type and innate upgrade power state. 

These are primarily intended for internal Mech FORGE use but may be useful in some situations.

## Table of Contents

- [isMechUpgradePowered](#isMechUpgradePowered)
- [getMechType](#getMechType)

## isMechUpgradePowered

- `boolean` `mech_forge:isMechUpgradePowered(pawn, slot)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pawn` | Pawn | Mech userdata |
| `slot` | string | `mech_forge.VANILLA_UPGRADES.HEALTH` or `mech_forge.VANILLA_UPGRADES.MOVE` |

Returns whether that innate row is **fully powered** on the pawn. Returns `false` for invalid `slot` or missing pawn.

Fully powered means every core position on the row is a non-`CORE_TYPE_NONE` value (see [[CoreList | [Memhack] CoreList]] `isFullyPowered()`).

Example:

```lua
if mech_forge:isMechUpgradePowered(Game:GetPawn(0), mech_forge.VANILLA_UPGRADES.HEALTH) then
    LOG("Health upgrade fully powered")
end
```

## getMechType

- `string or nil` `mech_forge:getMechType(pawn)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pawn` | Pawn | Mech userdata |

A simple, safe wrapper around `pawn:GetType()` that handles nil pawns.

Returns `pawn:GetType()` when valid. Otherwise `nil`.

Example:

```lua
local pawn = Game:GetPawn(0)
local mechType = mech_forge:getMechType(pawn)
if mechType and mech_forge:hasCustomMechUpgrade(mechType, mech_forge.VANILLA_UPGRADES.MOVE) then
    LOG("This mech has a custom move upgrade")
end
```