# Memhack Point

The Memhack Point struct represents the Point object used by the game. From what I can tell, its just an x & y value

It has the standard [[memhack base struct | [memhack] base struct]] functions/fields.

## Table of Contents

### Data

| Field | Type | Offset | Description |
| --- | --- | --- | --- |
| x| int | 0x0 | The coordinate |
| y| int | 0x0 | The coordinate |

### Data Functions

These are functions that draw from the data in the struct or set the data in the struct

- [getX](#getX)
- [setX](#setX)
- [getY](#getY)
- [setY](#setY)

## getX

- `int` `Point:getX()`

Returns the x coordinate

## setX

- `void` `Point:setX(value)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | int | The new x value |

Sets the x coordinate

## getY

- `int` `Point:getY()`

Returns the y coordinate

## setY

- `void` `Point:setY(value)`

| Argument name | Type | Description |
| --- | --- | --- |
| `value` | int | The new y value |

Sets the y coordinate