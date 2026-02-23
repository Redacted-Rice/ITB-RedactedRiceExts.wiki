# Skill Constraints

Functions for defining skill exclusions, inclusions, and custom constraint logic.

## Table of Contents

- [registerConstraintFunction](#registerConstraintFunction)
- [checkSkillConstraints](#checkSkillConstraints)
- [registerPilotSkillExclusions](#registerPilotSkillExclusions)
- [registerPilotSkillInclusions](#registerPilotSkillInclusions)
- [registerSkillExclusion](#registerSkillExclusion)

## registerConstraintFunction

- `void` `cplus_plus_ex:registerConstraintFunction(constraintFn)`

| Argument name | Type | Description |
| --- | --- | --- |
| `constraintFn` | function | Constraint function that returns true/false |

Registers a custom constraint function. Constraint functions are called during skill selection to determine if a candidate skill can be assigned to a pilot.

**Constraint function signature**:

```lua
function(pilot, selectedSkills, candidateSkillId)
    -- pilot: memhack Pilot struct
    -- selectedSkills: Array like table of skill IDs already selected for this pilot
    -- candidateSkillId: Skill ID being considered for assignment
    -- Return true to allow, false to block
    return boolean
end
```

Example:

```lua
-- Only allow powerful skill for slot 2
cplus_plus_ex:registerConstraintFunction(function(pilot, selectedSkills, candidateSkillId)
    if candidateSkillId == "StrongSkill" then
        return #selectedSkills > 1
    end
    return true
end)
```

## checkSkillConstraints

- `bool` `cplus_plus_ex:checkSkillConstraints(pilot, selectedSkills, candidateSkillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilot` | Pilot | memhack Pilot struct |
| `selectedSkills` | table | Array like table of skill IDs already selected for this pilot |
| `candidateSkillId` | string | Skill ID being considered |

Generally not expected to be used by mods.

Checks if a candidate skill can be assigned to a pilot based on all registered constraint functions. Returns true if all constraints pass, false if any constraint blocks the skill.

Example:

```lua
local pilot = Game:GetSquadPilots()[1]
local alreadySelected = {"Health"}

if cplus_plus_ex:checkSkillConstraints(pilot, alreadySelected, "Move") then
    LOG("Move skill is allowed for this pilot")
end
```

## registerPilotSkillExclusions

- `void` `cplus_plus_ex:registerPilotSkillExclusions(pilotId, skillIds)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilotId` | string | Pilot ID (e.g., "Pilot_Original") |
| `skillIds` | string or table | Single skill ID or array of skill IDs to exclude |

Prevents specific pilots from receiving certain skills. Automatically reads and loads vanilla's Blacklist field and registers them.

Example:

```lua
cplus_plus_ex:registerPilotSkillExclusions("Pilot_Rock", "MoreHealth")
cplus_plus_ex:registerPilotSkillExclusions("Pilot_Zoltan", {"MoreHealth", "FreeShields"})
```

## registerPilotSkillInclusions

- `void` `cplus_plus_ex:registerPilotSkillInclusions(pilotId, skillIds)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilotId` | string | Pilot ID |
| `skillIds` | string or table | Single skill ID or array of skill IDs to include |

Allows specific pilots to receive skills marked as `skillType = "inclusion"`.

Example:

```lua
cplus_plus_ex:registerPilotSkillInclusions("Pilot_Entborg", "Growth")
cplus_plus_ex:registerPilotSkillInclusions("Pilot_Entborg", {"Growth", "WalkingForest"})
```

## registerSkillExclusion

- `void` `cplus_plus_ex:registerSkillExclusion(skillId, excludedSkillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | First skill ID |
| `excludedSkillId` | string | Second skill ID |

Creates a bidirectional exclusion between two skills. Pilots cannot have both skills at the same time. First selected will take priority and prevent the other from being selected.

Example:

```lua
cplus_plus_ex:registerSkillExclusion("Health", "MoreHealth")
```