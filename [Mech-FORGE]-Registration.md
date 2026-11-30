# Mech Upgrade Registration

API for registering custom innate mech upgrades (Health / Move slots) with Mech FORGE.

See [[Mech FORGE Home | [Mech FORGE] Home]] for slots, `coreSlots`, and vanilla reversal. See [[Events and Hooks | [Mech FORGE] Events and Hooks]] for global hooks vs registration callbacks.

## Table of Contents

- [getCustomMechUpgradeConfigs](#getCustomMechUpgradeConfigs)
- [getCustomMechUpgradeConfig](#getCustomMechUpgradeConfig)
- [hasCustomMechUpgrades](#hasCustomMechUpgrades)
- [hasCustomMechUpgrade](#hasCustomMechUpgrade)
- [listMechsWithCustomUpgrades](#listMechsWithCustomUpgrades)
- [registerMechUpgrade](#registerMechUpgrade)

## getCustomMechUpgradeConfigs

- `table or nil` `mech_forge:getCustomMechUpgradeConfigs(mechType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `mechType` | string | Mech type id |

Returns a table keyed by slot (`health` / `move`) whose values are the stored config tables (`label`, `tooltip`, `coreSlots`, callbacks), or `nil` if no custom upgrades exist for this type.

Example:

```lua
local configs = mech_forge:getCustomMechUpgradeConfigs("MyMech")
if configs and configs[mech_forge.VANILLA_UPGRADES.HEALTH] then
    LOG("Custom health upgrade registered")
end
```

## getCustomMechUpgradeConfig

- `table or nil` `mech_forge:getCustomMechUpgradeConfig(mechType, slot)`

| Argument name | Type | Description |
| --- | --- | --- |
| `mechType` | string | Mech type id |
| `slot` | string | `VANILLA_UPGRADES.HEALTH` or `.MOVE` |

Returns the config for one slot, or `nil` if none.

Example:

```lua
local cfg = mech_forge:getCustomMechUpgradeConfig(pawn:GetType(), mech_forge.VANILLA_UPGRADES.MOVE)
if cfg then
    LOG("coreSlots=" .. tostring(cfg.coreSlots))
end
```

## hasCustomMechUpgrades

- `boolean` `mech_forge:hasCustomMechUpgrades(mechType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `mechType` | string | Mech type id |

Returns `true` if any slot has a custom upgrade for this mech type.

Example:

```lua
if mech_forge:hasCustomMechUpgrades("MyMech") then
    LOG("Mech has at least one custom innate upgrade")
end
```

## hasCustomMechUpgrade

- `boolean` `mech_forge:hasCustomMechUpgrade(mechType, slot)`

| Argument name | Type | Description |
| --- | --- | --- |
| `mechType` | string | Mech type id |
| `slot` | string | `VANILLA_UPGRADES.HEALTH` or `.MOVE` |

Returns `true` if the specific slot has a custom upgrade.

Example:

```lua
if mech_forge:hasCustomMechUpgrade("MyMech", mech_forge.VANILLA_UPGRADES.HEALTH) then
    LOG("Custom health upgrade")
end
```

## listMechsWithCustomUpgrades

- `table` `mech_forge:listMechsWithCustomUpgrades()`

Returns an array of mech type strings that have at least one registered custom upgrade (order not guaranteed).

Example:

```lua
for _, mechType in ipairs(mech_forge:listMechsWithCustomUpgrades()) do
    LOG("Mech type has custom upgrade(s): " .. mechType)
end
```

## registerMechUpgrade

- `boolean` `mech_forge:registerMechUpgrade(mechType, slot, config)`

| Argument name | Type | Description |
| --- | --- | --- |
| `mechType` | string | Mech type id (same as `pawn:GetType()`) to set upgrades for |
| `slot` | string | Slot to overwrite with custom upgrade. `mech_forge.VANILLA_UPGRADES.HEALTH` or `mech_forge.VANILLA_UPGRADES.MOVE` |
| `config` | table | Upgrade configuration table (details below) |

**When to call**: Register in your mod's `init()` function (not `load()`), after MechFORGE is available.

Registers a custom upgrade for one mech type and one innate slot. Overwrites any previous registration for the same `mechType` + `slot` (logs a warning).

Any successful registration triggers automatic compensation for vanilla +2 HP / +1 move when the slot is fully powered, even if you omit all callbacks. See [[Mech FORGE Home | [Mech FORGE] Home#vanilla-stat-suppression]]. 

**`config` table fields** currently supported:

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `label` | yes | string or function | Non-empty string, localization/text id, or `function(pawn)` returning display name/title for the upgrade |
| `tooltip` | no | string or function | Hover text. Non-empty string/id or `function(pawn)`. If omitted, Mech FORGE uses a generic custom upgrade message |
| `coreSlots` | no | int | Cores needed to power the upgrade. Default `1`. Must be a non-negative integer |
| `onPowered` | no | function | Fires when the upgrade becomes fully powered. Should be paired with `onUnpowered` (both set or both omitted) |
| `onUnpowered` | no | function | Fires when the upgrade is no longer powered. Should be paired with `onPowered` |
| `onCoreChanged` | no | function | Fires on any core list change on this slot for this mech type (e.g. changes from a normal core to a skill bonus core) |

`label` and `tooltip` strings are resolved with `GetText` when displayed. Functions receive the pawn userdata and should return a string (or text id) to resolve.

Callback signatures for functions args for API:

| Callback | Arguments |
| --- | --- |
| `onPowered` | `slot`, `pawn`, `pawnId`, `mechType`, `newList` |
| `onUnpowered` | `slot`, `pawn`, `pawnId`, `mechType`, `oldList` |
| `onCoreChanged` | `slot`, `pawn`, `pawnId`, `mechType`, `oldList`, `newList` |

`oldList` / `newList` are 1-indexed Lua tables of `memhack.CORE_TYPE_*` values. List length matches core count / `coreSlots`. Fully powered means every entry is non-`CORE_TYPE_NONE` (see `Pawn:IsHpPowered()` / `IsMovePowered()`).

Returns `false` and logs on validation failure; `true` on success.

Example (all optional fields):

```lua
mech_forge:registerMechUpgrade("MyMech", mech_forge.VANILLA_UPGRADES.MOVE, {
    label = "Armored",
    -- These support functions if desired or can just be a plain string or a string key
    tooltip = function(pawn) return "Tooltip for pawn " .. tostring(pawn:GetId()) end,
    coreSlots = 2,
    onPowered = function(slot, pawn, pawnId, mechType, newList)
        LOG("Move upgrade powered on " .. mechType)
    end,
    onUnpowered = function(slot, pawn, pawnId, mechType, oldList)
        LOG("Move upgrade unpowered")
    end,
})
```
