# Memhack GameMap

The Memhack GameMap struct represents the main [[Game|[memhack] Game functions]] object and provides access to various game systems.

It has the standard [[memhack base struct]] functions/fields.

**Note**: Access to Memhack GameMap Object is typically through `Game:GetMemhackObj()` or other game specific methods, not through direct memory address.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| researchControl | [[ResearchControl&#124;[memhack] ResearchControl]] | 0x5674 | Research/storage control system (read-only) |
| reputation | int | 0x848C | Current corporate reputation |
| unknownObj1 | pointer ([[UnknownObj1&#124;[memhack] UnknownObj1]]) | 0x90C8 | Unknown object containing perfect island reward pilot |
| victoryScreen | pointer ([[VictoryScreen&#124;[memhack] VictoryScreen]]) | 0xD650 | Victory screen object containing pod reward pilot |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getResearchControl](#getResearchControl)
- [getReputation](#getReputation)
- [setReputation](#setReputation)
- [getUnknownObj1](#getUnknownObj1)
- [getUnknownObj1Ptr](#getUnknownObj1Ptr)
- [getVictoryScreen](#getVictoryScreen)
- [getVictoryScreenPtr](#getVictoryScreenPtr)

## Other Functions

There are a number of [private and internal functions](#PrivateInternal-Functions). These should generally be avoided outside of memhack

## getResearchControl

- `ResearchControl` `GameMap:getResearchControl()`

Returns the ResearchControl struct which provides access to pilot and skill storage.

Example:

```lua
local gameMap = Game:GetGameMap()
local researchControl = gameMap:getResearchControl()
local storage = researchControl:getStorage()
LOG("Storage has " .. storage:getSize() .. " items")
```

## getReputation

- `int` `GameMap:getReputation()`

Returns the current corporate reputation value.

Example:

```lua
local rep = gameMap:getReputation()
LOG("Current reputation: " .. rep)
```

## setReputation

- `void` `GameMap:setReputation(value)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | int | The new reputation value |

Sets the corporate reputation value.

Example:

```lua
gameMap:setReputation(3)
LOG("Set reputation to 3")
```

## getUnknownObj1

- `UnknownObj1` `GameMap:getUnknownObj1()`

Returns the UnknownObj1 struct which contains the perfect island reward pilot.

Example:

```lua
local obj = gameMap:getUnknownObj1()
if obj then
    local pilot = obj:getPerfectIslandRewardPilot()
    if pilot then
        LOG("Perfect island reward: " .. pilot:getName())
    end
end
```

## getUnknownObj1Ptr

- `int` `GameMap:getUnknownObj1Ptr()`

Returns the raw pointer to UnknownObj1. Returns 0 if not available.

Example:

```lua
local ptr = gameMap:getUnknownObj1Ptr()
if ptr ~= 0 then
    LOG(string.format("UnknownObj1 at: 0x%X", ptr))
end
```

## getVictoryScreen

- `VictoryScreen` `GameMap:getVictoryScreen()`

Returns the VictoryScreen struct which contains the pod reward pilot.

Example:

```lua
local victoryScreen = gameMap:getVictoryScreen()
if victoryScreen then
    local pilot = victoryScreen:getPodRewardPilot()
    if pilot then
        LOG("Pod reward: " .. pilot:getName())
    end
end
```

## getVictoryScreenPtr

- `int` `GameMap:getVictoryScreenPtr()`

Returns the raw pointer to VictoryScreen. Returns 0 if not available.

Example:

```lua
local ptr = gameMap:getVictoryScreenPtr()
if ptr ~= 0 then
    LOG(string.format("VictoryScreen at: 0x%X", ptr))
end
```

## Private/Internal Functions

These functions are for internal use or advanced manipulation. Most users should use the public functions above instead. These are expected to primarily be used when making changes in memhack itself.

- [_setUnknownObj1Ptr](#_setUnknownObj1Ptr)
- [_setVictoryScreenPtr](#_setVictoryScreenPtr)

### _setUnknownObj1Ptr

- `void` `GameMap:_setUnknownObj1Ptr(ptr)`

| Argument name | Type | Description |
| --- | --- | --- |
| `ptr` | int | Pointer to UnknownObj1 |

Raw setter for the UnknownObj1 pointer. For internal use only. Setting pointers directly can lead to crashes or undefined behavior.

### _setVictoryScreenPtr

- `void` `GameMap:_setVictoryScreenPtr(ptr)`

| Argument name | Type | Description |
| --- | --- | --- |
| `ptr` | int | Pointer to VictoryScreen |

Raw setter for the VictoryScreen pointer. For internal use only. Setting pointers directly can lead to crashes or undefined behavior.
