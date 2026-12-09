# h1-pathing

old 2025 fork of Bot Warfare's waypoint editor for waypoint editing ingame on H1

new features were only:
- "auto link"
- cluster link, which links numerous nodes in the area together with the one you're close to. this is used for pathing H1 Zombies better

## best way to use/load in H1-Mod

using the `/scr_load_csv_paths 1` command let's you hot load .csv every map load/restart *(including `/map_restart` commands)*. so when you create your nodes with this mod, you Save it ingame, and then do `/map_restart` to get your new pathnodes loaded.

the **Path nodes** inside of the Debug imgui H1-Mod has will help you see those paths loaded by the engine, as well as node links

## how to path

to give you a summary, H1 maps look like this with pathing:
<img width="648" height="674" alt="image" src="https://github.com/user-attachments/assets/f9ff2ca6-06e1-4b19-bc8f-8759def48bfa" />

that makes their pathing very ideal for Zombies and bots period. even attempts i tried early on like shown below failed massively:
<img width="640" height="628" alt="image" src="https://github.com/user-attachments/assets/7bd9d4d4-6e77-4c55-aed4-ade6591dbbe5" />

and then i learned that they need *lots* of ground reference. to path properly, Zombies/AI agents on H1 need to follow a clear line of pathing until it gets near playable area, to which it will require lots of nodes to be present.
i was able to solve it by cluster linking nodes together, and placing more nodes inside of a map, to which Zombie AI got better (but you have to be careful about surfaces/stairs and other parts, they require *percise pathnodes and links* in order to determine what's actually traversable area.
<img width="629" height="627" alt="image" src="https://github.com/user-attachments/assets/10f2693a-8951-48e8-8742-50c60b52411b" />

## traversal/anim nodes (like zombie barriers)

this is also useful for anim/traversal nodes like zombie barriers. this is a old POC that doesn't include logic for that, but this can easily be adapted to support that node type, which is needed for anims to be played like zombies mantling and moving at the same time :)
