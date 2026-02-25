# Search and Investigation Logs

- [Pawn Pilot](#Pilot)
- [Pilot Data](#Pilot-Data)
- [Game Reputation](#Reputation)
- [Game Storage, Pod Pilot & Perfect Island Reward Pilot](#storage-pod-pilot-and-perfect-island-reward-pilots)

# Pawn 

## Pilot

Finding the pilot pointers in pawn is fairly straight forward with memory analyzer. Use 4912 as the size (from memedit)

take a snapshot of the current pawn in the in between mission screen. Click the pawn and remove the pilot and take another snapshot. Add a different pilot and take another snapshot. Compare the data to check where it changed every time and you will see a 8 byte block that started with a number, went to 0s (null) and then back to a different number. This is the pilot smart pointer. They point to close to the same memory address. 

Note: Currently we only use one of these as they are redundant and we don't support setting smart "double" pointers like these

Note: I determined this was a smart pointer by reverse engineering via looking at the memory for patterns and googling. The first of the two is the data pointer we use that points to the actual object memory. The other points to overhead related to smart pointer we don't care about particularly

# Pilot Data

The pilot data I reverse engineered entirely through inspection. Most of the fields are fairly easy to identify with memory analyzer. 0xFFF is probably a reasonable size.

- XP, Level & LvlUpXp - ints - Use `xp <val>` command in console to control these. Snapshot between changes and look for the values
- ID, Name, Skill - ItBStrings - Via inspecting the memory manually and seeing what I recognized as ItBString data
- prevTimelines - int - Start and abandon runs between scans keeping the same time traveler
- lvlUpSkills - pointer - Trickier. Compare snapshots between pilots and check for differences. Compare snapshots between the same pilot after doing a bunch of things (changing pilot, leveling up, etc.) and look for matches. Cross compare and investigate any that look like pointers

# Game

## Reputation

Easily done via Cheat Engine. Modify the value with `money <val>` command in console. Perform scans and repeat until you find a single address then pointer trace it back to the exe/GameMap object.

## Storage, Pod Pilot, and Perfect Island Reward Pilots

These all follow a similar approach and are a bit trickier. I used cheat engine to search for and find the pilot data in the pod based on pilot ID/name and then checked the memory manually to make sure it matched the expected/in game data. Could also use a Memhack struct scanner to do this similar to time traveler (less manually intensive way).
Once I had the pilot, I did a pointer pointer trace it back to the exe/GameMap object

### Storage

For storage I had to do some additional reverse engineering via manual inspection and testing specifically for weapons to see how they behaved and to determine how vector worked. Again used googling to help identify/confirm the vector memory structure

### Pods

For pods, you can trigger them with `pod` command and it will always spawn with Kai

### Perfect Island Rewards

For Perfect Island rewards I choose missions that can easily be completed and used a combination of `win` and `kill` commands to quickly finish them

