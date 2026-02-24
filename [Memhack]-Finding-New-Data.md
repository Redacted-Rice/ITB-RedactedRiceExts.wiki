# Finding New Data

The process for finding new data is largely manual. At a high level, it involves finding memory while running the game and tracing it back to a known object or analyzing the memory of a known object. There are two major approaches discussed here. Each are approaches I have found useful. There may be easier options I am unaware of.

- [Cheat Engine Searching](#Cheat-Engine-Searching) - Great for searching for multiple layers of pointers and more stable data
- [Memhack Memory Analyzer](#Memhack-Memory-Analyzer) - Great for seeing how object/data changes over time or between objects

## Useful Tools

- **Cheat Engine** for viewing, searching and tracing binary data while running the game
- **Memhack Memory Analyzer** for more context aware comparison of data if you do not know the specific data you are looking for or trying to see what changes in memory when you do certain actions
- **Ghirda** for decompiling the exe for heavy duty tracing through the code. Generally more a last resort or confirmation

# Presteps

## Step 1: Consider Your Data

The first step may seem self evident but is important none the less. First identify what you are trying to find and consider how you can find it, what you expect the data to be, and where you expect it to live. Consider if there are easier or more unique things you can search for and how you can best modify the values you are trying to find in as much isolation as possible. For many cases this is straight forward enough. Some cases like pilots, its easiest to select a field we can control easily in game such as the pilots name as a key to find them.

For example, reputation I would expect to be an int and live somewhere in or down the line from the main GameMap object. We can control this fairly easily by winning missions with the `win` command or by selling/buying in the shops

## Step 2: Find you Basis

Where is the data likely stored? Make sure you can find the base address for it easily and that it is actually a C++ userdata object and not a Lua object. You can check the object type by just `LOG(var)` and it will print `<userdata>` if it is. Then you can use the `LOG(itbin.debug.intToHex(itbin.dll.memory.getUserDataAddr(var)))` to print the hex address of the data. This will come in handy later

## Step 3: Choose Your Approach

Choose to either use Cheat Engine Scanning or Memhack Memory Analyzer. You can always try the other if one is dead ending. 

If you suspect the data is in Game, definitely use cheat engine. If its in a Game object such as Pawn, and you know what the data should look like then either approach may work. If its a highly dynamic object or you are not entirely sure what you are searching for in an object, memory analyzer is the best choice.

# Cheat Engine Searching

Cheat engine is a great tool and method for exploring the game data and tracing through nested levels of pointers. It will work best for objects in GameMap but can be used for other more stable data structures like pawn and pilots.

## Step 1: Scan For Your Data

Now that you know what you are looking for and generally how you will do it, its time to actually search for the data. Open up Into the Breach and Cheat Engine. Attach cheat engine (via the magnifying glass icon) to Into the Breach. Based on the current value for your data, do the first scan. Most likely this will have a large number of hits. Do the actions you identified to cause the values to change and then rescan for the new value. Repeat until you have only one or a small number of changes.

For example, for reputation, I started a game. Entered a mission with easy objectives and typed `win` in the console. Now my rep is at 2. I searched for 2 in cheat engine (I avoided 0 just because its so common) and got a very large number of hits. I repeated and had 3 rep. Searched again and narrowed it down to a smaller set but still had a number of them. Repeated one last time and narrowed it down to a single address.

## Step 2: Confirm Your Search

Great! Now we have the address... or do we? Let's check! In the hit window right click and click show in memory viewer which will open a new window with a bunch of hex. Change the hex value and see if its updated in the game. If it is, great we found it for sure. If not then try searching again.

Some values may not be amenable for this. For example pointers or other values may cause issues if you try to change them. Worst case though the game crashes and you re search for them.

Continuing our example, reputation is very easy to change. Just set to any other value and it will appear in the game.

## Step 3: Trace your Data (to GameMap)

If your data is suspected directly in your object, check the offset of the found data from your objects base object. Does it seem reasonable? Note it and continue to step 6.

If your data is suspected to be in GameMap, we need to trace it back to GameMap potentially through several pointers. This sounds like a gargantuan task but this is where Cheat Engine really shines. Go back to the main hit window and right click your data value and click the pointer search option. A whole bunch of options appear. Generally I will set the branching to around 50 and the depth to 4. If you set these, especially the depth large, it can take a long time to run. Run the scan and it will return all the pointer chains it found to get to your data. Keep this handy and identify the most likely culprits. Generally a shorter chain with smaller offsets is more likely to be the one you are looking for. All chains should start in breach.exe and not other binaries.

It gets a bit trickier when you are tracing relative to an object instead of the exe offset. A way to make this easier is to first find the exe offset of the basis object so you can quickly narrow down the chains based on that. For example, GameMap is stored in the exe at a fixed offset (dependent on version). If you get the GameMap address and do a depth 2 search, you will see it show up and can see the exe base offset.

A lot of this part comes down to intuition and brute forcing. How big do you expect the data to be? What offsets are reasonable? The GameMap object is quite large and the pawns are surprising large as well

## Step 4: Confirm Your Trace

Repeat scanning several times and keep doing so until you find a consistent chain from your basis. At this point we are nearly done!

## Step 5: Quick and Dirty Testing

Close and open a new game. Find and start with your base object and open it in Cheat Engine. Follow your pointer chain you found to the end and confirm the data looks right. Cross your fingers and change the data to make sure it all works. If it does, you got your stable chain! If not, retry from step 3. Keep trying - it can be easy to make a minor mistake that messes things up

Continue onto the [Formalize the changes](#Formalize-the-changes)

# Memhack Memory Analyzer

The memory analyzer implemented in memhack is specifically made to capture and compare data that is potentially very short lived and, by consequence, hard to reverse engineer in Cheat Engine. It works by taking snapshots of the data then analyzing the snapshots later. It does this based off of offsets so it can be used to compare different objects easily as well which is something not as easily done in cheat engine

## Step 1: 

Create a logger. Depending on what you are doing, you can do this via the console or in lua code

## Step 2:

Take snapshots of the memory. Again this can be via the console or in lua code

## Step 3:

Compare the snapshots and look for your data

## Step 4:

Quick test you changes

Continue onto the [Formalize the changes](#Formalize-the-changes)

# Formalize the changes
Now we have what should be a stable pointer chain. Time to (hopefully) bring it to the finish line

Now you have your chain, its time to formalize it. Add or modify the memhack structs to follow your new chain and add function wrappers for your newly accessible object from you base object. Confirm its all still working and submit a PR!
