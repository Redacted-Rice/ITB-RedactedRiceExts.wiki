# Skill Registration

API for registering custom level up skills with CPLUS+ Ex.

## Table of Contents

- [registerSkill](#registerSkill)
- [registerPilotSkillExclusions](#registerPilotSkillExclusions)
- [registerPilotSkillInclusions](#registerPilotSkillInclusionsrSkill)
- [registerSkillExclusion](#registerSkillExclusion)

## registerSkill

- `void` `cplus_plus_ex:registerSkill(category, idOrTable, shortName, fullName, description, bonuses, skillType, saveVal, reusability, weight)`

| Argument name | Type | Description |
| --- | --- | --- |
| `category` | string | Category for UI grouping (e.g., "Vanilla", "RedactedRice", "Movement", etc.) |
| `idOrTable` | string or table | Skill ID or table containing all skill properties |
| `shortName` | string | Localization key for short name (required) |
| `fullName` | string | Localization key for full name (required) |
| `description` | string | Localization key for description (required) |
| `bonuses` | table | Table of stat bonuses (optional, default: all 0s) |
| `skillType` | string | Skill type: "default" or "inclusion" (optional, default: "default") |
| `saveVal` | int | Save value 0-13 or -1 for auto (optional, default: -1) |
| `reusability` | int | Reusability constant (optional, default: PER_PILOT) |
| `weight` | float | Default probability weight (optional, default: 1.0) |

Registers a new level up skill. Can be called with either individual parameters or a single table. If using a single table, the same parameters are allowed, expected, and optional just as a table instead of individual args.

**Bonuses table format**:

| Field | Type | Description |
| --- | --- | --- |
| `health` | int | Additional health points |
| `move` | int | Additional movement squares |
| `grid` | int | Additional grid defense percentage |
| `cores` | int | Additional reactor cores |

**Reusability constants**:

```lua
cplus_plus_ex.REUSABLILITY.REUSABLE   -- 1: Can assign multiple times to same pilot
cplus_plus_ex.REUSABLILITY.PER_PILOT  -- 2: Once per pilot (vanilla default)
cplus_plus_ex.REUSABLILITY.PER_RUN    -- 3: Once per run across all pilots
```

**SaveVal notes**:
- Use `-1` for automatic assignment (recommended)
- Vanilla skills use 0-13
- Other values are converted to 0 or 13 by vanilla save game behavio, whichever is closer

**When to call**: Register skills in your mod's `init()` function, before `onModsFirstLoaded`.

Example:

```lua
-- Using table format
cplus_plus_ex:registerSkill("Custom", {
    id = "MySkill",
    shortName = "My_Skill_Short",
    fullName = "My_Skill_Name",
    description = "My_Skill_Desc",
    bonuses = {health = 2, move = 1},
    saveVal = -1,
    reusability = cplus_plus_ex.REUSABLILITY.PER_PILOT,
    weight = 1.0
})
```

## registerPilotSkillExclusions

- `void` `cplus_plus_ex:registerPilotSkillExclusions(pilotId, skillIds)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilotId` | string | Pilot ID (e.g., "Pilot_Original") |
| `skillIds` | string or table | Single skill ID or array of skill IDs to exclude |

Prevents specific pilots from receiving certain skills. This is compatible with vanilla's Blacklist system.

**Note**: CPLUS+ automatically reads vanilla pilot Blacklist fields, so you don't need to manually register those exclusions.

Example:

```lua
-- Single skill exclusion
cplus_plus_ex:registerPilotSkillExclusions("Pilot_Zoltan", "Health")

-- Multiple skill exclusions
cplus_plus_ex:registerPilotSkillExclusions("Pilot_Rock", {"Health", "Move"})
```

## registerPilotSkillInclusions

- `void` `cplus_plus_ex:registerPilotSkillInclusions(pilotId, skillIds)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilotId` | string | Pilot ID |
| `skillIds` | string or table | Single skill ID or array of skill IDs to include |

Allows specific pilots to receive skills marked as `skillType = "inclusion"`. Use this for skills that should only be available to certain pilots.

Example:

```lua
-- Allow only specific pilots to get elite skill
cplus_plus_ex:registerPilotSkillInclusions("Pilot_Zoltan", "EliteSkill")
cplus_plus_ex:registerPilotSkillInclusions("Pilot_Youth", "EliteSkill")

-- Multiple inclusions
cplus_plus_ex:registerPilotSkillInclusions("Pilot_Leader", {"EliteSkill", "CommandSkill"})
```

## registerSkillExclusion

- `void` `cplus_plus_ex:registerSkillExclusion(skillId, excludedSkillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | First skill ID |
| `excludedSkillId` | string | Second skill ID |

Creates a bidirectional exclusion between two skills. Pilots cannot have both skills at the same time.

Example:

```lua
-- Prevent redundant bonuses
cplus_plus_ex:registerSkillExclusion("HealthPlus", "Health")
cplus_plus_ex:registerSkillExclusion("MovePlus", "Move")

-- Prevent thematically conflicting skills
cplus_plus_ex:registerSkillExclusion("Aggressive", "Defensive")
```
