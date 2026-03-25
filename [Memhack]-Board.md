# Memhack Board

The Memhack Boardstruct represents the game's Board when in a mission

It has the standard [[memhack base struct | [memhack] base struct]] functions/fields.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| podLandingLoc | [[Point \| [Memhack] Point]] | 0x2D70 | The point a time pod will land if one spawns (set even if no pod spawns) |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getPodLandingLoc](#getPodLandingLoc)
- [getPodLandingLocAsPoint](#getPodLandingLocAsPoint)
- [setPodLandingLoc](#setPodLandingLoc)

## getPodLandingLoc

- `[memhack] Point` `Board:getPodLandingLoc()`

Returns the [[Point | [Memhack] Point]] the pod will land (if one spawns) as a memhack Point object

Example:

```lua
local game = Game:GetMemhackObj()
local researchControl = game:getResearchControl()
local storage = researchControl:getStorage()
```

## getPodLandingLocAsPoint

- `[Native] Point` `Board:getPodLandingLocAsPoint()`

Returns the Point the pod will land (if one spawns) as a native Point object as typically used in the Lua scripts

Example:

```lua
local podLanding = Board:GetMemhackObj():getPodLandingLocAsPoint()
LOG("If a pod spawns it will land at point " .. tostring(podLanding))
```

## SetPodLandingLoc

- `void` `Board:setPodLandingLoc(pointOrTable)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | table or memhack [[Point \| [Memhack] point]] or native point | The pod landing location info |

Sets the pods landing location to the passed point so that if it spawns it will land there

Example:

```lua
Board:GetMemhackObj():setPodLandingLoc(Point(7,7))
LOG("If a pod spawns it will land in the bottom left corner")
```
