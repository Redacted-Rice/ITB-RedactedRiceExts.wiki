# Quick Start Guide: Custom Mech Upgrades

Short path to a working custom Health or Move innate upgrade. Register in `init()`, not `load()`.

For full API detail see [[Registration | [Mech FORGE] Registration]]. For hook shapes see [[Events and Hooks | [Mech FORGE] Events and Hooks]].

**Note**: Mech FORGE must detect and adjust for vanilla logic. This means there will often be a flicker for a frame or two due to it detecting and adjusting for the vanilla behavior when powering and unpowering cores. This unfortunately is unavoidable due to the logic being vanilla hardcoded.

# Table of Contents

- [Registering your upgrade](#Registering-your-upgrade)
- [Adding callbacks](#Adding-callbacks)
- [Custom ToolTips](#Custom-ToolTips)
- [Multi-Core Upgrade](#Multi-Core-Upgrades)
- [Testing your upgrade](#Testing-your-upgrade)
- [Examples](#Examples)

# Registering your upgrade

Add dependencies `redactedrice_memhack` and `redactedrice_mech_forge` in your mod metadata.

Minimal registration:

```lua
function mod:init()
    mech_forge:registerMechUpgrade("MyCustomMech", mech_forge.VANILLA_UPGRADES.MOVE, {
        label = "Armored Plating",
    })
end
```

`mechType` must match `pawn:GetType()` for that mech definition.

And that's it! The vanilla stat boost will be compensated for automatically and your new text will apply.

However, you probably also want to add a custom effect too...

# Adding callbacks

`onPowered` and `onUnpowered` are optional as a pair (both or both omitted). `onCoreChanged` is optional on its own.

```lua
mech_forge:registerMechUpgrade("MyCustomMech", mech_forge.VANILLA_UPGRADES.HEALTH, {
    label = "Reinforced Hull",
    onPowered = function(slot, pawn, pawnId, mechType, newList) LOG("Effect is Powered") end,
    onUnpowered = function(slot, pawn, pawnId, mechType, oldList) LOG("Effect no longer powered")  end,
})
```

It is generally expectated that custom effects will use these but if needed for whatever reason, you can omit them and tie into the events instead. There is one for each of the 3 optional functions in the registration.

```lua
mech_forge:addMechUpgradePoweredHook(function(slot, pawn, pawnId, mechType, newList)
    -- ...
end)
```

# Custom ToolTips

Additionally, Mech FORGE adds a tooltip to the upgrade slots so you can provide more details. If omitted, it will use a default, generic description saying the vanilla upgrade is replaced. Again you generally want to do this but do not have to.

Note: You can use a function for tooltip (and title even) if you want the text displayed to be dynamic

```lua
mech_forge:registerMechUpgrade("MyCustomMech", mech_forge.VANILLA_UPGRADES.HEALTH, {
    label = "Reinforced Hull",
    tooltip = "MyMech_HealthUpgrade_Tooltip",
    onPowered = function(slot, pawn, pawnId, mechType, newList) LOG("Effect is Powered") end,
    onUnpowered = function(slot, pawn, pawnId, mechType, oldList) LOG("Effect no longer powered")  end,
})
```

# Multi-Core Upgrades

Mech FORGE also allows multi-core upgrades. Up to 4 has been tested. This is a simple for you as passing `coreSlots = x`. Mech FORGE does all the handling behind the scenes to make sure the cores are available and correctly assigned or that the upgrade cannot be powered if there are not enough cores.

Note: You likely will still see some flickering if trying to power an upgrade and you don't have enough cores. This is a Mech FORGE limitation of how it has to first detect and correct vanilla's 1 core only hardcoded checks.

```lua
mech_forge:registerMechUpgrade("MyCustomMech", mech_forge.VANILLA_UPGRADES.HEALTH, {
    label = "Reinforced Hull",
    coreSlots = 1,
    onPowered = function(slot, pawn, pawnId, mechType, newList) LOG("Effect is Powered") end,
    onUnpowered = function(slot, pawn, pawnId, mechType, oldList) LOG("Effect no longer powered")  end,
})
```

# Testing your upgrade

1. Enable Mech FORGE and your squad mod in Mod Content.
2. Start a run and open the between mission upgrade screen.
3. Select the mech you registered and hover Health/Move for tooltips.
4. Install/remove cores and confirm stats and logs.

# Examples

The [Redacted Rice Star Wars Empire mod](https://github.com/Redacted-Rice/ITB-RedactedRiceMods/tree/main/RedactedRiceMods/mods/Squads/mods/StarWars) fully replaces all 3 mechs' upgrades for a total of 6 custom ones. You can use this as an example of how to use it as well.