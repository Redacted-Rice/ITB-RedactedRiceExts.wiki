# Hooks

memhack provides hooks that fire when game state changes. These hooks automatically track state and only fire when values actually change.

## Table of Contents

- pilotChanged
- pilotLvlUpSkillChanged

## pilotChanged

| Argument name | Type | Description |
| --- | --- | --- |
| `pilot` | Pilot | The pilot struct that changed |
| `changes` | table | Map of field names to change tables with `old` and `new` values |

Fired when any tracked field of a Pilot struct changes. The `changes` table contains only the fields that changed, with each entry having `old` and `new` values.

Tracked fields: `name`, `xp`, `levelUpXp`, `level`, `skill`, `id`, `prevTimelines`

Example:

```lua
memhack:addPilotChangedHook(function(pilot, changes)
    if changes.level then
        LOG(pilot:getName() .. " changed level from " .. 
            changes.level.old .. " to " .. changes.level.new)
    end
    
    if changes.xp then
        LOG("XP changed from " .. changes.xp.old .. " to " .. changes.xp.new)
    end
end)
```

## pilotLvlUpSkillChanged

| Argument name | Type | Description |
| --- | --- | --- |
| `pilot` | Pilot | The pilot struct that owns this skill (may be nil if skill accessed directly) |
| `skill` | PilotLvlUpSkill | The skill struct that changed |
| `changes` | table | Map of field names to change tables with `old` and `new` values |

Fired when any tracked field of a PilotLvlUpSkill struct changes. The parent `pilot` is automatically included as the first argument for convenience. The `changes` table contains only the fields that changed.

Tracked fields: `id`, `shortName`, `fullName`, `description`, `healthBonus`, `coresBonus`, `gridBonus`, `moveBonus`, `saveVal`

Example:

```lua
memhack:addPilotLvlUpSkillChangedHook(function(pilot, skill, changes)
    if changes.id then
        local pilotName = pilot and pilot:getName() or "unknown"
        LOG(pilotName .. "'s skill changed from " .. 
            changes.id.old .. " to " .. changes.id.new)
    end
    
    if changes.healthBonus then
        LOG("Health bonus changed from " .. 
            changes.healthBonus.old .. " to " .. changes.healthBonus.new)
    end
end)
```

## Using Events

memhack hooks are also exposed as events through the `memhack.events` table, allowing you to use the event subscription pattern:

```lua
memhack.events.onPilotChanged:subscribe(function(pilot, changes)
    -- Handle pilot changes
end)

memhack.events.onPilotLvlUpSkillChanged:subscribe(function(pilot, skill, changes)
    -- Handle skill changes
end)
```
