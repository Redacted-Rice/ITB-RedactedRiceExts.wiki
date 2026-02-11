# Memhack VictoryScreen

The Memhack VictoryScreen struct represents the victory screen object that contains the pod reward pilot. I think maybe "Victory" here refers to winning a mission and not the whole game.

It has the standard [[memhack base struct]] functions/fields.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| podRewardPilot | pointer ([[Pilot \| [memhack] Pilot]]) | 0x404 | Pointer to the pilot found in a time pod |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getPodRewardPilot](#getPodRewardPilot)
- [getPodRewardPilotPtr](#getPodRewardPilotPtr)

## Other Functions

There are a number of [private and internal functions](#PrivateInternal-Functions). These should generally be avoided outside of memhack

## getPodRewardPilot

- `Pilot` `VictoryScreen:getPodRewardPilot()`

Returns the Pilot struct for the pilot found in a time pod.

Example:

```lua
local gameMap = Game:GetGameMap()
local victoryScreen = gameMap:getVictoryScreen()
if victoryScreen then
    local pilot = victoryScreen:getPodRewardPilot()
    if pilot then
        LOG("Pod reward pilot: " .. pilot:getName())
    end
end
```

## getPodRewardPilotPtr

- `int` `VictoryScreen:getPodRewardPilotPtr()`

Returns the raw pointer to the pod reward pilot. Returns 0 if not available.

Example:

```lua
local ptr = victoryScreen:getPodRewardPilotPtr()
if ptr ~= 0 then
    LOG(string.format("Pod pilot at: 0x%X", ptr))
end
```

## Private/Internal Functions

These functions are for internal use or advanced manipulation. Most users should use the public functions above instead. These are expected to primarily be used when making changes in memhack itself.

- [_setPodRewardPilotPtr](#_setPodRewardPilotPtr)

### _setPodRewardPilotPtr

- `void` `VictoryScreen:_setPodRewardPilotPtr(ptr)`

| Argument name | Type | Description |
| --- | --- | --- |
| `ptr` | int | Pointer to pilot |

Raw setter for the pod reward pilot pointer. For internal use only. Setting pointers directly can lead to crashes or undefined behavior.
