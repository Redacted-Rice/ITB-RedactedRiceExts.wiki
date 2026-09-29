# Memhack Constants

ITB-wide memhack values.

Defined in `utils/constants.lua` and copied onto the global `memhack` table at init (`memhack.CORE_TYPE_*`).

## Core Type Constants

| Name | Value | Description |
| --- | --- | --- |
| `memhack.CORE_TYPE_NORMAL` | `1` | Normal (standard) core in a slot |
| `memhack.CORE_TYPE_SKILL_BONUS` | `2` | Bonus core granted by a pilot level up skill bonus |
| `memhack.CORE_TYPE_UNDOABLE` | `3` | Transient state before a core slot is locked in |