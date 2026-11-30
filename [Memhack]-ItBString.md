# Memhack ItBString

The Memhack ItBString struct represents Into the Breach's internal string type in game memory. This is a standard 24-byte MSVC-style `std::string`

It has the standard [[memhack base struct | [memhack] base struct]] functions/fields.

## Overview

ItBString is a **standard 24-byte MSVC-style `std::string`** in game memory (small buffer inline, heap pointer when long). Memhack previously documented a LOCAL/REMOTE union layout which was incorrect/incomplete.

Strings typically use dictionary keys for localization. By default `set` resolves dictionary keys via `GetText` (see **AutoUndictionary**).

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| strLocal | char[16] | 0x0 | Inline buffer when allocation fits in one segment (`allocMaxLen <= MAX_LOCAL_STRING_LENGTH`  |
| strRemotePtr | pointer | 0x0 | Heap pointer when string does not fit inline (`allocMaxLen > MAX_LOCAL_STRING_LENGTH`) |
| strLen | int | 0x10 | Character length (not including null) |
| allocMaxLen | int | 0x14 | Allocated capacity (typical a value of `STRING_BUFFER_SEGMENT_SIZE * n - 1`) |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [get](#get)
- [set](#set)
- [getStrLen](#getStrLen)
- [getAllocMaxLen](#getAllocMaxLen)

## Constants and Globals

- [MAX_LOCAL_STRING_LENGTH](#MAX_LOCAL_STRING_LENGTH)
- [AutoUndictionary](#AutoUndictionary)

## Static Utility Functions

These functions are used to generate the getXxxxStr functions and setXxxx Functions for structs that use ItBString. This are not directly used by ItBString.

- [makeItBStringGetterName](#makeItBStringGetterName)
- [makeItBStringSetterName](#makeItBStringSetterName)
- [makeItBStringGetSetWrappers](#makeItBStringGetSetWrappers)

## Other Functions

There are a number of [private and internal functions](#Private-and-Internal-Functions). These should generally be avoided outside of memhack

## get

- `string` `ItBString:get()`

Returns the string value, handling both LOCAL and REMOTE storage automatically.

Example:

```lua
local pilot = pawn:GetPilot()
local name = pilot:getName()  -- Returns ItBString struct
local nameStr = name:get()    -- Returns actual string
LOG("Pilot name: " .. nameStr)
```

## set

- `void` `ItBString:set(value, skipUndictionary)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | string or ItBString | The string value to set |
| `skipUndictionary` | boolean | If true, will NOT deference dictionary key to a string but will store the dictionary key. Defaults to false/nil and automatically handles dictionary keys or strings |

Sets the string value, automatically choosing LOCAL or REMOTE storage based on length. Accepts either a string or another ItBString struct.

Example:

```lua
local name = pilot:getName()
name:set("New Name")
-- Or using another ItBString
name:set(otherPilot:getName())
```

## getStrLen

- `int` `ItBString:getStrLen()`

Returns the length of the string in characters.

Example:

```lua
local name = pilot:getName()
LOG("Name length: " .. name:getStrLen())
```

## getAllocMaxLen

- `int` `ItBString:getAllocMaxLen()`

Returns `allocMaxLen`. Struct validation expects between `MAX_LOCAL_STRING_LENGTH` and `MAX_NULL_TERM_STRING_LENGTH - 1` (see DLL constants).

Example:

```lua
local name = pilot:getName()
LOG("Alloc max: " .. name:getAllocMaxLen())
```

## MAX_LOCAL_STRING_LENGTH

- `int` = `memhack.dll.memory.STRING_BUFFER_SEGMENT_SIZE - 1` (15)

Maximum length stored fully inline. Longer strings use heap allocation via `allocNullTermString` when setting.

## AutoUndictionary

- `boolean` = true

Global used to control the default auto undictionary behavior for setting string values of all ItBStrings. If set to false, it will NOT deference the strings (i.e. store the dictionary keys). Defaults to true.

Changing this will have no effect on existing strings

## makeItBStringGetterName

- `function` `ItBString.makeItBStringGetterName(fieldName)`

| Argument name | Type | Description |
| --- | --- | --- |
| `fieldName` | string | Name of the ItBString field |

Static function that generates the getter function name for an ItBString field. Used internally during struct creation.

Returns the name that will be used for the string getter wrapper. I.e. "get<FieldName>Str"

Example:

```lua
-- Used internally like:
local strGetterName = memhack.structs.ItBString.makeItBStringGetterName("name")
LOG("Getter for field 'name' is ".. strGetterName)
```

## makeItBStringSetterName

- `function` `ItBString.makeItBStringSetterName(fieldName)`

| Argument name | Type | Description |
| --- | --- | --- |
| `fieldName` | string | Name of the ItBString field |

Static function that generates the setter function name for an ItBString field. Used internally during struct creation.

Returns the name that will be used for the string setter wrapper. I.e. "set<FieldName>"

Example:

```lua
-- Used internally like:
local strSetterName = memhack.structs.ItBString.makeItBStringSetterName("name")
LOG("Setter for field 'name' is ".. strSetterName)
```

## makeItBStringGetSetWrappers

- `void` `ItBString.makeItBStringGetSetWrappers(structType, fieldName)`

| Argument name | Type | Description |
| --- | --- | --- |
| `structType` | table | The struct type to add wrappers to |
| `fieldName` | string | Name of the ItBString field |

Static function that creates convenience getter/setter wrappers on a struct for an ItBString field using the getter/setter wrapper names. This allows direct string access without manually calling `get()`/`set()`.

For example, for a field named "name", this creates:
- `getNameStr()` - Returns the string directly
- `setName(str)` - Sets the string directly

Example:

```lua
-- Used internally during struct creation:
memhack.structs.ItBString.makeItBStringGetSetWrappers(Pilot, "name")

-- This allows you to use:
local nameStr = pilot:getNameStr()  -- Instead of pilot:getName():get()
pilot:setName("New Name")           -- Instead of pilot:getName():set("New Name")
```