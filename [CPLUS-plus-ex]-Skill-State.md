# Skill State

Functions for checking skill states during gameplay.

Make sure you are familiar with the [Key Concepts: Skill States](https://github.com/Redacted-Rice/ITB-RedactedRiceExts/wiki/%5BCPLUS-plus-ex%5D-Home#skill-states)

## Table of Contents

- [isSkillEnabled](#isSkillEnabled)
- [isSkillInRun](#isSkillEnabled)
- [isSkillActive](#isSkillEnabled)
- [isSkillOnPawn](#isSkillEnabled)
- [isSkillOnPilot](#isSkillEnabled)
- [isSkillOnPilots](#isSkillEnabled)
- [getPilotsWithSkill](#isSkillEnabled)
- [getMechsWithSkill](#isSkillEnabled)
- [getSkillsEnabled](#isSkillEnabled)
- [getSkillsInRun](#isSkillEnabled)
- [getSkillsActive](#isSkillEnabled)
- [hasPilotEarnedSkillIndex](#isSkillEnabled)
- [getPilotEarnedSkillIndexes](#isSkillEnabled)

## isSkillEnabled

- `bool` `cplus_plus_ex:isSkillEnabled(skillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to check |

Returns true if the skill is enabled in configuration and, as such, can be selected for pilots

Example:

```lua
if cplus_plus_ex:isSkillEnabled("Health") then
    LOG("Health skill is available")
end
```

## isSkillInRun

- `bool` `cplus_plus_ex:isSkillInRun(skillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to check |

Returns true if the skill has been earned by at least one pilot in the run (in storage or piloting mechs).

Example:

```lua
if cplus_plus_ex:isSkillInRun("Reactor") then
    LOG("At least one pilot has Reactor this run")
end
```

## isSkillActive

- `bool` `cplus_plus_ex:isSkillActive(skillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to check |

Returns true if the skill has been earned by at least one of the pilots currently piloting a mech.

Example:

```lua
if cplus_plus_ex:isSkillActive("Grid") then
    LOG("Grid skill is currently active on a mech")
end
```

## isSkillOnPawn

- `bool` `cplus_plus_ex:isSkillOnPawn(skillId, pawn, checkEarned)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to check |
| `pawn` | Pawn | Pawn object |
| `checkEarned` | bool | If true, only returns true if pilot has earned the skill (Default: true) |

Returns true if the pawn's pilot has the specified skill.

Example:

```lua
local pawn = Board:GetPawn(0)
if cplus_plus_ex:isSkillOnPawn("Health", pawn) then
    LOG("This pawn's pilot has Health skill")
end

-- Check if they have it at all, regardless of level
if cplus_plus_ex:isSkillOnPawn("Move", pawn, false) then
    LOG("Pilot has Move (may not be earned yet)")
end
```

## isSkillOnPilot

- `bool` `cplus_plus_ex:isSkillOnPilot(skillId, pilot, checkEarned)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to check |
| `pilot` | Pilot | memhack Pilot struct |
| `checkEarned` | bool | If true, only returns true if pilot has earned the skill (Default: true) |

Returns true if the pilot has the specified skill.

Example:

```lua
local pawn = Board:GetPawn(0)
local pilot = pawn:GetPilot()

if cplus_plus_ex:isSkillOnPilot("Reactor", pilot) then
    LOG(pilot:getNameStr() .. " has Reactor")
end
```

## isSkillOnPilots

- `bool` `cplus_plus_ex:isSkillOnPilots(skillId, pilots, checkEarned)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to check |
| `pilots` | table | Array of memhack Pilot structs to check for skill in (Default: nil - all pilots) |
| `checkEarned` | bool | If true, only returns true if at least one pilot has earned the skill (Default: true) |

Returns true if ANY of the pilots has the specified skill.

Example:

```lua
-- Check all available pilots
if cplus_plus_ex:isSkillOnPilots("Grid") then
    LOG("At least one available pilot has Grid")
end

-- Check specific pilots
local squadPilots = Game:GetSquadPilots()
if cplus_plus_ex:isSkillOnPilots("Move", squadPilots) then
    LOG("At least one squad pilot has Move")
end
```

## getPilotsWithSkill

- `table` `cplus_plus_ex:getPilotsWithSkill(skillId, pilots, checkEarned)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to search for |
| `pilots` | table | Array of memhack Pilot structs (Default: nil - all pilots) |
| `checkEarned` | bool | If true, only includes earned skills (Default: true) |

Returns an array of pilots that have the specified skill.

**Returns**: Array of `{pilot, skillIndices}` where:
- `pilot` - memhack Pilot struct
- `skillIndices` - Array of skill slot numbers: `{1}`, `{2}`, or `{1, 2}` if pilot has the skill in both slots

Example:

```lua
local pilotsWithHealth = cplus_plus_ex:getPilotsWithSkill("Health")
for _, data in ipairs(pilotsWithHealth) do
    local slots = table.concat(data.skillIndices, ", ")
    LOG(data.pilot:getNameStr() .. " has Health in slot(s): " .. slots)
end

-- Check only squad pilots
local squadPilots = Game:GetSquadPilots()
local pilotsWithMove = cplus_plus_ex:getPilotsWithSkill("Move", squadPilots)
```

## getMechsWithSkill

- `table` `cplus_plus_ex:getMechsWithSkill(skillId, checkEarned)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | Skill ID to search for |
| `checkEarned` | bool | If true, only includes earned skills (Default: true) |

Returns an array of mechs (squad pawns 0-2) whose pilots have the specified skill.

**Returns**: Array of `{pawnId, pilot, skillIndices}` where:
- `pawnId` - Pawn ID (0-2)
- `pilot` - memhack Pilot struct
- `skillIndices` - Array of skill slot numbers

Example:

```lua
local mechsWithMove = cplus_plus_ex:getMechsWithSkill("Move")
for _, data in ipairs(mechsWithMove) do
    LOG("Mech " .. data.pawnId .. ": " .. data.pilot:getNameStr() .. " has Move")
end
```

## getSkillsEnabled

- `table` `cplus_plus_ex:getSkillsEnabled()`

Returns a set like table of all enabled skills.

**Returns**: `{skillId = true, ...}`

Example:

```lua
local enabledSkills = cplus_plus_ex:getSkillsEnabled()
for skillId in pairs(enabledSkills) do
    LOG("Enabled: " .. skillId)
end
```

## getSkillsInRun

- `table` `cplus_plus_ex:getSkillsInRun()`

Returns a table mapping skill IDs to pilot data for all skills in the current run.

**Returns**: `{skillId = [{pilot, skillIndices}, ...], ...}`

Example:

```lua
local inRunSkills = cplus_plus_ex:getSkillsInRun()
for skillId, pilotDataArray in pairs(inRunSkills) do
    LOG("Skill " .. skillId .. " is on " .. #pilotDataArray .. " pilot(s)")
    for _, data in ipairs(pilotDataArray) do
        LOG("  " .. data.pilot:getNameStr())
    end
end
```

## getSkillsActive

- `table` `cplus_plus_ex:getSkillsActive()`

Returns a table mapping skill IDs to mech data for all currently active skills.

**Returns**: `{skillId = [{pawnId, pilot, skillIndices}, ...], ...}`

Example:

```lua
local activeSkills = cplus_plus_ex:getSkillsActive()
for skillId, mechDataArray in pairs(activeSkills) do
    LOG("Active skill: " .. skillId)
    for _, data in ipairs(mechDataArray) do
        LOG("  Mech " .. data.pawnId .. ": " .. data.pilot:getNameStr())
    end
end
```