# Skill Configuration

Functions for configuring registered skills

## Table of Contents

- [setSkillConfig](#setSkillConfig)
- [enableSkill](#enableSkill)
- [disableSkill](#disableSkill)
- [resetToDefaults](#resetToDefaultsillConfig)
- [getAllowedReusability](#getAllowedReusabilityonfig)
- [getEnabledSkillsSet](#getEnabledSkillsSet)
- [saveConfiguration](#saveConfiguration)
- [loadConfiguration](#loadConfiguration)

---

## setSkillConfig

- `void` `cplus_plus_ex:setSkillConfig(skillId, config)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | The skill ID |
| `config` | table | Configuration options |

Updates configuration for a registered skill.

**Config table fields**:

| Field | Type | Description |
| --- | --- | --- |
| `enabled` | bool | Whether skill is available for selection |
| `weight` | float | Probability weight (must be >= 0) |
| `reusability` | int | See [Key Concept: Level Up Skill Reusubility](https://github.com/Redacted-Rice/ITB-RedactedRiceExts/wiki/%5BCPLUS-plus-ex%5D-Home#level-up-skill-reusability) |

Example:

```lua
cplus_plus_ex:setSkillConfig("Health", {
    weight = 2.0,  -- More likely to appear
    enabled = true
})

cplus_plus_ex:setSkillConfig("PowerfulSkill", {
    reusability = cplus_plus_ex.REUSABLILITY.PER_RUN,
    weight = 0.5
})
```

## enableSkill

- `void` `cplus_plus_ex:enableSkill(skillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | The skill ID to enable |

Enables a skill, making it available for selection.

Example:

```lua
cplus_plus_ex:enableSkill("Reactor")
```

## disableSkill

- `void` `cplus_plus_ex:disableSkill(skillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | The skill ID to disable |

Disables a skill, preventing it from being selected.

Example:

```lua
cplus_plus_ex:disableSkill("Grid")
```

## resetToDefaults

- `void` `cplus_plus_ex:resetToDefaults()`

Generally not expected to be used by mods.

Resets all skill configurations to registered defaults - i.e. the values they were registered with.

Example:

```lua
cplus_plus_ex:resetToDefaults()
```

## getAllowedReusability

- `table` `cplus_plus_ex:getAllowedReusability(skillId)`

| Argument name | Type | Description |
| --- | --- | --- |
| `skillId` | string | The skill ID |

Returns a map like table of allowed [reusability](https://github.com/Redacted-Rice/ITB-RedactedRiceExts/wiki/%5BCPLUS-plus-ex%5D-Home#level-up-skill-reusability) values for this skill. Skills cannot be made more permissive than their registered reusability.

Example:

```lua
local allowed = cplus_plus_ex:getAllowedReusability("Health")
if allowed[cplus_plus_ex.REUSABLILITY.REUSABLE] then
    LOG("Health can be set to REUSABLE")
end
```

## getEnabledSkillsSet

- `table` `cplus_plus_ex:getEnabledSkillsSet()`

Returns a map like table of enabled skill IDs (skillId -> true). This is useful for quickly checking if a skill is enabled.

Example:

```lua
local enabledSet = cplus_plus_ex:getEnabledSkillsSet()
if enabledSet["Health"] then
    LOG("Health skill is enabled")
end
```

## saveConfiguration

- `void` `cplus_plus_ex:saveConfiguration()`

Generally not expected to be used by mods.

Manually saves current configuration to profile. This is already called automatically after UI changes.

Example:

```lua
-- After programmatically changing configs
cplus_plus_ex:setSkillConfig("Health", {weight = 2.0})
cplus_plus_ex:saveConfiguration()
```

## loadConfiguration

- `void` `cplus_plus_ex:loadConfiguration()`

Generally not expected to be used by mods.

Manually loads configuration from profile. Called automatically on game start. Merges saved configuration with current defaults to preserve settings for existing skills while keeping defaults for newly registered skills.

Example:

```lua
-- Manually reload configuration
cplus_plus_ex:loadConfiguration()
```
