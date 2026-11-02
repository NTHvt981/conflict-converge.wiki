# Conflict Converge

A 2D real-time strategy demo for Windows, built with [raylib](https://www.raylib.com/). You
command a small base on a tile grid: harvest iron and oil, queue infantry and vehicles, push
through fog of war, and wipe out an AI opponent that fights back with one of three
difficulties. There is an in-game map editor, save slots, and a replay of the last match.

## Start here

| Page | What it covers |
| --- | --- |
| **[Getting Started](Getting-Started)** | Build the demo from source, then win a first skirmish. |
| **[Controls](Controls)** | Every default binding, and how to rebind them. |
| **[Units](Units)** | Costs, stats, roles, the damage matrix, and buildings. |

## The loop

Pick a map and a difficulty, then play. You begin with one Base, a Depot, a Bootcamp, a
Workshop, and four units — Rifle Infantry, Light Tank, Artillery, Engineer. Engineers stand on
iron and oil nodes to trickle income; production queues turn that income into an army;
buildings construct themselves once placed. You win when the enemy has no living units left.

| Fact | Value |
| --- | --- |
| Factions | Mirrored — both sides use the same units and rules |
| Starting stockpile | 1000 iron, 500 oil |
| Producible units | 8 |
| Buildings | 4 (Base, Depot, Bootcamp, Workshop) |
| Maps | 6, one of them 2v2 with an allied AI |
| AI difficulties | Easy, Medium, Hard |
| Save slots | Quicksave plus three numbered slots |

## Build it in three commands

```bat
python bootstrap.py
premake5 vs2022
msbuild prj/ConflictConverge.sln /p:Configuration=Release /p:Platform=x64
```

You need Visual Studio 2022 with the C++ desktop workload, premake5 on `PATH`, and Python 3.
The exe lands at `prj/bin/Release/conflict-converge.exe`. [Getting Started](Getting-Started)
explains each step, what success looks like, and what to do when one fails.

## Source and design docs

The code lives at **[NTHvt981/conflict-converge](https://github.com/NTHvt981/conflict-converge)**
— bug reports and feature requests go to
[Issues](https://github.com/NTHvt981/conflict-converge/issues).

Design and engineering documentation stays in the repository, next to the code it describes,
so it moves with the implementation:

| Document | Contents |
| --- | --- |
| [`docs/MODULE_MAP.md`](https://github.com/NTHvt981/conflict-converge/blob/main/docs/MODULE_MAP.md) | Per-header responsibilities, subsystem layout |
| [`docs/features/`](https://github.com/NTHvt981/conflict-converge/tree/main/docs/features) | One as-built page per shipped feature |
| [`docs/conventions/coding.md`](https://github.com/NTHvt981/conflict-converge/blob/main/docs/conventions/coding.md) | Coding rules with Do/Don't examples |
| [`docs/BALANCE.md`](https://github.com/NTHvt981/conflict-converge/blob/main/docs/BALANCE.md) | Stat tables, AI wave tuning, soak results |
| [`docs/history/milestones.md`](https://github.com/NTHvt981/conflict-converge/blob/main/docs/history/milestones.md) | M1–M16 build record |
| [`docs/history/decisions.md`](https://github.com/NTHvt981/conflict-converge/blob/main/docs/history/decisions.md) | Planning Q&A decision log |

## Status

All planned milestones M1–M16 are complete: movement and orders, combat, economy and
production, fog of war, AI difficulties, HUD and menus, save/load, replays, accessibility
options, the map editor, and 2v2 skirmish with an allied AI.
