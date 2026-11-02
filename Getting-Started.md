# Getting Started

Conflict Converge is a 2D real-time strategy demo for Windows. You start with a small base,
harvest iron and oil with Engineers, queue units from two production buildings, and win by
wiping out the enemy's fighting force.

This page takes you from a clean checkout to a first skirmish, then lists every control.

## 1. Build the demo

The demo ships as source. You need Visual Studio 2022 (Community or newer, with the
**Desktop development with C++** workload), [premake5](https://premake.github.io/) on your
`PATH`, and Python 3.

From the repository root:

```bat
python bootstrap.py
```

This clones the dependencies (raylib, RmlUi, freetype, raygui, glm, cereal, and a few small
helpers) into `deps/`. Expect several minutes. The script deletes and re-clones every entry in
`libs_deps.json` on each run, so run it once — not after every pull. If it fails, close any
editor or Explorer window holding `deps/` open and check that `git` is on `PATH`.

```bat
premake5 vs2022
```

This generates `prj/ConflictConverge.sln`. Re-run it whenever source files are added or
removed — the project globs are expanded at generation time, so new files otherwise fail to
link.

```bat
msbuild prj/ConflictConverge.sln /p:Configuration=Release /p:Platform=x64
```

The solution is **x64 only**; there is no Win32 configuration. Success leaves
`prj/bin/Release/conflict-converge.exe`. If `msbuild` is not on `PATH`, run it from the
**x64 Native Tools Command Prompt for VS 2022** instead of a plain shell.

## 2. Launch and pick a mode

Run `prj/bin/Release/conflict-converge.exe`. The title screen offers:

| Entry | What it does |
| --- | --- |
| **Start Skirmish** | Choose a map and an AI difficulty, then play. |
| **Load Game** | Load the quicksave, one of three save slots, or watch the last match as a replay. |
| **Settings** | Camera speed, volumes, minimap and hint toggles, right-drag pan, color-blind mode, UI scale, hotkey remapping. |
| **Map Editor** | Paint tiles and save a playable map into `data/maps/`. |
| **Quit** | Exit. |

## 3. Set up a skirmish

**Start Skirmish** lists every `.map` file in `data/maps/` with its name and grid size.

| Map | Size | Opponents |
| --- | --- | --- |
| Crossroads | 24x18 | One AI |
| High Ridge | 24x18 | One AI |
| Salt Flats | 24x18 | One AI |
| Twin Basins | 24x18 | One AI |
| Prototype Sandbox | 20x10 | One AI |
| Twin Falls 2v2 | 28x20 | Two AIs, with an allied AI on your side |

Then pick **Easy**, **Medium**, or **Hard** and press **Start match**. The difficulty changes
how many Engineers the AI keeps harvesting, how often it attacks, and how heavy its waves are.

## 4. What you start with

Both sides get identical rules — mirrored factions, no asymmetry.

- **Buildings:** Base (2x2), Depot (1x1), Bootcamp (2x2), Workshop (3x3).
- **Units:** one Rifle Infantry, one Light Tank, one Artillery, one Engineer.
- **Stockpile:** 1000 iron, 500 oil.
- **Already queued:** one Rifle Infantry and one Light Tank, so production starts on its own.

## 5. Your first five minutes

**Harvest.** Click the Engineer, then right-click an iron node (the `I` tiles). The Engineer
stands on the node and trickles iron — about 10 iron/s, or 8 oil/s on an `O` node. Nodes
deplete and refill later, so move the Engineer to a fresh one when a node empties. Your Base
also earns 2 iron/s and 1 oil/s on its own, though that trickle stops at your storage cap (500
iron and 500 oil, +1000 per Depot) — and since you start with 1000 iron, it only resumes once
you spend below 500.

**Queue units.** The Production panel on the right is always visible. **Inf** lists Rifle
Infantry, Anti-Armor, Engineer, and Medic; **Veh** lists IFV, Artillery, Light Tank, and Heavy
Tank. Click a row to buy it — the cost in the button label is `iron/oil`, and unaffordable rows
are greyed out. Click the small **R** beside a row to arm repeat production (it turns into
**R\***), so the queue refills itself.

**Build.** Open the **Bld** tab and click Base, Depot, Bootcamp, or Workshop, then click a
tile to place it. Drag a box instead of clicking to place several at once. Costs are taken
immediately and the site constructs itself:

| Building | Cost (iron/oil) | Footprint | Build time |
| --- | --- | --- | --- |
| Base | 350 / 100 | 2x2 | 3s |
| Depot | 150 / 0 | 1x1 | 2s |
| Bootcamp | 200 / 0 | 2x2 | 4s |
| Workshop | 300 / 0 | 3x3 | 5s |

A site ramps up behind a progress bar and does nothing until it finishes — no income, no
production, no repair.

**Expand.** A second Base near a distant node is usually the strongest early move: income is
per operational Base, and losing your only one strands the army.

**Fight.** Select units and right-click the enemy. Artillery outranges everything (384 vs
192-224) and can fire into the fog, so park it behind your tanks. Anti-Armor shreds steel;
Infantry is cheap and expendable. `A` attack-moves a squad, so it engages anything it meets
instead of walking past.

## 6. Winning and losing

You win when the enemy has **no living units left**. You lose when you have none. Buildings
are not counted — an enemy base with no army is already beaten, but an enemy with a working
Workshop keeps replacing what you kill, so raze production first.

## 7. Controls

**Camera**

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` | Pan |
| Mouse wheel | Zoom |
| Left-click minimap | Jump camera there |
| Right-drag | Pan (enable **Right-drag pan** in Settings) |

**Selection**

| Input | Action |
| --- | --- |
| Left-click | Select |
| Left-drag | Box select |
| `Shift` + click | Add to selection |
| Double-click | Select all of that type on screen |
| `C` | Select every unit of the selected type |
| `F` | Select all production buildings |
| `Esc` | Deselect / cancel |
| `Ctrl` + `1`-`0` | Assign control group |
| `Shift` + `1`-`0` | Add to control group |
| `1`-`0` | Recall control group |
| `Ctrl` + `Shift` + `1`-`0` | Auto-add new units to that group |

**Orders**

| Input | Action |
| --- | --- |
| Right-click | Move / attack / repair (context-sensitive) |
| `Shift` + order | Queue behind the current orders |
| `A` | Attack-move |
| `V` | Patrol |
| `H` / `G` | Hold / Guard stance |
| `B` | Move at the slowest unit's speed |
| `Space` | Halt |
| `X` | Attack-ground |
| `Alt` + right-drag | Draw a line formation |

**Economy and building**

| Input | Action |
| --- | --- |
| `Bld` tab | Choose a building, then click or drag on the map to place |
| `Z` | Toggle area-build mode |
| `E` | Toggle area-repair mode |
| `T` | Toggle auto-retreat |

**Info and session**

| Input | Action |
| --- | --- |
| `F1` | Toggle the shortcut hint overlay |
| `J` | Jump to the latest ping |
| `P` | Pause / resume |
| `F5` / `F9` | Quicksave / quickload |
| `F6` `F7` `F8` | Save to slot 1-3 |
| `Shift` + `F6` `F7` `F8` | Load slot 1-3 |
| `Left` / `Right` (replay) | Step one frame back / forward |

Every key in the tables above except control groups, `Alt`, the building picker digits, and
the editor brushes can be rebound from **Settings** or the pause menu.

## 8. Saving

`F5` writes a quicksave; `F6`-`F8` write slots. Saves are written under `data/`, survive
restarts, and restore the match: units, buildings, resource nodes, fog, and current movement
paths. Units come back with no queued orders, and the AI starts its attack timer fresh, so
give everything a look after loading. Saves are versioned — a file from another build is
rejected rather than half-loaded, so finish a match before updating the demo.

## 9. Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `msbuild` not found | Use the x64 Native Tools Command Prompt for VS 2022, or call the full path to `MSBuild.exe`. |
| `LNK2019` / `C1083` after adding a file | Project files are stale — re-run `premake5 vs2022`. |
| Window opens then closes | Run it from a console (`prj/bin/Release/conflict-converge.exe`) so any error text stays visible instead of vanishing with the window. |
| Load does nothing, or a save is refused | The slot is empty, or the file came from a different build — saves are versioned and rejected rather than half-loaded. |
| No audio | Check the **Mute** box in Settings and the master volume slider; audio is synthesized at runtime, so there are no missing sound files. |
| Units refuse to spawn or leave a new building | Units spawned inside a fresh footprint are boxed in — place buildings on open ground and let the site finish before parking units on it. |
