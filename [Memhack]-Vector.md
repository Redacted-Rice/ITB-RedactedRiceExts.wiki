# Memhack Vector

The Memhack Vector struct represents a standard C++ vector in game memory.

It has the standard [[memhack base struct | [memhack] base struct]] functions/fields.

**Note:** Element writes are supported via `setIntAt` / `setIntList` for int vectors. The vector **size/capacity is read-only** - growing or reallocating the vector is not supported. Writes that would require a different length fail.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| head | pointer (untyped) | 0x0 | Pointer to the start of the vector data |
| next | pointer (untyped) | 0x4 | Pointer to the next available slot |
| capacity | pointer (untyped) | 0x8 | Pointer to the end of allocated capacity |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getHeadPtr](#getHeadPtr)
- [getNextPtr](#getNextPtr)
- [getCapacityPtr](#getCapacityPtr)
- [getSize](#getSize)
- [getPtrAt](#getPtrAt)
- [getPtrsRange](#getPtrsRange)
- [getPtrsAll](#getPtrsAll)
- [getIntSize](#getIntSize)
- [getIntCapacity](#getIntCapacity)
- [intListMatches](#intListMatches)
- [getIntAt](#getIntAt)
- [setIntAt](#setIntAt)
- [getIntList](#getIntList)
- [setIntList](#setIntList)
- [setIntListResizingIfNeeded](#setIntListResizingIfNeeded)

### Constants

- [PTR_SIZE](#PTR_SIZE)
- [INT_SIZE](#INT_SIZE)

## getHeadPtr

- `number` `Vector:getHeadPtr()`

Returns the pointer to the start of the vector's data.

Example:

```lua
local vec = storage:_getVector()
local headPtr = vec:getHeadPtr()
LOG(string.format("Vector head: 0x%X", headPtr))
```

## getNextPtr

- `number` `Vector:getNextPtr()`

Returns the pointer to the next available slot in the vector.

Example:

```lua
local nextPtr = vec:getNextPtr()
LOG(string.format("Next slot: 0x%X", nextPtr))
```

## getCapacityPtr

- `number` `Vector:getCapacityPtr()`

Returns the pointer to the end of the vector's allocated capacity.

Example:

```lua
local capPtr = vec:getCapacityPtr()
LOG(string.format("Capacity end: 0x%X", capPtr))
```

## getSize

- `number` `Vector:getSize()`

Returns the number of elements currently in the vector. Calculated as `(next - head) / PTR_SIZE`.

Example:

```lua
local size = vec:getSize()
LOG("Vector contains " .. size .. " elements")
```

## getPtrAt

- `number` `Vector:getPtrAt(index)`

| Argument name | Type | Description |
| --- | --- | --- |
| `index` | number | 1-based index into the vector |

Returns the pointer at the specified index. Index is 1-based (Lua convention).

Example:

```lua
local ptr = vec:getPtrAt(1)  -- Get first element pointer
LOG(string.format("Element 1 pointer: 0x%X", ptr))
```

## getPtrsRange

- `table` `Vector:getPtrsRange(startIdx, endIdx)`

| Argument name | Type | Description |
| --- | --- | --- |
| `startIdx` | number | Starting index (1-based, inclusive) |
| `endIdx` | number | Ending index (1-based, inclusive) |

Returns an array of pointers for the specified range. Both indices are 1-based and inclusive.

Example:

```lua
local ptrs = vec:getPtrsRange(1, 5)  -- Get first 5 element pointers
for i, ptr in ipairs(ptrs) do
    LOG(string.format("Element %d: 0x%X", i, ptr))
end
```

## getPtrsAll

- `table` `Vector:getPtrsAll()`

Returns an array of all pointers in the vector.

Example:

```lua
local allPtrs = vec:getPtrsAll()
LOG("Vector has " .. #allPtrs .. " elements")
```

Constant representing the size of a pointer in bytes (4 bytes for 32-bit).

## getIntSize

- `number` `Vector:getIntSize()`

Returns the number of int elements. Uses the same 4-byte stride as `PTR_SIZE` / `INT_SIZE` on this build (`(next - head) / INT_SIZE`). Used for int-backed vectors such as [[Pilot | [Memhack] Pilot]] innate power lists.

## getIntCapacity

- `number` `Vector:getIntCapacity()`

Element capacity for int vectors: `(capacityPtr - head) / INT_SIZE`. This is >= size and represents the max number of entries that can be used for the currently allocated memory block backing the vector.

## intListMatches

- `boolean` `Vector:intListMatches(values)`

Returns whether the vector ints equal the 1-indexed Lua table `values` (length and elements) without exporting the vector to a table first.

## getIntAt

- `number` `Vector:getIntAt(index)`

| Argument name | Type | Description |
| --- | --- | --- |
| `index` | number | 1-based index |

Reads the int at the given index.

## setIntAt

- `boolean` `Vector:setIntAt(index, value)`

| Argument name | Type | Description |
| --- | --- | --- |
| `index` | number | 1-based index |
| `value` | number | Int to write |

Writes an int at the index. Returns `false` if the index is out of range (`< 1` or `> getIntSize()`). Does **not** grow the vector.

## getIntList

- `table` `Vector:getIntList()`

Returns a 1-indexed Lua table of all int elements.

Example:

```lua
local power = pilot:getPower():getIntList()
-- Same result as pilot:getPowerList()
```

## setIntList

- `boolean` `Vector:setIntList(values)`

| Argument name | Type | Description |
| --- | --- | --- |
| `values` | table | 1-indexed list of ints |

Writes all ints. Requires `#values` to equal `getIntSize()`. Returns `false` if `values` is not a table or the size does not match. Does **not** grow or shrink the vector.

Example:

```lua
local vec = pilot:getPower()
local list = vec:getIntList()
list[1] = memhack.CORE_TYPE_SKILL_BONUS
vec:setIntList(list)
```

## setIntListResizingIfNeeded

- `boolean` `Vector:setIntListResizingIfNeeded(values)`

| Argument name | Type | Description |
| --- | --- | --- |
| `values` | table | 1-indexed int list. `#values` becomes the new logical size |

If the new size fits current capacity, updates in place. Otherwise allocates via `memhack.dll.memory.allocByteArray`, updates head/next/capacity, copies values, and frees any previous memhack owned head tracked allocation for this vector.

Returns `false` on invalid args or allocation failure.

**Important:** Only blocks allocated through this resize path are freed by memhack. Game owned vector memory will be leaked but this should be negligible.

Example:

```lua
local list = pawn:GetMemhackObj():getHpCores()
list:setIntListResizingIfNeeded({ memhack.CORE_TYPE_NORMAL, memhack.CORE_TYPE_NORMAL })
```

## PTR_SIZE

- `number` = 4

Constant representing the size of a pointer in bytes (4 bytes for 32-bit).

## INT_SIZE

- `number` = 4

Constant representing the size of an int element in bytes (same stride as `PTR_SIZE` on this build).
