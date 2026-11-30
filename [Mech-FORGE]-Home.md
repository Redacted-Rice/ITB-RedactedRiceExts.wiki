# Mech FORGE

**Mech F**ramework for **O**ptional **R**eactor **G**ear **E**dits - extension for custom innate mech upgrades to replace the standard +2 Health and +Move upgrades.

Mech FORGE does not change gameplay by itself but provides a framework for modders to replace them and add tooltips, custom text, and effects

## Table of Contents

* [Overview](#Overview)
* [Key Features](#Key-Features)
* [Mech FORGE Functionality](#Mech-FORGE-Functionality)
* [Key Concepts](#Key-Concepts)
* Included Libs
  * [[InGameToolTip | [Lib] InGameToolTip]]

## Overview

Vanilla mechs always have the same two innate upgrades, +2 Health and +Move

Mech FORGE lets a mod replace the label and tooltip for a given `pawn:GetType()` and run callbacks when cores are inserted, removed, or when the slot becomes fully powered/unpowered. It additionally handles multi-core upgrades.

When a custom upgrade is registered, Mech FORGE suppresses the vanilla stat changes for that slot. Mods can either provide onPowered/onUnpowered functions for the framework to call or can listen to the powered/unpowered/changed hooks provided by Mech FORGE.

Powered states are memhack core lists. Every slot in the row must be a non-`CORE_TYPE_NONE` value.

## Key Features

### Players

- No direct impact to players

### Modders

- Register Health/Move overrides per mech type including suppressing vanilla stat changes
- Optional `coreSlots` for multi-core upgrades
- Optional `onPowered`/`onUnpowered` functions to automatically call or hooks for more manual handling
- Automatic hangar tooltip hooks via InGameToolTip

## Mech FORGE Functionality

[[Quick Start Guide | [Mech FORGE] Quick Start Guide]]

### API

- [[Registration | [Mech FORGE] Registration]]
- [[Events and Hooks | [Mech FORGE] Events and Hooks]]

### Constants

```lua
mech_forge.VANILLA_UPGRADES.HEALTH  -- "health"
mech_forge.VANILLA_UPGRADES.MOVE    -- "move"

mech_forge.VANILLA_BONUSES.HEALTH   -- 2
mech_forge.VANILLA_BONUSES.MOVE     -- 1
```

## Key Concepts and features

### Mech type key

Registration uses the pawn type id string (`pawn:GetType()`), not the display name.

### Slots

Only the two vanilla UI rows are supported: Health and Move (`mech_forge.VANILLA_UPGRADES.*`).

### coreSlots

Default `1`. When greater than 1, vanilla will display the cores and Mech FORGE will ensure all are powered or unpowered. There can be brief moments where a multi-core upgrade is partially powered during the transition.

### Vanilla Stat Suppression

When a upgrade slot is powered, the vanilla logic to change stats will still apply. Mech FORGE will undo this by adjusting the base HP/Move to compensate for the vanilla changes and then hiding it in the tool tip. There may be a brief flicker of changed values while Mech FORGE is detecting and adjusting.

### Dependencies

Depends on memhack 1.5.0+