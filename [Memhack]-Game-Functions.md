# Added Game Functions

This page describes functions added to the `Game` class by memhack.

## Table of Contents

- [GetMemhackObj](#GetMemhackObj)
- [GetReputation](#GetReputation)
- [SetReputation](#SetReputation)
- [AddReputation](#AddReputation)
- [GetGridPower](#GetGridPower)
- [SetGridPower](#SetGridPower)
- [AddGridPower](#AddGridPower)
- ~[GetScore](#GetScore)~
- ~[SetScore](#SetScore)~
- ~[AddScore](#AddScore)~
- [GetStorage](#GetStorage)
- [GetSquadPilots](#GetSquadPilots)
- [GetStoragePilots](#GetStoragePilots)
- [GetAvailablePilots](#GetAvailablePilots)
- [GetPodRewardPilot](#GetPodRewardPilot)
- [GetPerfectIslandRewardPilot](#GetPerfectIslandRewardPilot)
- [IsUpgradeMenuOpen](#IsUpgradeMenuOpen)
- ~[GetStrategySelectedPawn](#GetStrategySelectedPawn)~
- [GetUpgradeSelectedPawnId](#GetUpgradeSelectedPawnId)
- [GetUpgradeSelectedPawn](#GetUpgradeSelectedPawn)
- [GetSelectedPawn](#GetSelectedPawn)
- [SetSelectedPawn](#SetSelectedPawn)

## GetMemhackObj

- `GameMap` `Game:GetMemhackObj()`

Returns a memhack GameMap struct for the Game object. This provides access to lower-level game state.
Generally not needed outside of the GameMap functions implemented here.

Example:

```lua
local gameMap = Game:GetMemhackObj()
```

## GetReputation

- `number` `Game:GetReputation()`

Returns the current reputation value.

Example:

```lua
local reputation = Game:GetReputation()
LOG("Current reputation: " .. reputation)
```

## SetReputation

- `void` `Game:SetReputation(reputation)`

| Argument name | Type | Description |
| --- | --- | --- |
| `reputation` | number | The reputation value to set |

Sets the reputation to the specified value.

Example:

```lua
Game:SetReputation(5)
```

## AddReputation

- `void` `Game:AddReputation(amount)`

| Argument name | Type | Description |
| --- | --- | --- |
| `amount` | number | The amount to add (can be negative) |

Adds the specified amount to the current reputation. Use negative values to decrease reputation.

Example:

```lua
Game:AddReputation(2)
Game:AddReputation(-1)
```

## GetGridPower

- `number` `Game:GetGridPower()`

Returns the current grid power

Example:

```lua
local grid = Game:GetGridPower()
LOG("Current grid power: " .. grid)
```

## SetGridPower

- `void` `Game:SetGridPower(grid)`

| Argument name | Type | Description |
| --- | --- | --- |
| `grid` | number | The grid value to set |

Sets the grid to the specified value without any animations or sound effects.

Example:

```lua
Game:SetGridPower(5)
```

## AddGridPower

- `void` `Game:AddGridPower(amount)`

| Argument name | Type | Description |
| --- | --- | --- |
| `amount` | number | The amount to add (can be negative) |

Adds the specified amount to the current grid power without playing animations or sound effects. Use negative values to decrease grid power.

Example:

```lua
Game:AddGridPower(2)
Game:AddGridPower(-1)
```

## ~GetScore~

**TEMPORARILY REMOVED** Only worked for GoG version due to offsets from base exe

- `number` `Game:GetScore()`

Returns the current score.

Example:

```lua
local score = Game:GetScore()
LOG("Current score: " .. score)
```

## ~SetScore~

**TEMPORARILY REMOVED** Only worked for GoG version due to offsets from base exe

- `void` `Game:SetScore(score)`

| Argument name | Type | Description |
| --- | --- | --- |
| `score` | number | The score value to set |

Sets the score to the specified value.

Example:

```lua
Game:SetScore(5000)
```

## ~AddScore~

**TEMPORARILY REMOVED** Only worked for GoG version due to offsets from base exe

- `void` `Game:AddScore(amount)`

| Argument name | Type | Description |
| --- | --- | --- |
| `amount` | number | The amount to add (can be negative) |

Adds the specified amount to the current score. Use negative values to decrease score.

Example:

```lua
Game:AddScore(500)
Game:AddScore(-100)
```

## GetStorage

- `Storage` `Game:GetStorage()`

Returns the Storage struct containing all pilots and weapons currently in storage. Write operations for storage are not currently supported.

Example:

```lua
local storage = Game:GetStorage()
```

## GetSquadPilots

- `table` `Game:GetSquadPilots()`

Returns an array of Pilot structs for all pilots currently in the squad (piloting mechs). The array may contain up to 3 pilots. Empty mech slots are not included. The order does not necessarily match pawn IDs.

Returned pilots will never be `nil`.

Example:

```lua
local squadPilots = Game:GetSquadPilots()
for _, pilot in ipairs(squadPilots) do
    LOG("Squad pilot: " .. pilot:getName())
end
```

## GetStoragePilots

- `table` `Game:GetStoragePilots()`

Returns an array of Pilot structs for all pilots currently in storage (not piloting mechs).

Returned pilots will never be `nil`.

Example:

```lua
local storagePilots = Game:GetStoragePilots()
LOG("Pilots in storage: " .. #storagePilots)
```

## GetAvailablePilots

- `table` `Game:GetAvailablePilots()`

Returns an array of all available Pilot structs, including both squad pilots and storage pilots. This does not include pod rewards or perfect island rewards that have not yet been claimed.

Returned pilots will never be `nil`.

Example:

```lua
local allPilots = Game:GetAvailablePilots()
for _, pilot in ipairs(allPilots) do
    LOG("Available pilot: " .. pilot:getName())
end
```

## GetPodRewardPilot

- `Pilot` `Game:GetPodRewardPilot()`

Returns the Pilot struct for a time pod reward before it is claimed to storage. Returns `nil` if there is no pilot reward or the pod UI is not open.

Example:

```lua
local podPilot = Game:GetPodRewardPilot()
if podPilot then
    LOG("Pod contains pilot: " .. podPilot:getName())
end
```

## GetPerfectIslandRewardPilot

- `Pilot` `Game:GetPerfectIslandRewardPilot()`

Returns the Pilot struct for a perfect island reward before it is claimed to storage. Returns `nil` if there is no pilot reward or the perfect reward UI is not open.

Example:

```lua
local rewardPilot = Game:GetPerfectIslandRewardPilot()
if rewardPilot then
    LOG("Perfect island reward pilot: " .. rewardPilot:getName())
end
```

## IsUpgradeMenuOpen

- `boolean` `Game:IsUpgradeMenuOpen()`

Returns `true` when the between mission upgrade UI is active. Implemented as a selected pawn id on the upgrade UI (`GetUpgradeSelectedPawnId() ~= nil`).

Example:

```lua
if Game:IsUpgradeMenuOpen() then
    LOG("Player is on the mech upgrade screen")
end
```

## GetStrategySelectedPawn

**Deprecated:** `Game:GetStrategySelectedPawn()` has been migrated to `Game:GetUpgradeSelectedPawnId()`. Prefer that instead.

## GetUpgradeSelectedPawnId

- `int or nil` `Game:GetUpgradeSelectedPawnId()`

Returns squad pawn id `0`-`2` for the mech currently highlighted on the upgrade screen, or `nil` if none.

Example:

```lua
local pawnId = Game:GetUpgradeSelectedPawnId()
if pawnId then LOG("Pawn " .. pawnId .. " is currently selected in the upgrade UI") end
```

## GetUpgradeSelectedPawn

- `Pawn or nil` `Game:GetUpgradeSelectedPawn()`

Returns the `Pawn` userdata for the upgrade screen selection, or `nil`.

Example:

```lua
local pawn = Game:GetUpgradeSelectedPawn()
if pawn and pawn:GetPilot() then
    LOG(pawn:GetPilot():getNameStr())
end
```

## GetSelectedPawn

- `Pawn or nil` `Game:GetSelectedPawn()`

Returns the **in mission** selected board pawn or `nil` if none is selected or the game is not in a mission.

Example:

```lua
local pawn = Game:GetSelectedPawn()
if pawn then LOG("Pawn " .. pawn:GetId() .. " is currently selected in the mission") end
```

## SetSelectedPawn

- `void` `Game:SetSelectedPawn(pawn)`

| Argument name | Type | Description |
| --- | --- | --- |
| `pawn` | Pawn userdata | Board pawn to select in mission |

Sets the in mission selected pawn via memhack. Logs an error if the pawn is invalid. Sets the value but has no effect if not in a mission.

Example:

```lua
Game:SetSelectedPawn(Board:GetPawn(1))
```