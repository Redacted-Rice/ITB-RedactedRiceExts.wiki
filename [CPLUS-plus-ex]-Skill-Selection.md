# [CPLUS+] Skill Selection

Functions for selecting skills for pilots.

Modders generally are not expected to use these but they may be helpful for testing changes and your skills. None of these need to be called manually.

## Table of Contents

- [applySkillsToPilot](#applySkillsToPilot)
- [applySkillIdsToPilot](#applySkillIdsToPilot)
- [applySkillsToAllPilots](#applySkillsToAllPilots)
- [selectRandomSkill](#selectRandomSkill)
- [selectRandomSkills](#selectRandomSkills)

---

## applySkillsToPilot

- `void` `cplus_plus_ex:applySkillsToPilot(pilot, fireHooks)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilot` | Pilot | memhack Pilot struct |
| `fireHooks` | bool | If true, fires skillsSelected hook before applying skills (Default: false) |

Applies level up skills to a pilot. If the pilot already has assigned skills, those are loaded and applied. Otherwise, random skills are selected based on configuration and constraints, then applied.

Example:

```lua
-- Apply skills to pod reward pilot
local podPilot = Game:GetPodRewardPilot()
if podPilot then
    cplus_plus_ex:applySkillsToPilot(podPilot, true)
end
```

## applySkillIdsToPilot

- `void` `cplus_plus_ex:applySkillIdsToPilot(pilot, skillIds, fireHooks)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pilot` | Pilot | memhack Pilot struct |
| `skillIds` | table | Table with two skill IDs: `{skill1Id, skill2Id}` |
| `fireHooks` | bool | If true, fires skillsSelected hook before applying skills (Default: false) |

Applies specific skills to a pilot by ID. Use this to manually assign skills instead of random selection.

Example:

```lua
local pilot = Game:GetSquadPilots()[1]

-- Force override pilot skills
cplus_plus_ex:applySkillIdsToPilot(pilot, {"Move", "Grid"})
```

## applySkillsToAllPilots

- `void` `cplus_plus_ex:applySkillsToAllPilots()`

Applies skills to all available pilots (squad + storage). Pilots that already have skills assigned will be skipped. New pilots will have skills applied/assigned.

Fires `preAssigningLvlUpSkills` and `postAssigningLvlUpSkills` hooks if any new pilots are found. Also fires `skillsSelected` hooks for each new pilot.

Example:

```lua
-- Manually trigger skill application
cplus_plus_ex:applySkillsToAllPilots()
```

## selectRandomSkill

- `void` `cplus_plus_ex:selectRandomSkill(availableSkills, pilot, idx, selectedSkills)`

| Argument name | Type | Description |
| --- | --- | --- |
| `availableSkills` | table | Array like table of skills that can be chosen |
| `pilot` | Pilot | memhack Pilot struct |
| `idx` | int | Idx of skill to assign |
| `selectedSkills` | table | Array like table of already selected skills |

Selects a random level up skill for the index based on passed skills and configured constraints. Appends selected skill to `selectedSkills`.

Returns true if a skill was assigned, false otherwise. Selected skill will be appended to `selectedSkills`.

Example:

```lua
local allSkills = cplus_plus_ex:getEnabledSkillsSet()
local pilot = Game:GetSquadPilots()[1]
-- Force a specific skill for idx 1
local skills = {"Reactor"}
if cplus_plus_ex:selectRandomSkill(allSkills, pilot, 2, skills) then
   LOG("Selected second skill" .. skills[2])
end
```

## selectRandomSkills

- `void` `cplus_plus_ex:selectRandomSkills(availableSkills, pilot, count)`

| Argument name | Type | Description |
| --- | --- | --- |
| `availableSkills` | table | Array like table of skills that can be chosen |
| `pilot` | Pilot | memhack Pilot struct |
| `count` | int | Number of skills to assign to the pilot. Max currently supported is 2 |

Selects random level up skills based on count and configured constraints.

Returns an array like table of the skill IDs selected. 

Example:

```lua
local allSkills = cplus_plus_ex:getEnabledSkillsSet()
local pilot = Game:GetSquadPilots()[1]
local skills = cplus_plus_ex:selectRandomSkills(allSkills, pilot, 2)
LOG("Selected skill " .. skills[1] .. " and skill " .. skills[2])
```