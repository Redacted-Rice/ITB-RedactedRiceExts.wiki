# Added Board Functions

This page describes functions added to the `Board ` class by memhack.

## Table of Contents

- [GetMemhackObj](#GetMemhackObj)
- [GetPodLandingPoint](#GetPodLandingPoint)
- [SetPodLandingPoint](#SetPodLandingPoint)

## GetMemhackObj

- `GameMap` `Game:GetMemhackObj()`

Returns a memhack GameMap struct for the Game object. This provides access to lower-level game state.
Generally not needed outside of the GameMap functions implemented here.

Example:

```lua
local gameMap = Game:GetMemhackObj()
```

## GetPodLandingPoint

- `Point` `Board:GetPodLandingPoint()`

Returns the Point the pod will land (if one spawns)

Example:

```lua
local podLanding = Board:GetPodLandingPoint()
LOG("If a pod spawns it will land at point " .. tostring(podLanding))
```

## SetPodLandingPoint

- `void` `Game:SetPodLandingPoint(point)`

| Argument name | Type | Description |
| --- | --- | --- |
| `point` | Point | The point to set for a pod to land if one is spawned |

Sets the pods landing location to the passed point so that if it spawns it will land there

Example:

```lua
Board:SetPodLandingLoc(Point(7,7))
LOG("If a pod spawns it will land in the bottom left corner")
```