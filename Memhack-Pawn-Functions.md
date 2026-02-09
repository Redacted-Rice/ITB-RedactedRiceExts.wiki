# Memhack Pawn Functions

This page describes functions added to the `Pawn` (BoardPawn) class by memhack.

## Table of Contents

- [GetPilot](#GetPilot)

## GetPilot

- `Pilot` `Pawn:GetPilot()`

Returns the Pilot struct for the pilot currently piloting this pawn. Returns `nil` if the pawn has no pilot.

Example:

```lua
local pawn = Game:GetPawn(0)
local pilot = pawn:GetPilot()

if pilot then
    LOG("Pawn is piloted by " .. pilot:getName())
    LOG("Pilot level: " .. pilot:getLevel())
else
    LOG("Pawn has no pilot")
end
```
