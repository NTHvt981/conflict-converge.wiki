# Controls

Every binding below is a default. All of them except control groups, `Alt`, the building
picker digits, and the map-editor brushes can be rebound — see [Rebinding](#rebinding).

## Camera

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` | Pan the view |
| Mouse wheel | Zoom in / out |
| Left-click the minimap | Jump the camera there |
| Right-drag | Pan, when **Right-drag pan** is enabled in Settings |
| `B` | Move the selection at its slowest unit's speed |

`B` is a movement mode rather than a camera key: with it on, a squad advances at the pace of
its slowest member instead of stringing out.

## Selection

| Input | Action |
| --- | --- |
| Left-click a unit or building | Select it |
| Left-drag on empty ground | Box select |
| `Shift` + left-click | Add to the selection |
| Double-click a unit | Select every unit of that type on screen |
| `C` | Select every unit of the selected type, anywhere |
| `F` | Select all your production buildings |
| `Esc` | Deselect, or cancel the current placement / mode |
| Click empty ground | Deselect everything |

## Orders

| Input | Action |
| --- | --- |
| Right-click | Context order: move, attack, repair, or heal |
| `Shift` + any order | Queue it behind the current orders |
| `A` then click | Attack-move — engage anything met on the way |
| `V` then click | Patrol to a point and back |
| `H` | Hold stance: fire only at what is already in range, never chase |
| `G` | Guard stance: the default — engage and pursue enemies |
| `Space` | Halt the selection |
| `X` then click | Attack-ground: fire at a spot, hitting whatever is there |
| `Alt` + right-drag | Draw a line and move the squad into that formation |
| `R` | Arm rally placement, then click to set a producer's rally point |

Right-click is context-sensitive. On an Engineer, right-clicking a damaged vehicle or building
starts a repair; on a Medic, right-clicking a damaged infantry unit starts healing; on a
resource node, it is a plain move that puts the Engineer on the node to harvest.

## Control groups

| Input | Action |
| --- | --- |
| `Ctrl` + `1`-`0` | Assign the selection to that group |
| `Shift` + `1`-`0` | Add the selection to that group |
| `1`-`0` | Recall the group |
| `Ctrl` + `Shift` + `1`-`0` | Auto-add: new units of that kind join the group |

Control groups are not rebindable. The HUD shows each group's unit count.

## Economy and building

| Input | Action |
| --- | --- |
| `Bld` tab, then a building | Arm placement, then click a tile — or drag a box to place several |
| `Z` | Toggle area-build mode |
| `E` | Toggle area-repair mode |
| `T` | Toggle auto-retreat for the selection |
| `R` (small button) | Arm repeat production on a queue row; the button reads `R*` |

Placement takes the cost immediately. A placed site constructs itself behind a progress bar
and does nothing until it finishes.

## Information and session

| Input | Action |
| --- | --- |
| `F1` | Toggle the shortcut hint overlay |
| `J` | Jump the camera to the latest ping |
| `P` | Pause / resume |
| `Esc` | Back out of a menu, deselect, or cancel a mode |
| `F5` / `F9` | Quicksave / quickload |
| `F6` `F7` `F8` | Save to slot 1 / 2 / 3 |
| `Shift` + `F6` `F7` `F8` | Load slot 1 / 2 / 3 |

Pings appear on their own when something needs attention — a unit under attack, for example —
and fade after a few seconds. `J` snaps the camera to the newest one.

The pause menu also carries the full settings list: camera speed, volumes, minimap and hint
toggles, right-drag pan, color-blind mode, hotkey remapping, quit to menu, and quit to desktop.

## Replay

While watching the last match from **Load Game → Watch last replay**:

| Input | Action |
| --- | --- |
| `Left` | Step one frame back |
| `Right` | Step one frame forward |
| `Esc` | Leave the replay |

## Map editor

The editor runs behind raygui chrome: a tile canvas on the left, brushes and buttons on the
right.

| Input | Action |
| --- | --- |
| `1`-`9` | Pick a brush |
| Left-click / left-drag | Paint the current brush |
| Right-click | Erase back to grass |
| **Save** | Write to `data/maps/<name>.map` |
| **Save As...** | Choose a new name first |
| **Back** | Return to the main menu |

| Key | Brush | Key | Brush |
| --- | --- | --- | --- |
| `1` | Grass | `6` | Iron node |
| `2` | Water | `7` | Oil node |
| `3` | Forest | `8` | Player spawn |
| `4` | Rock | `9` | AI spawn |
| `5` | Building (blocked) | | |

A saved map needs at least one player spawn (`1`), one AI spawn (`2`), and a walkable path
between them, or the editor reports warnings when saving.

## Rebinding

**Settings → Remap hotkeys...** (also reachable from the pause menu) lists every rebindable
action with its current key. Click a row, press a key, and the binding applies immediately —
including to the `F1` hint overlay, which always shows the live map.

- Bindings are saved as overrides only, so unbound actions keep their defaults.
- Pressing a key already in use moves the binding and clears the old one, so two actions never
  share a key.
- These stay fixed by design: control-group digits, `Alt` for line formations, the digit keys
  that pick a building type during placement, and the map-editor brushes.
