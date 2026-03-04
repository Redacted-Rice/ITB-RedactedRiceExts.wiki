# Time Traveler

Functions for managing time traveler detection and persistent pilot data.

Generally not expected to be used by modders.

Time traveler detect works by saving the essential data for all pilots to the modloader config file. On startup/entering the hanger, it will then use this data to either confirm the pilot is still in memory or to scan for the time traveler based on the stored data in modloader config.

## Table of Contents

- [getPotentialTimeTravelers](#getPotentialTimeTravelers)

## getPotentialTimeTravelers

- `array like table of Pilots` `cplus_plus_ex:getPotentialTimeTravelers()`

Returns the potential time traveler pilot structs. May be empty or rarely more than one. This is due to how memory usage works where we can, and have seen, where a quick relaunch can result in finding old pilots.

Potential time travelers are detected automatically when entering the hangar.

Example:

```lua
local pilots = cplus_plus_ex:getPotentialTimeTravelers()
if #pilots > 0 then
    LOG("(First) Time traveler: " .. pilots[1]:getNameStr())
else
    LOG("No time traveler(s) from last run")
end
```