# memhack

memhack is an extension that provides direct memory access to game objects and state that are not normally exposed through the game's Lua API.

## Overview
Memhack works by loading a DLL that reads game memory to locate internal C++ structures and can dynamically scan for memory. It then creates Lua wrappers around these structures, allowing you to read and modify game state that would otherwise be inaccessible.

Memhack also supports run time scanning. More about that can be found here ...link...

The extension automatically tracks changes to some of these structures and fires hooks when values change, making it easy to respond to game events.

## Key Features

- Seemless integration into the Game objects (like done for the main ItB modding extensions)
- Direct memory access to pilot data, scores, reputation, and storage
- Change tracking for Pilots and Pilot Level Up Skills with automatic hook firing
- Type-safe getters and setters for memory structures
- Parent tracking to maintain object relationships

## Table of Contents

### Added Functions (to Game objects)

- Game - Functions added to the Game class
- Pawn - Functions added to Pawn class

### Events/Hooks

- Events/Hooks - Events/Hooks fired when tracked game objects change

### Added Memhack Objects

- Pilot - Pilot structure and functions
- PilotLvlUpSkill - Pilot level-up skill structure