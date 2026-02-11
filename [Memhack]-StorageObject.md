# Memhack StorageObject

The Memhack StorageObject struct represents an item in the game's storage system. Each object can be either a [[Pilot | [memhack] Pilot]] or a Skill.

It has the standard [[memhack base struct]] functions/fields.

**Note**: Setters for skill and pilot pointers are not supported. These are smart pointers with additional data that needs to be managed, so they are read-only.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| skill | pointer (untyped) | 0x114 | Pointer to a Skill object (read-only, currently untyped) |
| pilot | pointer ([[Pilot &#124; [memhack] Pilot]]) | 0x11C | Pointer to a Pilot object (read-only) |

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

There are a number of [private and internal functions](#Private-and-Internal-Functions). These should generally be avoided outside of memhack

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

## Private and Internal Functions

These functions are for internal use or advanced manipulation. Most users should use the public functions above instead. These are expected to primarily be used when making changes in memhack itself.

- [_setSkillPtr](#_setSkillPtr)
- [_setPilotPtr](#_setPilotPtr)

### _setSkillPtr

- `void` `StorageObject:_setSkillPtr(ptr)`

| Argument name | Type | Description |
| --- | --- | --- |
| `ptr` | int | Pointer to skill |

Raw setter for the skill pointer. For internal use only. Hidden because these are smart pointers ("double" references) with additional data structures that need to be managed. Setting the pointer directly without proper setup will cause issues.

### _setPilotPtr

- `void` `StorageObject:_setPilotPtr(ptr)`

| Argument name | Type | Description |
| --- | --- | --- |
| `ptr` | int | Pointer to pilot |

Raw setter for the pilot pointer. For internal use only. Hidden because these are smart pointers ("double" references) with additional data structures that need to be managed. Setting the pointer directly without proper setup will cause issues.
