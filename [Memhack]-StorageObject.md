# Memhack StorageObject

The Memhack StorageObject struct represents an item in the game's storage system. Each object can be either a [[Pilot | [memhack] Pilot]] or a Skill.

It has the standard [[memhack base struct]] functions/fields.

**Note**: Setters for skill and pilot pointers are not supported. These are smart pointers with additional data that needs to be managed, so they are read-only.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| skill | pointer (untyped) | 0x114 | Pointer to a Skill object (currently untyped) |
| pilot | pointer ([[Pilot &#124; [memhack] Pilot]]) | 0x11C | Pointer to a Pilot object |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getSkillPtr](#getSkillPtr)
- [getPilot](#getPilot)
- [getPilotPtr](#getPilotPtr)
- [isPilot](#isPilot)
- [isSkill](#isSkill)
- [isType](#isType)
- [getType](#getType)

### Constants

- [TYPE_PILOT](#TYPE_PILOT)
- [TYPE_SKILL](#TYPE_SKILL)

## Other Functions

No setters are defined for skill/pilot because they are smart double pointers they need a bit more logic to set both and I currently don't really see a reason to set them.

## getSkillPtr

- `int` `StorageObject:getSkillPtr()`

Returns the raw pointer to the skill object. Returns 0 if this storage object is not a skill.

Example:

```lua
local item = storage:getAt(1)
local skillPtr = item:getSkillPtr()
if skillPtr ~= 0 then
    LOG(string.format("Skill pointer: 0x%X", skillPtr))
end
```

## getPilot

- `Pilot` `StorageObject:getPilot()`

Returns the Pilot struct if this storage object contains a pilot. Returns nil or an invalid pilot if this is not a pilot.

Example:

```lua
local item = storage:getAt(1)
if item:isPilot() then
    local pilot = item:getPilot()
    LOG("Pilot name: " .. pilot:getName())
end
```

## getPilotPtr

- `int` `StorageObject:getPilotPtr()`

Returns the raw pointer to the pilot object. Returns 0 if this storage object is not a pilot.

Example:

```lua
local pilotPtr = item:getPilotPtr()
if pilotPtr ~= 0 then
    LOG(string.format("Pilot pointer: 0x%X", pilotPtr))
end
```

## isPilot

- `boolean` `StorageObject:isPilot()`

Returns true if this storage object contains a pilot (pilot pointer is non-zero).

Example:

```lua
local item = storage:getAt(1)
if item:isPilot() then
    LOG("This is a pilot")
end
```

## isSkill

- `boolean` `StorageObject:isSkill()`

Returns true if this storage object contains a skill (skill pointer is non-zero).

Example:

```lua
local item = storage:getAt(1)
if item:isSkill() then
    LOG("This is a skill")
end
```

## isType

- `boolean` `StorageObject:isType(objType)`

| Argument name | Type | Description |
| --- | --- | --- |
| `objType` | string | Type to check: "Pilot" or "Skill" |

Returns true if this storage object is of the specified type.

Example:

```lua
if item:isType(memhack.structs.StorageObject.TYPE_PILOT) then
    LOG("This is a pilot")
end
```

## getType

- `string` `StorageObject:getType()`

Returns the type of this storage object: "Pilot", "Skill", or "Unknown".

Example:

```lua
local itemType = item:getType()
LOG("Item type: " .. itemType)
```

## TYPE_PILOT

- `string` = "Pilot"

Constant representing the pilot type for use with `isType()` and comparisons with `getType()`.

## TYPE_SKILL

- `string` = "Skill"

Constant representing the skill type for use with `isType()` and comparisons with `getType()`.