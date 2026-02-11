# Memhack Vector

The Memhack Vector struct represents a standard C++ vector in game memory. This is a read-only wrapper.

It has the standard [[memhack base struct]] functions/fields

**Note**: Writing to vectors is not currently supported. The vector size is read-only and memory reallocation is not handled.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| head | pointer (untyped) | 0x0 | Pointer to the start of the vector data (read-only) |
| next | pointer (untyped) | 0x4 | Pointer to the next available slot (read-only) |
| capacity | pointer (untyped) | 0x8 | Pointer to the end of allocated capacity (read-only) |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getHeadPtr](#getHeadPtr)
- [getNextPtr](#getNextPtr)
- [getCapacityPtr](#getCapacityPtr)
- [getSize](#getSize)
- [getPtrAt](#getPtrAt)
- [getPtrsRange](#getPtrsRange)
- [getPtrsAll](#getPtrsAll)

### Constants

- [PTR_SIZE](#PTR_SIZE)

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

## PTR_SIZE

- `number` = 4

Constant representing the size of a pointer in bytes (4 bytes for 32-bit).
