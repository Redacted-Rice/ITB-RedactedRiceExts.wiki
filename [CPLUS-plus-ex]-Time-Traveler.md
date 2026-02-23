# Time Traveler

Functions for managing time traveler detection and persistent pilot data.

Generally not expected to be used by modders.

Time traveler detect works by saving the essential data for all pilots to the modloader config file. On startup/entering the hanger, it will then use this data to either confirm the pilot is still in memory or to scan for the time traveler based on the stored data in modloader config.

## Table of Contents

- [getTimeTraveler](#getTimeTraveler)

## getTimeTraveler

- `Pilot or nil` `cplus_plus_ex:getTimeTraveler()`

Returns the time traveler pilot struct if found, nil otherwise. The time traveler is detected automatically when entering the hangar.

Example:

```lua
local pilot = cplus_plus_ex:getTimeTraveler()
if pilot then
    LOG("Time traveler: " .. pilot:getNameStr())
else
    LOG("No time traveler from last run")
end
```