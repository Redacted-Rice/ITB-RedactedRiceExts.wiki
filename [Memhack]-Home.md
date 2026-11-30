# Memhack

Memhack is an extension that provides direct memory access to game objects and state that are not normally exposed through the game's Lua API.

## Overview
Memhack works by loading a DLL that reads game memory to locate internal C++ structures and can dynamically scan for memory. It then creates Lua wrappers around these structures, allowing you to read and modify game state that would otherwise be inaccessible. Memhack also supports run time scanning via the [[scanner | [memhack] scanner]].

The extension automatically tracks changes to some of these structures and fires [[events/hooks | [memhack] events and hooks]] when values change, making it easy to respond to game events.

## Key Features

- Seamless integration into the Game objects (like done for the main ItB modding extensions)
- Direct memory access to pilot data, scores, reputation, and storage
- Change tracking for Pilots and Pilot Level Up Skills with automatic hook firing
- Detection/tracking of in between mission upgrade menu
- Type-safe getters and setters for memory structures
- Parent tracking to maintain object relationships
- Memory Analyzer and Scanner for searching Game memory
- Skill core sync and mech/pilot power core APIs (including weapons, weapon upgrades, mech upgrades, and powered pilot skills)
- Hook priorities 

## Memhack Functionality

### Added Functions (to Game objects)

- [[Board|[memhack] Board Functions]]
- [[Game|[memhack] game functions]]
- [[Pawn|[memhack] pawn functions]]

### Events/Hooks

- [[Events/Hooks|[memhack] Events and Hooks]] - Events/Hooks fired when tracked game objects change

### Added Memhack Objects
[[Memhack Struct Manager | [Memhack] Struct Manager]] is a helper class used to generate structs for memhack. It will add and handle creating the [[Memhack base struct | [Memhack] base struct]] fields and functions which are common to all memhack structs

With the [[Memhack Struct Manager | [Memhack] Struct Manager]], the following structs are defined using the [[Memhack base struct | [Memhack] base struct]]

- [[Pilot|[memhack] pilot]]
- [[PilotLvlUpSkillsArray|[memhack] PilotLvlUpSkillsArray]]
- [[PilotLvlUpSkill|[memhack] PilotLvlUpSkill]]
- [[BoardPawn | [Memhack] BoardPawn]]

- [[Board|[memhack] Board]]
- [[GameMap|[memhack] GameMap]]
- [[ResearchControl|[memhack] ResearchControl]]
- [[VictoryScreen|[memhack] VictoryScreen]]
- [[UnknownObj1|[memhack] UnknownObj1]]
- [[Storage|[memhack] Storage]]
- [[StorageObject|[memhack] StorageObject]]

- [[CoreList | [Memhack] CoreList]]
- [[ItBString|[memhack] ItBString]]
- [[Point|[memhack] Point]]
- [[Vector|[memhack] Vector]]

### Subsystems

- [[Skill Core Sync | [Memhack] Skill Core Sync]] - keeps bonus cores consistent across load / mission start / end
- [[State Tracker | [Memhack] State Tracker]] - set vs memory skill bonus values and change detection
- [[Constants | [Memhack] Constants]] - Constants used by memhack
- [[Upgrade Menu Tracker | [Memhack] Upgrade Menu Tracker]] - detects upgrade screen mech/pilot selection change

### Other Useful Stuff
This is some other useful stuff included in Memhack that is probably not particularly relevant for an every day modder

- [[Debug Module | [memhack] debug module]] - for general debugging tools or useful functions
- [[Memory Analyzer | [memhack] Memory Analyzer]] - (part of debug) for reverse engineering data via comparing states or objects
- [[DLL Functions | [memhack] DLL Reference]] - details on the DLL (except scanner) for general use accessing and writing to memory
- [[Memory Scanner | [memhack] Scanner]] - details on the scanner in the DLL to dynamically scan for data while the game is running

## Finding New Data

Memhack is a tool and framework to expose data but first the data must be found and identified by a modder. See the [[finding new data | [memhack] Finding New Data]] page for a basic overview of some useful tools and methods for searching for new data. See the [[Search Log | [memhack] Search Log]] for examples and notes on how the data currently in memhack was found