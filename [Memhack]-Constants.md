# Memhack Constants

ITB-wide memhack values.

Defined in `utils/constants.lua` and copied onto the global `memhack` table at init (`memhack.CORE_TYPE_*`).

## Core Type Constants

| Name | Value | Description |
| --- | --- | --- |
| `memhack.CORE_TYPE_NONE` | `0` | Empty / unpowered core slot |
| `memhack.CORE_TYPE_NORMAL` | `1` | Normal (standard) core in a slot |
| `memhack.CORE_TYPE_SKILL_BONUS` | `2` | Bonus core granted by a pilot level up skill bonus |
| `memhack.CORE_TYPE_UNDOABLE` | `3` | Transient state before a core slot is locked in |

## Core pool and mech reactor helpers

Used by [[BoardPawn | [Memhack] BoardPawn]] `assignMechCore` / `unassignMechCore` when moving cores between unassigned and assigned pools on a pawn.

| Name | Value | Description |
| --- | --- | --- |
| `memhack.CORE_POOL_ASSIGNED` | `"Assigned"` | Cores currently assigned to the mech's reactor |
| `memhack.CORE_POOL_UNASSIGNED` | `"Unassigned"` | Spare cores on the pawn waiting to be assigned |

`memhack.CORE_PULL_ORDER` - order used when `coreType` is omitted on assign/unassign that matches vanilla behavior. Order is Normal, Undoable, Skill Bonus (numeric order).

## Armed weapon id

Constants on `memhack` for `BoardPawn.armedWeaponId` / `Pawn:SetArmedWeaponId`:

| Name | Value | Description |
| --- | --- | --- |
| `memhack.ARMED_WEAPON_ID_NONE` | `-1` | No armed weapon |
| `memhack.ARMED_WEAPON_ID_MOVE` | `0` | Move ability |
| `memhack.ARMED_WEAPON_ID_PRIMARY` | `1` | Primary weapon |
| `memhack.ARMED_WEAPON_ID_SECONDARY` | `2` | Secondary weapon |
| `memhack.ARMED_WEAPON_ID_SKILL_REPAIR` | `50` | Repair skill weapon |
```