# Mech FORGE Events and Hooks

Mech FORGE fires events when innate Health or Move core lists change on squad mechs. Use these to react globally - upgrade related setters/unsetters should generally use the `onPowered`/`onUnpowered`/`onPowerChanged` registration values (see [[Registration | [Mech FORGE] Registration]]).

## MechFORGE implemented Events/Hooks

- [mechUpgradeCoreChanged](#mechUpgradeCoreChanged)
- [mechUpgradePowered](#mechUpgradePowered)
- [mechUpgradeUnpowered](#mechUpgradeUnpowered)

## Events vs Hooks

Each trigger can be used as an event or a hook:

1. **Event Object** - `mech_forge.events.on<EventName>:subscribe(callback, priority?)` - [ModLoader Event](https://github.com/itb-community/ITB-ModLoader/wiki/Event-system) subscription. Not cleared on mod reload, generally registered in init or dynamically registered and unregistered as needed.
2. **Hook Function** - `mech_forge:add<EventName>Hook(callback, priority?)` - Cleared each time mods are loaded, generally registered on loading.

## Priorities

Lower priority values run first (same model as [[Events and Hooks | [memhack] Events and Hooks]]).

| Constant | Value | Role |
| --- | --- | --- |
| `mech_forge.hooks.INTERNAL_PRIORITY` | `0` | Mech FORGE internally used priority for vanilla stat compensation and optional config registered callbacks |
| `mech_forge.hooks.DEFAULT_PRIORITY` | `100` | Default when `priority` is omitted |

Optional priority on subscribe / addHook:

```lua
mech_forge:addMechUpgradePoweredHook(function(slot, pawn, pawnId, mechType, newList)
    -- ...
end, 50)
```

Use a priority **greater than** `INTERNAL_PRIORITY` if you need to run after vanilla compensation and registration callbacks on the same event.

# Mech FORGE Triggers

## mechUpgradeCoreChanged

**Event:** `mech_forge.events.onMechUpgradeCoreChanged:subscribe(callback)`  
**Hook:** `mech_forge:addMechUpgradeCoreChangedHook(callback)`

Fired when the core list for the Health or Move innate upgrade changes on a tracked squad pawn (player powers/unpowers, sync, or multicore reconcile).

### Event Arguments

| Argument name | Type | Description |
| --- | --- | --- |
| `slot` | string | `mech_forge.VANILLA_UPGRADES.HEALTH` or `.MOVE` |
| `vPawn` | Pawn | Vanilla Pawn userdata object |
| `pawnId` | number | Squad index `0`-`2` |
| `mechType` | string | `pawn:GetType()` |
| `oldList` | table | Previous `memhack.CORE_TYPE_*` list |
| `newList` | table | New list |

If the mech type has a registered config, Mech FORGE also invokes `onCoreChanged` from that config at `INTERNAL_PRIORITY`.

### Using the Event

```lua
mech_forge.events.onMechUpgradeCoreChanged:subscribe(function(slot, vPawn, pawnId, mechType, oldList, newList)
    LOG(mechType .. " " .. slot .. " cores changed")
end)
```

## mechUpgradePowered

**Event:** `mech_forge.events.onMechUpgradePowered:subscribe(callback)`  
**Hook:** `mech_forge:addMechUpgradePoweredHook(callback)`

Fired when a slot transitions from **not** fully powered to **fully** powered.

### Event Arguments

| Argument name | Type | Description |
| --- | --- | --- |
| `slot` | string | `VANILLA_UPGRADES.HEALTH` or `.MOVE` |
| `vPawn` | Pawn | Vanilla Pawn userdata object |
| `pawnId` | number | `0`-`2` |
| `mechType` | string | Mech type id |
| `newList` | table | Core list after the change |

**Internal handling** (same event, priority `0`): if a custom upgrade config exists for `mechType` + `slot`, Mech FORGE runs vanilla HP/move compensation, then optional `onPowered` on that config.

### Using the Event

```lua
mech_forge:addMechUpgradePoweredHook(function(slot, vPawn, pawnId, mechType, newList)
    LOG(mechType .. " " .. slot .. " powered")
end, 100)
```

## mechUpgradeUnpowered

**Event:** `mech_forge.events.onMechUpgradeUnpowered:subscribe(callback)`  
**Hook:** `mech_forge:addMechUpgradeUnpoweredHook(callback)`

Fired when a slot transitions from fully powered to not fully powered.

### Event Arguments

| Argument name | Type | Description |
| --- | --- | --- |
| `slot` | string | `VANILLA_UPGRADES.HEALTH` or `.MOVE` |
| `vPawn` | Pawn | Vanilla Pawn userdata object |
| `pawnId` | number | `0`-`2` |
| `mechType` | string | Mech type id |
| `oldList` | table | Core list before the change |

**Internal handling** (same event, priority `0`): if a custom upgrade config exists for `mechType` + `slot`, Mech FORGE runs vanilla HP/move compensation reversion, then optional `onUnpowered` on that config.

### Using the Event

```lua
mech_forge.events.onMechUpgradeUnpowered:subscribe(function(slot, vPawn, pawnId, mechType, oldList)
    LOG(mechType .. " " .. slot .. " unpowered")
end)
```